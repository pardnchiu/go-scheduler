# go-scheduler - 아키텍처

최종 업데이트: 2026-12-30

> [README](./README.ko.md)로 돌아가기

## 개요

```mermaid
graph TB
    App[호출자] --> Cron[Cron 스케줄러]
    Cron --> Parser[표현식 파서]
    Cron --> Heap[태스크 최소 힙]
    Cron --> Logger[slog 로거]
    Heap --> Loop[이벤트 루프]
    Loop -->|의존성 없음| Runner[goroutine에서 직접 실행]
    Loop -->|의존성 있음| Depend[의존성 서브시스템]
    Depend --> Manager[의존성 매니저]
    Depend --> Workers[워커 풀]
    Workers --> DepRunner[의존 태스크 실행]
    Runner --> State[태스크 상태]
    DepRunner --> Manager
    Manager --> State
```

## 모듈: Cron 스케줄러

수명 주기, 태스크 등록, 시간 기반 이벤트 루프를 담당합니다.

```mermaid
graph TB
    subgraph Cron
        New[New Config] --> Instance[cron 인스턴스]
        Instance --> Start[Start]
        Instance --> Stop[Stop]
        Instance --> Add[Add]
        Instance --> Remove[Remove / RemoveAll]
        Instance --> List[List]
        Start --> Loop[이벤트 루프 goroutine]
        Loop --> Timer[가장 가까운 태스크 타이머]
        Loop --> Channels[add / remove / removeAll / stop 채널]
        Add -->|실행 중| Channels
        Remove -->|실행 중| Channels
        Add -->|시작 전| HeapDirect[힙에 직접 기록]
        Remove -->|시작 전| HeapDirect
        Stop --> WaitGroup[실행 중 태스크용 WaitGroup]
    end
    App[호출자] --> New
    App --> Start
    App --> Add
    New --> Syslog{syslog 사용 가능?}
    Syslog -->|예| JSON[syslog로 가는 JSON handler]
    Syslog -->|아니요| Text[stderr로 가는 Text handler]
```

## 모듈: 표현식 파서

문자열 spec을 `schedule` 구현으로 변환합니다.

```mermaid
graph TB
    subgraph Parser
        Parse[spec 파싱] --> IsDesc{@로 시작?}
        IsDesc -->|예| Desc[parseDescriptor]
        IsDesc -->|아니요| Cron5[parseCron 5필드]
        Desc --> Every{@every?}
        Every -->|예 그리고 >= 30s| Delay[delayScheduleResult]
        Every -->|아니요| Fixed[scheduleResult 고정 필드]
        Cron5 --> Field[parseField]
        Field --> All[* 전체]
        Field --> Step[*/n 스텝]
        Field --> List[a,b 목록 parseList]
        Field --> Range[n-m 또는 n-m/s 범위 parseRange]
        Field --> Value[n 단일 값]
        List --> Range
        Field --> Result[scheduleResult]
    end
    Add[Add] --> Parse
    Delay --> Next1[next = now + delay]
    Fixed --> Next2[5필드가 모두 일치할 때까지 1분씩 진행]
    Result --> Next2
```

## 모듈: 태스크 최소 힙

태스크를 `next` 순으로 정렬해 이벤트 루프가 항상 가장 임박한 태스크부터 처리하도록 합니다.

```mermaid
graph TB
    subgraph Heap
        H[taskHeap] --> Less[Less: next가 이른 것 우선]
        H --> Push[Push]
        H --> Pop[Pop]
        H --> Remove[heap.Remove]
    end
    Loop[이벤트 루프] -->|기한 도래| Pop
    Pop --> Enabled{enable?}
    Enabled -->|아니요| Drop[폐기]
    Enabled -->|예| Run[cron.run]
    Run --> Reschedule[다음 실행 시각 계산]
    Reschedule -->|0이 아님| Push
    AddCh[add 채널] --> Push
    RemoveCh[remove 채널] --> Remove
```

## 모듈: 의존성 서브시스템

의존성이 있는 태스크는 큐에 들어가고, 워커 풀이 선행 태스크의 상태를 폴링한 뒤 실행합니다.

```mermaid
graph TB
    subgraph Depend
        D[depend] --> Queue[대기 큐 용량 1024]
        Queue --> W1[워커 1]
        Queue --> Wn[워커 N = max NumCPU, 2]
        W1 --> RunAfter[runAfter]
        Wn --> RunAfter
        RunAfter --> Skip{상태가 Running 또는 Completed?}
        Skip -->|예| Ignore[건너뜀]
        Skip -->|아니요| WaitDeps[manager.wait 1분 제한]
        WaitDeps -->|1ms마다| Check[manager.check]
        Check --> Done{모든 선행 태스크 완료?}
        Done -->|예| Exec[depend.run]
        Done -->|Stop 정책 실패 / 없음| Fail[TaskFailed로 업데이트]
        WaitDeps -->|타임아웃| Fail
        Exec --> Update[manager.update]
    end
    CronRun[cron.run] -->|의존성 있음| Queue
    Manager[dependManager list / waiting] --- Check
    Manager --- Update
```

## 데이터 흐름

```mermaid
sequenceDiagram
    participant App as 호출자
    participant Cron as Cron
    participant Heap as 태스크 최소 힙
    participant Depend as 의존성 서브시스템
    participant Task as 태스크 action
    App->>Cron: New / Add / Start
    Cron->>Heap: next 계산 후 heap.Init
    loop 이벤트 루프
        Cron->>Heap: 가장 가까운 next까지 대기
        Heap-->>Cron: 기한이 된 태스크
        alt 의존성 없음
            Cron->>Task: goroutine에서 실행(타임아웃과 panic recover)
        else 의존성 있음
            Cron->>Depend: addWait
            Depend->>Depend: 선행 태스크 상태 폴링
            Depend->>Task: 선행 태스크 완료 후 실행
        end
        Task-->>Cron: 성공 / 실패 / 타임아웃
        Cron->>Heap: 다음 실행 시각 계산 후 Push
    end
    App->>Cron: Stop
    Cron->>Depend: 워커 풀 종료
    Cron-->>App: 실행 중 태스크가 끝나면 context 취소
```

## 상태 머신

```mermaid
stateDiagram-v2
    [*] --> TaskPending: Add (func() error)
    [*] --> TaskCompleted: Add (func(), 의존성 없음)
    TaskPending --> TaskRunning: 트리거됨
    TaskPending --> TaskFailed: 의존성 실패 / 대기 타임아웃
    TaskRunning --> TaskCompleted: action 성공
    TaskRunning --> TaskFailed: 오류 / panic / 타임아웃
    TaskCompleted --> TaskRunning: 다음 트리거(의존성 없음)
    TaskFailed --> TaskRunning: 다음 트리거
    TaskCompleted --> TaskCompleted: 다음 트리거(의존성 있음, 건너뜀)
```

***

©️ 2025 [邱敬幃 Pardn Chiu](https://www.linkedin.com/in/pardnchiu)

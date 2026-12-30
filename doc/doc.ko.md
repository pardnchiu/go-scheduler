# go-scheduler - 문서

최종 업데이트: 2026-12-30

> [README](./README.ko.md)로 돌아가기

## 사전 요구 사항

- Go 1.23 이상
- Windows가 아닌 플랫폼(로거는 `log/syslog`에 의존하며, syslog에 연결할 수 없으면 stderr로 폴백합니다)

## 설치

### go get 사용

```bash
go get github.com/pardnchiu/go-scheduler@latest
```

패키지는 `core` 하위 디렉터리에 있습니다:

```go
import "github.com/pardnchiu/go-scheduler/core"
```

### 소스에서

```bash
git clone https://github.com/pardnchiu/go-scheduler.git
cd go-scheduler
go build ./...
go test -race ./...
```

## 사용법

### 기본

스케줄러를 만들고, 태스크를 추가한 뒤 시작합니다:

```go
package main

import (
	"context"
	"log"
	"os/signal"
	"syscall"

	"github.com/pardnchiu/go-scheduler/core"
)

func main() {
	c, err := core.New(core.Config{})
	if err != nil {
		log.Fatal(err)
	}

	id, err := c.Add("@every 30s", func() {
		log.Println("heartbeat")
	}, "heartbeat")
	if err != nil {
		log.Fatal(err)
	}
	log.Println("task id:", id)

	c.Start()

	ctx, stop := signal.NotifyContext(context.Background(), syscall.SIGINT, syscall.SIGTERM)
	defer stop()
	<-ctx.Done()

	// 실행 중인 태스크가 끝날 때까지 대기
	<-c.Stop().Done()
}
```

### 사용자 지정 타임존

```go
loc, err := time.LoadLocation("Asia/Taipei")
if err != nil {
	log.Fatal(err)
}

c, err := core.New(core.Config{Location: loc})
if err != nil {
	log.Fatal(err)
}
```

### Cron 표현식

표준 5필드(분 시 일 월 요일):

```go
specs := map[string]func() error{
	"0 * * * *":       doHourlyJob, // 매시 0분
	"30 9 * * 1-5":    sendReport,  // 월요일부터 금요일 09:30
	"*/5 * * * *":     poll,        // 5로 나누어떨어지는 분
	"0 9,12,18 * * *": checkpoint,  // 목록
	"0-30/10 9 * * *": warmUp,      // 09:00, 09:10, 09:20, 09:30
}

for spec, action := range specs {
	if _, err := c.Add(spec, action); err != nil {
		log.Fatalf("add %q: %v", spec, err)
	}
}
```

### 디스크립터와 고정 인터벌

```go
for _, spec := range []string{
	"@hourly", "@daily", "@midnight", "@weekly",
	"@monthly", "@yearly", "@annually",
	"@every 30s", "@every 5m", "@every 1h", // @every 최소 인터벌은 30s
} {
	if _, err := c.Add(spec, func() error { return nil }); err != nil {
		log.Fatalf("add %q: %v", spec, err)
	}
}
```

### 태스크 타임아웃

실행 시간 상한으로 `time.Duration`을, 타임아웃 콜백으로 `func()`를 전달합니다:

```go
_, err := c.Add("@every 1m", func() error {
	time.Sleep(10 * time.Second)
	return nil
}, "slow job", 3*time.Second, func() {
	log.Println("task timed out")
})
if err != nil {
	log.Fatal(err)
}
```

타임아웃된 태스크는 `TaskFailed`로 표시되지만, action을 실행하는 goroutine은 중단되지 않고 반환될 때까지 계속 실행됩니다.

### 태스크 의존성

의존하는 태스크는 `func() error`를 사용하고 `[]core.Wait`로 선행 태스크를 선언해야 합니다:

```go
prepareID, err := c.Add("@every 1m", func() error {
	return prepare()
}, "prepare")
if err != nil {
	log.Fatal(err)
}

_, err = c.Add("@every 1m", func() error {
	return process()
}, "process", []core.Wait{
	{ID: prepareID, State: core.Stop},
})
if err != nil {
	log.Fatal(err)
}
```

의존성 동작:

| 조건 | 결과 |
|-----------|--------|
| 모든 선행 태스크가 `TaskCompleted` | 의존 태스크가 실행됨 |
| `State: core.Stop`인 선행 태스크가 실패 | 의존 태스크가 `TaskFailed`로 표시됨 |
| `State: core.Skip`인 선행 태스크가 실패 | 해당 선행 태스크는 무시되고, 나머지는 계속 대기함 |
| 선행 태스크 ID가 존재하지 않음 | 의존 태스크가 `TaskFailed`로 표시됨 |
| 선행 태스크가 1분 안에 끝나지 않음 | 의존 태스크가 `TaskFailed`로 표시됨 |

- 의존성은 같은 주기의 실행이 아니라 각 선행 태스크의 현재 상태를 기준으로 평가됩니다
- `func()`로 등록한 태스크는 `TaskCompleted` 상태로 시작하므로, 그 의존 태스크는 첫 실행을 기다리지 않습니다
- `func()` action과 의존성을 함께 사용하면 `Add`가 오류를 반환합니다

### 고급: 제거와 목록

```go
// ID로 제거
c.Remove(id)

// 모든 태스크 제거
c.RemoveAll()

// 현재 활성화된 태스크 목록
for _, t := range c.List() {
	log.Println(t.ID)
}

// 그레이스풀 셧다운, 최대 30초 대기
ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
defer cancel()

select {
case <-c.Stop().Done():
case <-ctx.Done():
	log.Println("shutdown timeout")
}
```

## API 레퍼런스

### Config

```go
type Config struct {
	Location *time.Location
}
```

| 필드 | 설명 |
|-------|-------------|
| `Location` | 스케줄 타임존. `nil`이면 `time.Local` |

### New

```go
func New(c Config) (*cron, error)
```

스케줄러를 만들고 최소 힙, 파서, 의존성 서브시스템, 로거(먼저 태그 `goCron`의 syslog, 실패 시 stderr)를 초기화합니다.

### Start / Stop

```go
func (c *cron) Start()
func (c *cron) Stop() context.Context
```

| 메서드 | 설명 |
|--------|-------------|
| `Start` | 이벤트 루프와 의존성 워커 풀을 시작합니다. 이미 실행 중이면 아무것도 하지 않습니다 |
| `Stop` | 이벤트 루프와 워커 풀을 중지합니다. 의존성이 없는 실행 중 태스크가 끝난 뒤 취소되는 `context.Context`를 반환합니다 |

### Add

```go
func (c *cron) Add(spec string, action interface{}, arg ...interface{}) (int64, error)
```

예약된 태스크를 추가하고 단조 증가하는 ID를 반환합니다. `Start` 전후 어느 때나 호출할 수 있습니다.

| 매개변수 | 타입 | 설명 |
|-----------|------|-------------|
| `spec` | `string` | cron 표현식, 디스크립터 또는 `@every <duration>` |
| `action` | `func()` 또는 `func() error` | 태스크 본문. 의존성을 설정하면 `func() error`여야 합니다 |
| `arg` | 가변 인자 | 아래 타입의 임의 조합 |

| 타입 | 용도 |
|------|---------|
| `string` | 태스크 설명 |
| `time.Duration` | 실행 시간 상한 |
| `func()` | 타임아웃 콜백 |
| `[]Wait` | 선행 태스크 |
| `[]int64` | (지원 중단) 선행 태스크 ID. `Wait{ID: id}`와 동일 |

오류:

| 조건 | 메시지 |
|-----------|---------|
| `spec`을 파싱할 수 없음 | `failed to parse: ...` |
| 지원하지 않는 `action` 타입 | `action need to be func() or func()` |
| 의존성이 있는 `func()` | `need return value to get dependence support` |

### Remove / RemoveAll / List

```go
func (c *cron) Remove(id int64)
func (c *cron) RemoveAll()
func (c *cron) List() []*task
```

| 메서드 | 설명 |
|--------|-------------|
| `Remove` | 지정한 ID의 태스크를 비활성화하고 힙에서 제거합니다 |
| `RemoveAll` | 실행 중에는 힙을 비웁니다. `Start` 전에는 모든 태스크를 비활성화합니다 |
| `List` | 활성화된 태스크의 포인터를 반환합니다. `ID` 필드를 읽을 수 있습니다 |

### Wait / WaitState

```go
type Wait struct {
	ID    int64
	Delay time.Duration
	State WaitState
}

type WaitState int

const (
	Stop WaitState = iota
	Skip
)
```

| 필드 | 설명 |
|-------|-------------|
| `ID` | 선행 태스크 ID |
| `Delay` | 현재는 적용되지 않습니다. 선행 태스크 대기 상한은 1분으로 고정되어 있습니다 |
| `State` | 선행 태스크가 실패했을 때의 정책: `Stop` 또는 `Skip`(기본값 `Stop`) |

### 태스크 상태

```go
const (
	TaskPending int = iota
	TaskRunning
	TaskCompleted
	TaskFailed
)
```

### 스케줄 문법

| 형식 | 예시 | 설명 |
|--------|---------|-------------|
| 5필드 cron | `30 9-17 * * 1-5` | 분 (0-59) 시 (0-23) 일 (1-31) 월 (1-12) 요일 (0-6, 0은 일요일) |
| 디스크립터 | `@yearly` `@annually` `@monthly` `@weekly` `@daily` `@midnight` `@hourly` | 내장 단축 표현 |
| 고정 인터벌 | `@every 30s` | `time.ParseDuration`으로 파싱, 최소 30초 |
| 필드 문법 | `*` `n` `n-m` `n-m/s` `a,b,n-m/s` `*/n` | 전체, 단일 값, 범위, 스텝 범위, 목록, 스텝 |

- `*/n`은 n으로 나누어떨어지는 필드 값과 일치합니다. 일 필드의 `*/10`은 10, 20, 30일입니다
- `n-m/s`는 n부터 s 간격으로 값을 선택합니다. 일 필드의 `1-31/10`은 1, 11, 21, 31일입니다
- 목록 항목에는 `n`, `n-m`, `n-m/s`를 쓸 수 있습니다(예: `0-10/5,30`). 목록 안의 `*/n`과 `n/s`는 지원하지 않습니다

***

©️ 2025 [邱敬幃 Pardn Chiu](https://www.linkedin.com/in/pardnchiu)

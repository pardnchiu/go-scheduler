# go-scheduler - アーキテクチャ

最終更新：2026-12-30

> [README](./README.ja.md) に戻る

## 概要

```mermaid
graph TB
    App[呼び出し側] --> Cron[Cron スケジューラ]
    Cron --> Parser[式パーサー]
    Cron --> Heap[タスク最小ヒープ]
    Cron --> Logger[slog ロガー]
    Heap --> Loop[イベントループ]
    Loop -->|依存なし| Runner[goroutine で直接実行]
    Loop -->|依存あり| Depend[依存サブシステム]
    Depend --> Manager[依存マネージャー]
    Depend --> Workers[ワーカープール]
    Workers --> DepRunner[依存タスクの実行]
    Runner --> State[タスク状態]
    DepRunner --> Manager
    Manager --> State
```

## モジュール：Cron スケジューラ

ライフサイクル、タスク登録、時刻駆動のイベントループを担当します。

```mermaid
graph TB
    subgraph Cron
        New[New Config] --> Instance[cron インスタンス]
        Instance --> Start[Start]
        Instance --> Stop[Stop]
        Instance --> Add[Add]
        Instance --> Remove[Remove / RemoveAll]
        Instance --> List[List]
        Start --> Loop[イベントループ goroutine]
        Loop --> Timer[直近タスクのタイマー]
        Loop --> Channels[add / remove / removeAll / stop チャネル]
        Add -->|実行中| Channels
        Remove -->|実行中| Channels
        Add -->|未起動| HeapDirect[ヒープに直接書き込む]
        Remove -->|未起動| HeapDirect
        Stop --> WaitGroup[実行中タスク用の WaitGroup]
    end
    App[呼び出し側] --> New
    App --> Start
    App --> Add
    New --> Syslog{syslog は利用可能？}
    Syslog -->|はい| JSON[syslog への JSON handler]
    Syslog -->|いいえ| Text[stderr への Text handler]
```

## モジュール：式パーサー

文字列の spec を `schedule` の実装に変換します。

```mermaid
graph TB
    subgraph Parser
        Parse[spec を解析] --> IsDesc{@ で始まる？}
        IsDesc -->|はい| Desc[parseDescriptor]
        IsDesc -->|いいえ| Cron5[parseCron 5 フィールド]
        Desc --> Every{@every？}
        Every -->|はい かつ >= 30s| Delay[delayScheduleResult]
        Every -->|いいえ| Fixed[scheduleResult 固定フィールド]
        Cron5 --> Field[parseField]
        Field --> All[* すべて]
        Field --> Step[*/n ステップ]
        Field --> List[a,b リスト parseList]
        Field --> Range[n-m または n-m/s 範囲 parseRange]
        Field --> Value[n 単一値]
        List --> Range
        Field --> Result[scheduleResult]
    end
    Add[Add] --> Parse
    Delay --> Next1[next = now + delay]
    Fixed --> Next2[5 フィールドすべてが一致するまで 1 分ずつ進める]
    Result --> Next2
```

## モジュール：タスク最小ヒープ

タスクを `next` 順に並べ、イベントループが常に最も期限の近いタスクから処理できるようにします。

```mermaid
graph TB
    subgraph Heap
        H[taskHeap] --> Less[Less：next が早いものを先に]
        H --> Push[Push]
        H --> Pop[Pop]
        H --> Remove[heap.Remove]
    end
    Loop[イベントループ] -->|期限到来| Pop
    Pop --> Enabled{enable？}
    Enabled -->|いいえ| Drop[破棄]
    Enabled -->|はい| Run[cron.run]
    Run --> Reschedule[次回の発火時刻を計算]
    Reschedule -->|ゼロ以外| Push
    AddCh[add チャネル] --> Push
    RemoveCh[remove チャネル] --> Remove
```

## モジュール：依存サブシステム

依存関係を持つタスクはキューに入り、ワーカープールが前提タスクの状態をポーリングしてから実行します。

```mermaid
graph TB
    subgraph Depend
        D[depend] --> Queue[待機キュー 容量 1024]
        Queue --> W1[ワーカー 1]
        Queue --> Wn[ワーカー N = max NumCPU, 2]
        W1 --> RunAfter[runAfter]
        Wn --> RunAfter
        RunAfter --> Skip{状態は Running または Completed？}
        Skip -->|はい| Ignore[スキップ]
        Skip -->|いいえ| WaitDeps[manager.wait 上限 1 分]
        WaitDeps -->|1ms ごと| Check[manager.check]
        Check --> Done{すべての前提タスクが完了？}
        Done -->|はい| Exec[depend.run]
        Done -->|Stop ポリシーで失敗 / 存在しない| Fail[TaskFailed に更新]
        WaitDeps -->|タイムアウト| Fail
        Exec --> Update[manager.update]
    end
    CronRun[cron.run] -->|依存あり| Queue
    Manager[dependManager list / waiting] --- Check
    Manager --- Update
```

## データフロー

```mermaid
sequenceDiagram
    participant App as 呼び出し側
    participant Cron as Cron
    participant Heap as タスク最小ヒープ
    participant Depend as 依存サブシステム
    participant Task as タスク action
    App->>Cron: New / Add / Start
    Cron->>Heap: next を計算して heap.Init
    loop イベントループ
        Cron->>Heap: 直近の next まで待機
        Heap-->>Cron: 期限が来たタスク
        alt 依存関係なし
            Cron->>Task: goroutine で実行（タイムアウトと panic recover）
        else 依存関係あり
            Cron->>Depend: addWait
            Depend->>Depend: 前提タスクの状態をポーリング
            Depend->>Task: 前提タスクの完了後に実行
        end
        Task-->>Cron: 成功 / 失敗 / タイムアウト
        Cron->>Heap: 次回の発火時刻を計算して Push
    end
    App->>Cron: Stop
    Cron->>Depend: ワーカープールを停止
    Cron-->>App: 実行中タスクの完了後に context がキャンセルされる
```

## 状態遷移

```mermaid
stateDiagram-v2
    [*] --> TaskPending: Add (func() error)
    [*] --> TaskCompleted: Add (func()、依存なし)
    TaskPending --> TaskRunning: トリガー
    TaskPending --> TaskFailed: 依存の失敗 / 待機タイムアウト
    TaskRunning --> TaskCompleted: action 成功
    TaskRunning --> TaskFailed: エラー / panic / タイムアウト
    TaskCompleted --> TaskRunning: 次回トリガー（依存なし）
    TaskFailed --> TaskRunning: 次回トリガー
    TaskCompleted --> TaskCompleted: 次回トリガー（依存あり、スキップ）
```

***

©️ 2025 [邱敬幃 Pardn Chiu](https://www.linkedin.com/in/pardnchiu)

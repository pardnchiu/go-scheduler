# go-scheduler - ドキュメント

最終更新：2026-12-30

> [README](./README.ja.md) に戻る

## 前提条件

- Go 1.23 以降
- Windows 以外のプラットフォーム（ロガーは `log/syslog` に依存します。syslog に接続できない場合は stderr にフォールバックします）

## インストール

### go get を使う

```bash
go get github.com/pardnchiu/go-scheduler@latest
```

パッケージは `core` サブディレクトリにあります：

```go
import "github.com/pardnchiu/go-scheduler/core"
```

### ソースから

```bash
git clone https://github.com/pardnchiu/go-scheduler.git
cd go-scheduler
go build ./...
go test -race ./...
```

## 使い方

### 基本

スケジューラを作成し、タスクを追加して起動します：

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

	// 実行中のタスクの完了を待つ
	<-c.Stop().Done()
}
```

### タイムゾーンの指定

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

### Cron 式

標準の 5 フィールド（分 時 日 月 曜日）：

```go
specs := map[string]func() error{
	"0 * * * *":       doHourlyJob, // 毎時 0 分
	"30 9 * * 1-5":    sendReport,  // 月曜から金曜の 09:30
	"*/5 * * * *":     poll,        // 5 で割り切れる分
	"0 9,12,18 * * *": checkpoint,  // リスト
	"0-30/10 9 * * *": warmUp,      // 09:00、09:10、09:20、09:30
}

for spec, action := range specs {
	if _, err := c.Add(spec, action); err != nil {
		log.Fatalf("add %q: %v", spec, err)
	}
}
```

### 記述子と固定インターバル

```go
for _, spec := range []string{
	"@hourly", "@daily", "@midnight", "@weekly",
	"@monthly", "@yearly", "@annually",
	"@every 30s", "@every 5m", "@every 1h", // @every の最小インターバルは 30s
} {
	if _, err := c.Add(spec, func() error { return nil }); err != nil {
		log.Fatalf("add %q: %v", spec, err)
	}
}
```

### タスクのタイムアウト

実行時間の上限として `time.Duration` を、タイムアウト時のコールバックとして `func()` を渡します：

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

タイムアウトしたタスクは `TaskFailed` として記録されますが、action を実行している goroutine は中断されず、return するまで実行を続けます。

### タスクの依存関係

依存するタスクは `func() error` を使い、`[]core.Wait` で前提タスクを宣言する必要があります：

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

依存関係の動作：

| 条件 | 結果 |
|-----------|--------|
| すべての前提タスクが `TaskCompleted` | 依存タスクが実行される |
| `State: core.Stop` の前提タスクが失敗 | 依存タスクは `TaskFailed` として記録される |
| `State: core.Skip` の前提タスクが失敗 | その前提タスクは無視され、残りの前提タスクは引き続き待機される |
| 前提タスクの ID が存在しない | 依存タスクは `TaskFailed` として記録される |
| 前提タスクが 1 分以内に完了しない | 依存タスクは `TaskFailed` として記録される |

- 依存関係は各前提タスクの現在の状態に対して評価され、同じサイクル内の実行に対してではありません
- `func()` で登録したタスクは `TaskCompleted` から始まるため、その依存タスクは初回実行を待ちません
- `func()` の action と依存関係を組み合わせると、`Add` はエラーを返します

### 応用：削除と一覧

```go
// ID で削除
c.Remove(id)

// すべてのタスクを削除
c.RemoveAll()

// 現在有効なタスクを一覧表示
for _, t := range c.List() {
	log.Println(t.ID)
}

// グレースフルシャットダウン、最大 30 秒待機
ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
defer cancel()

select {
case <-c.Stop().Done():
case <-ctx.Done():
	log.Println("shutdown timeout")
}
```

## API リファレンス

### Config

```go
type Config struct {
	Location *time.Location
}
```

| フィールド | 説明 |
|-------|-------------|
| `Location` | スケジュールのタイムゾーン。`nil` の場合は `time.Local` |

### New

```go
func New(c Config) (*cron, error)
```

スケジューラを作成し、最小ヒープ、パーサー、依存サブシステム、ロガー（まずタグ `goCron` の syslog、失敗時は stderr）を初期化します。

### Start / Stop

```go
func (c *cron) Start()
func (c *cron) Stop() context.Context
```

| メソッド | 説明 |
|--------|-------------|
| `Start` | イベントループと依存ワーカープールを起動します。すでに実行中の場合は何もしません |
| `Stop` | イベントループとワーカープールを停止します。依存関係のない実行中タスクが終わった後にキャンセルされる `context.Context` を返します |

### Add

```go
func (c *cron) Add(spec string, action interface{}, arg ...interface{}) (int64, error)
```

スケジュールされたタスクを追加し、単調増加する ID を返します。`Start` の前後どちらでも呼び出せます。

| パラメータ | 型 | 説明 |
|-----------|------|-------------|
| `spec` | `string` | cron 式、記述子、または `@every <duration>` |
| `action` | `func()` または `func() error` | タスク本体。依存関係を設定する場合は `func() error` である必要があります |
| `arg` | 可変長 | 以下の型の任意の組み合わせ |

| 型 | 用途 |
|------|---------|
| `string` | タスクの説明 |
| `time.Duration` | 実行時間の上限 |
| `func()` | タイムアウト時のコールバック |
| `[]Wait` | 前提タスク |
| `[]int64` | （非推奨）前提タスクの ID。`Wait{ID: id}` と同等 |

エラー：

| 条件 | メッセージ |
|-----------|---------|
| `spec` を解析できない | `failed to parse: ...` |
| サポートされていない `action` の型 | `action need to be func() or func()` |
| 依存関係付きの `func()` | `need return value to get dependence support` |

### Remove / RemoveAll / List

```go
func (c *cron) Remove(id int64)
func (c *cron) RemoveAll()
func (c *cron) List() []*task
```

| メソッド | 説明 |
|--------|-------------|
| `Remove` | 指定 ID のタスクを無効化し、ヒープから削除します |
| `RemoveAll` | 実行中はヒープを空にします。`Start` 前はすべてのタスクを無効化します |
| `List` | 有効なタスクへのポインタを返します。`ID` フィールドを読み取れます |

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

| フィールド | 説明 |
|-------|-------------|
| `ID` | 前提タスクの ID |
| `Delay` | 現在は適用されません。前提タスクの待機上限は 1 分に固定されています |
| `State` | 前提タスクが失敗したときのポリシー：`Stop` または `Skip`（デフォルト `Stop`） |

### タスクの状態

```go
const (
	TaskPending int = iota
	TaskRunning
	TaskCompleted
	TaskFailed
)
```

### スケジュール構文

| 形式 | 例 | 説明 |
|--------|---------|-------------|
| 5 フィールド cron | `30 9-17 * * 1-5` | 分 (0-59) 時 (0-23) 日 (1-31) 月 (1-12) 曜日 (0-6、0 は日曜日) |
| 記述子 | `@yearly` `@annually` `@monthly` `@weekly` `@daily` `@midnight` `@hourly` | 組み込みのショートカット |
| 固定インターバル | `@every 30s` | `time.ParseDuration` で解析、最小 30 秒 |
| フィールド構文 | `*` `n` `n-m` `n-m/s` `a,b,n-m/s` `*/n` | すべて、単一値、範囲、ステップ付き範囲、リスト、ステップ |

- `*/n` は n で割り切れるフィールド値に一致します。日フィールドの `*/10` は 10、20、30 日です
- `n-m/s` は n から s 間隔で値を取ります。日フィールドの `1-31/10` は 1、11、21、31 日です
- リストの項目には `n`、`n-m`、`n-m/s` を使えます（例：`0-10/5,30`）。リスト内の `*/n` と `n/s` はサポートされていません

***

©️ 2025 [邱敬幃 Pardn Chiu](https://www.linkedin.com/in/pardnchiu)

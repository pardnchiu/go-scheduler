最終更新：2026-12-06

> [!NOTE]
> この README は [SKILL](https://github.com/agenvoy/skill-readme-generate) によって生成されました。

---

<p align="center">
<strong>SCHEDULE TASKS WITH DEPENDENCIES, TIMEOUTS, AND CRON EXPRESSIONS</strong>
</p>

<p align="center">
<a href="https://pkg.go.dev/github.com/pardnchiu/go-scheduler/core"><img src="https://img.shields.io/badge/GO-REFERENCE-blue?include_prereleases&style=for-the-badge" alt="Go Reference"></a>
<a href="https://github.com/pardnchiu/go-scheduler/releases"><img src="https://img.shields.io/github/v/tag/pardnchiu/go-scheduler?include_prereleases&style=for-the-badge" alt="Release"></a>
<a href="../LICENSE"><img src="https://img.shields.io/github/license/pardnchiu/go-scheduler?include_prereleases&style=for-the-badge" alt="License"></a>
</p>

<p align="center">
<a href="https://github.com/avelino/awesome-go"><img src="https://awesome.re/mentioned-badge.svg" height="32" alt="Mentioned in Awesome Go"></a>
</p>

<p align="center">
<a href="../README.md">English</a> · <a href="./README.zh.md">繁體中文</a> · <strong>日本語</strong> · <a href="./README.ko.md">한국어</a> · <a href="https://go-scheduler.pardn.io/ja/">ドキュメント</a>
</p>

---

> cron 式、タスク依存チェーン、実行タイムアウト、グレースフルシャットダウンに対応した、cron ジョブ向けの Go タスクスケジューラ

## 目次

- [機能](#機能)
- [アーキテクチャ](#アーキテクチャ)
- [ライセンス](#ライセンス)
- [Author](#author)

## 機能

> `go get github.com/pardnchiu/go-scheduler@latest` · [ドキュメント](./doc.ja.md)

- **タスク依存チェーン** — `[]Wait` で前提タスクを宣言し、前提タスクが失敗したときに Stop と Skip のどちらにするかを選べます。
- **タイムアウトとコールバック** — タスクごとに実行時間の上限を設定できます。タイムアウトするとコールバックが呼ばれ、タスクは失敗として記録されます。
- **Cron、記述子、インターバル** — 5 フィールドの cron、`@daily` などの記述子、`@every` インターバルを組み合わせて使えます。
- **最小ヒープのイベントループ** — 次回の発火時刻を最小ヒープで管理するため、実行中でもタスクの追加と削除ができます。
- **グレースフルシャットダウン** — `Stop` は、実行中のタスクがすべて終わってから完了するコンテキストを返します。

## アーキテクチャ

> [アーキテクチャ全体](./architecture.ja.md)

```mermaid
graph TB

    App[呼び出し側] --> Cron[Cron スケジューラ]
    Cron --> Parser[式パーサー]
    Cron --> Heap[タスク最小ヒープ]
    Heap --> Loop[イベントループ]
    Loop -->|依存なし| Runner[タスク実行]
    Loop -->|依存あり| Depend[依存サブシステム]
    Depend --> Workers[ワーカープール]
    Workers --> Runner
    Runner --> State[状態更新]
```

## ライセンス

このプロジェクトは [MIT LICENSE](../LICENSE) のもとで公開されています。

## Author

Just [open an issue](https://github.com/pardnchiu/go-scheduler/issues/new) to share an idea.

<a href="https://github.com/pardnchiu/go-scheduler/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=pardnchiu/go-scheduler&cache_bust=2026-10-07" alt="go-scheduler contributors" />
</a>

---

©️ 2025 [邱敬幃 Pardn Chiu](https://www.linkedin.com/in/pardnchiu)

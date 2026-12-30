최종 업데이트: 2026-12-06

> [!NOTE]
> 이 README는 [SKILL](https://github.com/agenvoy/skill-readme-generate)로 생성되었습니다.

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
<a href="../README.md">English</a> · <a href="./README.zh.md">繁體中文</a> · <a href="./README.ja.md">日本語</a> · <strong>한국어</strong> · <a href="https://go-scheduler.pardn.io/ko/">문서</a>
</p>

---

> cron 표현식, 태스크 의존성 체인, 실행 타임아웃, 그레이스풀 셧다운을 지원하는 cron 작업용 Go 태스크 스케줄러

## 목차

- [기능](#기능)
- [아키텍처](#아키텍처)
- [라이선스](#라이선스)
- [Author](#author)

## 기능

> `go get github.com/pardnchiu/go-scheduler@latest` · [문서](./doc.ko.md)

- **태스크 의존성 체인** — `[]Wait`로 선행 태스크를 선언하고, 선행 태스크가 실패했을 때 Stop과 Skip 중 하나를 선택합니다.
- **타임아웃과 콜백** — 태스크마다 실행 시간 상한을 둘 수 있습니다. 타임아웃이 발생하면 콜백이 호출되고 태스크는 실패로 표시됩니다.
- **Cron, 디스크립터, 인터벌** — 5필드 cron, `@daily` 같은 디스크립터, `@every` 인터벌을 섞어서 사용할 수 있습니다.
- **최소 힙 이벤트 루프** — 다음 실행 시각을 최소 힙으로 관리하므로 실행 중에도 태스크를 추가하거나 제거할 수 있습니다.
- **그레이스풀 셧다운** — `Stop`은 실행 중인 태스크가 모두 끝난 뒤에야 완료되는 컨텍스트를 반환합니다.

## 아키텍처

> [전체 아키텍처](./architecture.ko.md)

```mermaid
graph TB

    App[호출자] --> Cron[Cron 스케줄러]
    Cron --> Parser[표현식 파서]
    Cron --> Heap[태스크 최소 힙]
    Heap --> Loop[이벤트 루프]
    Loop -->|의존성 없음| Runner[태스크 실행]
    Loop -->|의존성 있음| Depend[의존성 서브시스템]
    Depend --> Workers[워커 풀]
    Workers --> Runner
    Runner --> State[상태 업데이트]
```

## 라이선스

이 프로젝트는 [MIT LICENSE](../LICENSE)에 따라 배포됩니다.

## Author

Just [open an issue](https://github.com/pardnchiu/go-scheduler/issues/new) to share an idea.

<a href="https://github.com/pardnchiu/go-scheduler/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=pardnchiu/go-scheduler&cache_bust=2026-10-07" alt="go-scheduler contributors" />
</a>

---

©️ 2025 [邱敬幃 Pardn Chiu](https://www.linkedin.com/in/pardnchiu)

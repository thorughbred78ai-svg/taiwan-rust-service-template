# Taiwan Rust Service Template — Start a Taiwan open-data service in minutes

> **Pain point:** Every service in this series re-implemented the same plumbing — socket activation, idle exit, bind config, bilingual UI, health checks, CI, security docs. This template is that plumbing, once, as a shared crate plus a runnable axum skeleton.

[English](#english) | [繁體中文](#zh-tw)

**One-line install:** `git clone https://github.com/thorughbred78ai-svg/taiwan-rust-service-template && cd taiwan-rust-service-template && cargo run --release → http://127.0.0.1:8936`

**Ecosystem:** [Taiwan GIS AI](https://github.com/thorughbred78ai-svg/taiwan-gis-ai) · [Gov Data MCP](https://github.com/thorughbred78ai-svg/taiwan-gov-data-mcp) · [Showcase](https://thorughbred78ai-svg.github.io/)

![Screenshot](docs/screenshot.png)

[![License: MIT OR Apache-2.0](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Rust](https://img.shields.io/badge/Rust-axum-orange.svg)](https://www.rust-lang.org/)
[![Creator](https://img.shields.io/badge/Creator-HHHuang-blue.svg)](https://github.com/thorughbred78ai-svg)

---

<a id="english"></a>

## English

Shared template for the Taiwan open-data Rust service series (40+ MIT tools). Copy it, rename, plug in a data source — the operational conventions are already wired and tested.

### What's inside
- **Shared crate** `crates/service-core`: bind resolution (`BIND_ADDR` > `PORT` > `127.0.0.1:<default>`), idle tracking, `/healthz` payload, bilingual helpers — pure, unit-tested, no I/O.
- **axum skeleton** (`src/main.rs`): bilingual zh-TW/English UI, `GET /healthz`, `GET /api/health`, `GET /api/info`.
- **systemd socket activation** (fd 3 via `LISTEN_FDS`) + **idle exit after 600s** (`IDLE_TIMEOUT_SECS`, `0` disables) through graceful shutdown, so low-frequency services cost ~0 RAM while unused. Units in `systemd/`.
- **Graceful everything**: Ctrl-C / SIGTERM / idle all drain in-flight requests; a bind failure exits `1` with an actionable message instead of panicking (release is `panic=abort`, so a panic would be a SIGABRT coredump).
- **mimalloc** global allocator by default (feature `mimalloc`); run with `MIMALLOC_PURGE_DELAY=0` as in the systemd unit.
- **Maintenance automation**: Dependabot (cargo + GitHub Actions, weekly), CI matrix (Linux/macOS/Windows × stable, plus beta, fmt, clippy), `cargo audit` workflow, release-plz for changelog/version PRs.
- **Docs set**: [SECURITY](SECURITY.md) · [BUILD](docs/BUILD.md) · [PRIVACY](docs/PRIVACY.md) · [API](docs/API.md) · [SKILL](SKILL.md) · [MCP](mcp/README.md) · [Telegram example](telegram/README.md).

### Run
```sh
cargo run --release            # http://127.0.0.1:8936
PORT=9000 cargo run --release  # PORT overrides the default port
BIND_ADDR=127.0.0.1:9001 cargo run --release  # BIND_ADDR wins over PORT
IDLE_TIMEOUT_SECS=0 cargo run --release       # never idle-exit
```

### Start a new service from this template
1. Copy the repo; rename the package, `SERVICE`, `DEFAULT_PORT`, and the systemd units.
2. Keep `crates/service-core` as-is (or depend on it by path/git from sibling services).
3. Add your routes and data source. Label gaps honestly: unreadable data is "cannot determine" (無法判讀), never "safe/good".
4. Ship every user-visible string in zh-TW **and** English, data-driven lists included.
5. Keys only via environment files (mode 600), never in the repo. Run a secret scan before the first push.

### Honest limits
- This is a template, not a data service: `/api/info` is static, there is no upstream fetch, auth, or persistence.
- Socket activation and SIGTERM handling are Unix-only; on Windows the binary binds directly and stops on Ctrl-C.
- Unofficial tooling; always defer to the official source for any real data you add.

---

<a id="zh-tw"></a>

## 繁體中文

台灣開放資料 Rust 服務系列（40+ MIT 工具）的共用模板。複製、改名、接上資料來源即可，運維慣例已接好並有測試。

### 內容
- **共用 crate** `crates/service-core`：綁定位址解析（`BIND_ADDR` > `PORT` > `127.0.0.1:<預設埠>`）、閒置追蹤、`/healthz` 格式、雙語輔助——純函式、有單元測試、無 I/O。
- **axum 骨架**（`src/main.rs`）：繁體中文／英文雙語 UI、`GET /healthz`、`GET /api/health`、`GET /api/info`。
- **systemd socket activation**（`LISTEN_FDS` fd 3）＋ **閒置 600 秒退出**（`IDLE_TIMEOUT_SECS`，`0` 停用），經優雅關閉排空進行中請求；低頻服務閒置時近乎零記憶體。Unit 在 `systemd/`。
- **全面優雅退出**：Ctrl-C／SIGTERM／閒置都排空請求；綁定失敗以 exit `1` 加可行動訊息結束，不 panic（release 為 `panic=abort`，panic 會變 SIGABRT coredump）。
- **mimalloc** 預設全域配置器（feature `mimalloc`）；執行時設 `MIMALLOC_PURGE_DELAY=0`（見 systemd unit）。
- **維護自動化**：Dependabot（cargo＋GitHub Actions，每週）、CI matrix（Linux/macOS/Windows × stable，另加 beta、fmt、clippy）、`cargo audit` workflow、release-plz 產生 changelog／版號 PR。
- **文件組**：[SECURITY](SECURITY.md) · [BUILD](docs/BUILD.md) · [PRIVACY](docs/PRIVACY.md) · [API](docs/API.md) · [SKILL](SKILL.md) · [MCP](mcp/README.md) · [Telegram 範例](telegram/README.md)。

### 執行
```sh
cargo run --release            # http://127.0.0.1:8936
PORT=9000 cargo run --release  # PORT 覆寫預設埠
BIND_ADDR=127.0.0.1:9001 cargo run --release  # BIND_ADDR 優先於 PORT
IDLE_TIMEOUT_SECS=0 cargo run --release       # 永不閒置退出
```

### 用此模板開新服務
1. 複製 repo；改 package 名、`SERVICE`、`DEFAULT_PORT` 與 systemd unit 名。
2. `crates/service-core` 原樣保留（或由其他服務以 path/git 依賴）。
3. 加上你的路由與資料來源。缺口誠實標示：讀不到的資料是「無法判讀」，絕不標「安全／良好」。
4. 所有使用者可見字串同時提供繁體中文與英文，包含資料驅動清單。
5. 金鑰只放環境檔（mode 600），絕不進 repo。首次 push 前跑 secret scan。

### 誠實邊界
- 這是模板不是資料服務：`/api/info` 為靜態內容，無上游抓取、登入或持久化。
- Socket activation 與 SIGTERM 處理僅 Unix；Windows 直接綁定、Ctrl-C 停止。
- 非官方工具；接上真實資料後，正式資訊以官方來源為準。

Creator: HHHuang · License: MIT OR Apache-2.0

---

## Offline behaviour / 離線行為

- 繁體中文：範本骨架（UI、/healthz、/api/info）完全在本機執行、無上游抓取，斷網可正常啟動與試用；複製後自行接上的資料來源，其離線行為須由新服務另行說明。
- English: The template skeleton (UI, /healthz, /api/info) runs entirely locally with no upstream fetch, so it starts and can be tried offline; any data source you wire in after copying it needs its own offline-behaviour note.

## Batch C flagship parity / 旗艦比照改版 (2026-12-31, unreleased / 未發布)

- 日夜主題：Primer 色票 + Linear 字體/圓角/陰影，右下角切換鈕（附加 CSS/JS，
  不改原版面結構與操作），localStorage `hhhuang-theme`，預設跟隨系統。
  Day/night Primer+Linear theme via additive CSS/JS; original layout/operations unchanged.
- 六語 UI（部分翻譯）：繁體中文/English/日本語/한국어/Français/Deutsch，
  僅 AI 狀態卡與主要文案；未譯內容維持繁中/英文並如實標示。README 另有
  ja/ko/fr/de 摘要存根（非全文）。Six-language UI is partial, labelled honestly.
- 本機 AI 狀態卡：`GET /api/ai/status`、`POST /api/ai/start|stop`（僅切換本服務
  AI 閘門，不啟停共用 Ollama）；負載/溫度自動降載（≥85°C 小模型、≥90°C 延後
  推論且不升級雲端）；讀不到負載/溫度 = `cannot_judge`，不代表閒置/安全。
  AI 輸出需專家最終判斷，不取代專業判斷。
- 證據/PMTiles 標示：`GET /api/evidence` 公布證據類別（observed/satellite/
  model/registry/statistics/cannot_judge）；範本預設不含 GIS 圖磚，PMTiles 明示 cannot_judge，衍生服務依適用性整合。
- 離線行為：本機服務（127.0.0.1:8936）可離線啟動；CDN/圖磚/上游即時資料
  需連網，斷網時可能空白、缺漏或過期，不得視為即時或安全結論
  （cannot_judge ≠ 安全）。未提供 service worker（除非本套另有說明）。
  Offline: local service starts offline; CDN/tiles/upstream data need connectivity.
- 截圖：docs/screenshot.png（本批以本機 headless Chromium 重拍，見 FLAGSHIP-PARITY）。
- 授權/作者：MIT · HHHuang。無密鑰、無個資；金鑰一律由使用者本機填入。

# Changelog

All notable changes to `antigravity-codex-mcp` will be documented in this file.

## [3.1.1] - 2026-12-05

### Fixed
- **Overview Hero Card Horizontal Overflow (`ui/src/dashboard.ts`)**: Constrained CSS grid tracks with `minmax(0, 1fr)` on `.dash`, `.dashboard-tab`, `.section`, `.orb-hero`, `.orb-head-info`, and `.orb-step-list`, converted `.orb-sub` (2-line wrap) and `.orb-step-label` (3-line wrap) to wrap long prompts/steps cleanly, and locked `.orb-step-ts` (`flex: none; white-space: nowrap`) so card bounds stay intact on long payloads.

### Docs
- **Real-World Usage Screenshots (`docs/images/real-usage-sidebar.jpg`, `docs/images/real-usage-monitor.jpg`)**: Added live Antigravity Orchestrator split-pane (`Codex Status`) and `Codex Monitor` screenshots to `README.md` and `README.en.md`.

## [3.1.0] - 2026-12-05

### Added
- **Session Hygiene & Classification (`codex_mcp/client.py`, `ui/src/dashboard.ts`)**: MCP `thread/start` now defaults to `ephemeral: true` (`CODEX_PERSIST_THREADS=1` opt-out) to avoid cluttering Codex Desktop's sidebar. Added `session_key` auto-reuse across related workspace calls, `close_project` in `codex_manage_threads`, project filter + `By Thread` grouped timeline view, and project-grouped thread controls in Codex Monitor.
- **Custom Relay Remote `/models` Picker (`codex_mcp/providers.py`, `ui/src/dashboard.ts`)**: Added `fetch_models` action in `codex_app_providers` with live remote `/models` fetching, multi-select modal picker, and secret masking on errors.
- **Enterprise Relay TLS Compatibility (`codex_mcp/providers.py`)**: Added `_build_ssl_context()` clearing Python 3.13's strict `VERIFY_X509_STRICT` flag by default (preserving `CERT_REQUIRED`, CA chain, expiry, and hostname verification) while supporting optional per-provider `insecure_skip_verify` for self-signed enterprise relays.
- **Extensible Settings Center (`codex_mcp/settings.py`, `codex_app_settings`)**: Added declarative feature toggles stored in `~/.gemini/config/codex-mcp-settings.json` (`CODEX_SETTINGS_FILE` override), covering `show_codex_quota`, `show_deepseek_balance`, `fresh_quota_on_open`, and `ephemeral_threads`.
- **Live Quota on Open & DeepSeek Official Balance**: Added `fresh_quota_on_open` gating so Codex Monitor waits for live quota refresh instead of rendering stale cache, plus DeepSeek `GET /user/balance` card alongside Codex official 5h/weekly quota.
- **Automated GitHub Release CI & Test Teardown Stability (`.github/workflows/release.yml`, `codex_mcp/client.py`, `tests/test_task_safety.py`)**: Added tag-triggered (`v*`) Release workflow that runs tests/UI build and publishes changelog notes via `gh release`; joined tracked background worker threads in `shutdown()` to eliminate Windows `WinError 32` and Python 3.11 CI test races.

### Improved
- **Right Sidebar Wrapping & Execution Context (`ui/src/sidebar.ts`)**: Replaced cramped grid truncation with clean multi-line wrapping and richer execution context (`provider`, `model/effort`, `project`, `#session_key`, `summary`, tokens).

## [3.0.0] - 2026-12-05

### Added
- **Dual-Engine Third-Party / Relay API & DeepSeek Support (`codex_mcp/providers.py`)**: Added a zero-dependency OpenAI-compatible HTTP/SSE provider engine alongside Official Codex without modifying `~/.codex/config.toml`. Includes one-click presets for **DeepSeek Official** (`deepseek-reasoner`, `deepseek-chat`), **OpenRouter**, and **Custom Relays**.
- **Strict Secret Isolation (`codex_app_providers`)**: Stored provider configs locally in `~/.gemini/config/codex-mcp-providers.json` (`CODEX_PROVIDERS_FILE` override) with support for `env:VAR_NAME` references and masked key output (`sk-****xxxx`)—raw keys are never exposed to the main LLM.
- **Autonomous Namespaced Routing & Multi-Turn Threads**: `codex_list_models` merges enabled provider models under `<provider_id>/<model_id>` (e.g., `deepseek/deepseek-reasoner`); `codex_ask` routes automatically by prefix or `ext-*` `thread_id`, parses DeepSeek `reasoning_content`, tracks `usage` tokens, and integrates with `codex_manage_threads`.
- **Codex Monitor Providers Tab & Source Badges (`ui/src/dashboard.ts`)**: Added the new「模型源 / Providers」tab with protected Official Codex card, DeepSeek/relay cards, enable toggles, live connectivity testing, Add/Edit modal with tag editor, and provider badges/filters in Overview, Timeline, and System tabs.

## [2.2.0] - 2026-12-02

### Added
- **7-State Phase-Aware Morphing Particle Orb (36px / 40px)**: Compacted orb dimensions and added distinct physics per execution stage—`idle` (quiet breathing ring), `connecting` (sonar radar ripples), `thinking` (3D neural sphere + synapse pulses), `coding` (dual orbital helix streams), `executing` (kinetic core + amber sparks), `completed` (elastic burst → dotted ring + animated `✓`), and `failed` (damped tremor → coral ring + `×`), with automatic `visibilitychange` background sleep.
- **Unified Linear Icon Library & Micro-Interactions (`ui/src/icons.ts`)**: Added crisp 1.5px linear SVG icons across tabs, KPIs, buttons, and per-`step.kind` checklist items, plus 360° refresh spin, copy-to-checkmark pop-in feedback, glass shimmer progress bars, and hover lift transitions.
- **Upgraded Quota & Chart Visuals**: Added 28px SVG Mini Ring Gauges to the official 5h/weekly quota cards, plus subtle horizontal gridlines and custom frosted-glass hover tooltips to the 7-day activity chart.
- **Activity-Based Idle Timeout Renewal**: Raised default timeouts (`ask=600s`, `run=900s`, `start=1800s`, `CODEX_DEFAULT_TIMEOUT_SEC` override) and automatically extend idle deadlines while Codex emits active events so long-thinking runs are never cut short.

### Improved
- **Zero-Flicker DOM Diffing & Skeletons**: Added signature-based DOM updates to prevent 3s polling from interrupting hover states or animations, plus skeleton loading states and zero-flash dark theme initialization.
- **Input Validation Hardening**: Added strict parameter validation for strings, `timeout_sec`, and `limit` in `run_server.py`.

## [2.1.0] - 2026-11-30

### Added
- **Dedicated Execution-Only Right Sidebar (`codex_open_status` / `ui://codex/sidebar.html`)**: Cleanly separated from the global dashboard—shows only live/recent task progress, 4-state morphing particle orb, step checklist, and changed-file chips with zero clutter.
- **Official 5-Hour & Weekly Codex Quota (`codex_app_quota`)**: Reads live subscription rate limits directly from OpenAI's official `account/rateLimits/read` RPC (60s cache, zero reverse-engineering) and renders remaining percentages, reset countdowns, and free reset credits in the global dashboard.
- **4-State Morphing Particle Orb**: Smoothly transitions between `running` (3D rotating Fibonacci constellation sphere), `completed` (dotted circle ring + animated center checkmark `✓`), `idle` (quiet dotted ring), and `failed` (coral ring + `×`), automatically pausing animation frames when settled.

## [2.0.0] - 2026-11-30

### Added
- **Frosted Graphite UI v2.0**: Clean, Apple/Raycast-inspired minimalist redesign for both the inline Call Card and Codex Monitor dashboard, with automatic Dark/Light host theme sync and CSS Container Query adaptation for narrow Antigravity sidebars (`< 560px`) and wide Bento layouts.
- **Full ZH / EN Bilingual UI Switching**: Instant language toggle in both Call Card and Monitor persisted via `localStorage` with automatic locale detection.
- **Official Protocol Health (`codex_app_health`)**: New app-only MCP tool surfacing live official `codex app-server --stdio` transport verification, auth mode (`ChatGPT Official Session` / `Official API Key`), binary path, zero external proxy guarantee, and UI bundle health directly in the Monitor UI.
- **Modular `codex_mcp/` Package**: Split `codex_client.py` into `discovery.py`, `git_audit.py`, `telemetry.py`, `client.py`, and `__version__.py` while preserving backward-compatible imports and zero external Python dependencies.
- **Enhanced Card & Timeline UX**: Fixed file-chip status badges (`M`/`A`/`D`) with directory/filename separation, added lightweight Markdown rendering for summaries, live step strips in running async cards, single-metric `Calls / Tokens` 7-day chart switcher, "With Files" filter, and JSON export.
- **GitHub Engineering Polish**: Bilingual `README.md` (English) + `README.zh-CN.md` (Chinese), GitHub Actions cross-platform CI matrix, `pyproject.toml`, and issue templates.

### Improved
- **Telemetry Caching & Capacity**: Added `(mtime_ns, size)` in-memory cache to `TelemetryStore` and raised retention capacity to 2,000 records.
- **Unified Versioning**: Single `__version__` source shared across MCP `serverInfo`, Codex `clientInfo`, and `--doctor`.
- **Clean Shutdown**: Automatic cleanup of temporary `codex-mcp-ask-*` directories on exit.

## [1.2.0] - 2026-11-29
- Backend hardening (non-blocking stdio thread pool, per-thread turn locks, 60-line stderr ring buffer, dirty-worktree Git fingerprint audit) and `--doctor` CLI self-check.
- Initial MCP App Call Card and Monitor Dashboard release.

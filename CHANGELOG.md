# Changelog

## Unreleased (server)

- Free plan limits raised: 30 different charts and 1,500 tool calls a month (before: 10 and 300). 20 calls a minute is
  unchanged.
- New `year_boundary: "dongji_junggi"`: the year changes at the winter solstice (동지) and each month starts at its
  middle term (중기: 동지, 대한, 우수 ...) instead of the solar term (절기). The luck-cycle start age is counted to the
  middle term as well. `basis.month_boundary` says which rule was used. The default (`ipchun`, solar terms) is unchanged.
- `year_boundary` is now accepted by every tool that takes a birth (luck cycles, calendar, reading context and the plan
  tools), so a person charted with `dongji` gets the same basis everywhere. Before, only `saju_chart` took it.

## 2.1.2 (2026-12-19)

- Added Korean search terms to the npm and MCP Registry descriptions. The README and bundled connection guide now distinguish the Nangman ChatGPT app from the 24PLUS MCP tools.
- Includes the v1.0 Myeongri guideline resource and reading prompt updates already on main. The default stdio bridge is unchanged.

## 2.1.1 (2026-11-22)

- Fixed on the server: choosing the early Rat hour (`zi_hour: "early"`, 조자시) now moves births from the start of the
  Rat hour to the next day, as documented. Before this fix the server always used the late rule. Since 2.0 early is the
  default, so births between about 23:30 and 00:30 (Korea) can show a different day pillar than before.
- `boundary-cases/`: case zi-2 recomputed (day pillar 辛巳), and the notes for zi-1 to zi-3 explain the solar-time basis.

## 2.1.0 (2026-11-22)

- The npm bridge shows something useful before you have a key: `cafe_mcp_sample` returns real CAFE engine results for
  tricky births computed in advance (Lichun, the Rat hour, daylight saving, longitude), with the basis the engine used,
  next to `cafe_mcp_setup`.

## 2.0.0 (2026-11-22)

- **Rat hour default is now `early` (조자시)**: the day changes when the Rat hour (子時) starts, 23:30 with the Korean
  longitude correction. Every tool uses the same rule. Pass `zi_hour: "late"` (야자시) to keep a birth before midnight
  on the same day. 24PLUS and 낭만만세력 use the same default.
- **The npm package is back as a stdio bridge.** `npx -y @dangamsoft/cafe-mcp` with `CAFE_MCP_KEY=mcp_live_...` gives
  clients that only start local servers the same tools and prompts as `https://mcp.24plus.ai.kr/mcp`. Nothing is
  calculated locally. Without a key it lists one `cafe_mcp_setup` tool that explains how to get one.
- `server.json` lists the npm package again (stdio, `CAFE_MCP_KEY`) next to the remote server.

## 2026-11-20

- `saju_chart` returns `basis`: year boundary, month boundary, zi hour, time correction, daylight saving, time unknown.
- `saju_chart` options: `year_boundary` (`ipchun` default, `dongji`), `zi_hour` (`late` default, `early`), `detail` (`full` default, `summary`).
- Everyday date and time forms are accepted (`1990/5/15`, `19900515`, `1990년 5월 15일`, `2:30 PM`, `오후 2시 30분`). Input errors now say how to fix the call, with an example.
- New prompts: *Explain my chart simply*, *My luck timing this year*, *Check a date in the Saju calendar*.
- New: [`boundary-cases/`](boundary-cases/) (24 cases on Lichun, solar terms, zi hour, longitude, DST, UTC+8:30, leap months) and guides in [`docs/guides/`](docs/guides/).

## 2026-11-08

- cafe-mcp is free only: 9 read-only tools with a 24PLUS account. The planned Plus plan and the engine-judgment tools
  (`chart_structure`, `useful_element`, `luck_index`) are no longer listed; engine judgments are offered through the
  CAFE Core API under a business agreement.
- README and ontology README: accuracy figures for the useful element are removed, since the useful element is no longer part of the public tools.
- PRIVACY.md rewritten for the signed-in server, including that the local npx wrapper also sends birth data to the 24PLUS server.

## v1.1.0 (2026-10-18)

The remote server at `https://mcp.24plus.ai.kr/mcp` is now the 24PLUS MCP gateway. Same URL, new server.

- **Sign-in required.** claude.ai and ChatGPT connect with OAuth (sign in to 24PLUS once, then allow). Clients without OAuth use a personal key (`mcp_live_...`) from https://24plus.ai.kr/my.
- **Free plan:** 10 different charts a month, 300 tool calls a month, 20 calls a minute. Charts you have already looked up do not count again.
- **Tools:** `saju_chart`, `luck_cycles`, `saju_reading_context`, `manse_calendar`, `find_dates_by_pillars`, `find_birthplace`, `lookup_term`, `search_classics`, `read_classic`. The engine judgments `chart_structure`, `useful_element` and `luck_index` move to the Plus plan (launching soon).
- Removed from the free server: `gyeokguk`, `yongshin_candidates`, `ohaeng_balance`, `eumyang_johu` (their content is in `saju_chart` and the Plus tools).
- The npm package `@dangamsoft/cafe-mcp` (stdio) is deprecated and no longer listed in `server.json`. Use the remote URL.

## v1.0.4 (2026-09-27)

Births anywhere in the world. Contract stays 1.0: optional inputs only.

- New optional `longitude` with any IANA `timezone`: the birth clock time is converted with the zone's daylight saving and historical offsets (from the runtime's IANA data), then to local mean solar time (longitude × 4 min). The backend is told not to add the Korea-meridian correction (`option4=false`).
- `input_echo.timezone` shows the conversion, e.g. `America/New_York UTC-4 DST → local solar 11:04 (-56 min)`.
- A non-Korean timezone without `longitude` (or `loc`) is rejected with `field: "longitude"`; lunar dates outside Korea must be given as solar dates.
- Unchanged without these fields: Korea time with the usual 30-minute correction.
- Needs backend `/try/panels` with the `option4` field (d25mcp_api handlers/try_handler.py, 2026-09-27).

## v1.0.3 (2026-09-27)

Readability for global clients. Contract stays 1.0: only optional fields were added.

- Chart tools return an English text summary first; the Korean engine basis follows it. New optional fields `summary_en` and `highlights` (pillars, Day Master, Ten Gods, structure, element ratios, yin-yang and climate states, method votes) in English.
- Five Elements basis is labelled everywhere: `weighted` (hidden stems included, as in `ohaeng_balance`) and `surface` (eight visible characters, as used by `gyeokguk`). `saju_chart` shows both.
- `gyeokguk` explains the structure: which pillar position the engine took it from (month, hour or year stem, or the month branch), plus the Yang Blade / Prosperity naming and Kui Gang note. It also fetches the chart panels for this (cached by the backend per day).
- `manse_calendar`: solar terms get `name_en`; on the 12 month-starting terms (節) a `pillars_change` object gives the exact switch time and the month (and at Lichun, year) pillar that applies before it.

## v1.0.2 (2026-09-27)

Directory metadata only. No change to tools, inputs or outputs (contract stays 1.0).

- Every tool now also carries `annotations.title` and `destructiveHint: false` (required by the Claude connectors directory).
- The daily-cap error no longer suggests running locally (the local package uses the same engine).
- `PRIVACY.md` added and shipped in the package.
- `glama.json` gains its `$schema`.

## v1.0.1 (2026-09-27)

Remote server load guard. No change to tools, inputs or outputs (contract stays 1.0).

- `cafe-mcp-http`: tool calls are capped per IP per minute (`RATE_LIMIT_PER_MIN`, default now 20), in flight at once (`MAX_CONCURRENT_CALLS`, default 3, over the cap returns a "busy, retry" error) and per day (`DAILY_CALL_LIMIT`, default 5000, resets 00:00 KST). `initialize`, `tools/list` and `ping` only count toward the per-IP limit.
- Opening `/mcp` in a browser now redirects to the documentation instead of showing a JSON error.
- `/health` reports calls in flight and calls today.

## v1.0.0 — 2026-09-26

First stable contract ([spec](./docs/MCP_V1_SPEC.md)): tool names, input/output schemas and error codes are frozen until 2.0.
All tools are free. v0.6 arguments keep working. (0.9.0 was prepared but not published; its changes ship here.)

### Added
- **Remote server** (`http.js`, bin `cafe-mcp-http`): MCP Streamable HTTP, stateless, JSON responses, per-IP rate limit, `/health`. Hosted at `https://mcp.24plus.ai.kr/mcp`.
- **`manse_calendar`** tool: day, month and year pillars, lunar dates, solar terms with exact start time (KST), 손없는날 / 황도일 flags for a month or a single day. No birth data needed.
- **Structured output**: every tool returns `structuredContent` validated by an `outputSchema`
  (`engine`, `contract`, `tool`, `input_echo`, `basis`, `data.panels`, `links`, `disclaimer`) plus a short text summary.
- **Input validation** (zod): real calendar dates 1900–2100, ISO `YYYY-MM-DDTHH:mm` or legacy 12 digits.
- Readable option names: `sex`, `calendar`, `lunar_leap_month`, `rat_hour_rule`, `year_boundary` (legacy `gender`, `is_lunar`, `is_leap_year`, `option1`, `option2` still accepted).
- Tool `title`s and annotations (`readOnlyHint`, `openWorldHint`, `idempotentHint`).
- Resource `cafe://ontology` (bundled OWL 2 Turtle) and prompt `full_reading`.
- Contract tests (`npm test`, mocked backend) and CI on Node 18/20/22 with `npm pack` and stdio checks.

### Changed
- Errors are stable codes (`invalid_input`, `rate_limited`, `timeout`, `backend_unavailable`), returned with `isError` and a JSON text block `{"error": {...}}` (no `structuredContent`, so clients that validate output schemas accept them); backend error bodies are no longer forwarded.
- Moved to `McpServer.registerTool`; server factory in `server.js`, `index.js` is the stdio entry.
- Version is read from `package.json` (single source).
- Removed the marketing line appended to raw JSON; the web link now lives in `links.web` and the text summary.

## v0.6.4 — 2026-06-20

### Added
- **saju_chart** now includes Spirit Stars (神殺 / 신살) and Twelve Life Stages
  (十二運星 / 십이운성) annotations on each pillar, alongside the existing pillars,
  Ten Gods, and five-element ratios. (Backend: `saju` preset gains the
  `anal_sinsal` panel via `bas_sal`.)

### Changed
- Improved all five tool descriptions for clarity and tool-selection accuracy
  (TDQS) — each now states its actual returned fields and adds Korean/English
  trigger phrases.

## v0.6.3 — 2026-06-18

### Fixed
- **`server.json` install metadata** — added `runtimeHint: "npx"` and
  `registryBaseUrl: "https://registry.npmjs.org"` to the npm package entry so
  installers/indexers (Glama, registry) can resolve and launch the stdio
  package. Fixes Glama "cannot be installed" + empty-tools indexing.

### Changed
- README: corrected stale "planned MCP integration" wording and the
  `MCP-planned` badge to reflect the live server (v0.6.3).
- LICENSE: filled the Apache-2.0 copyright placeholder (`Dangamsoft`) for
  cleaner SPDX/license detection.

## v0.6.2 — 2026-06-11

### Added
- **[기본정보] text header** prepended to every tool output — the backend-built
  `base_info_text` (pillars in hour-day-month-year order, calendar & season
  basis, gender, age, luck-cycle start, current major/yearly luck, Rat-hour
  rule). Same header the 24Plus web prompt uses; values derive from the actual
  chart computation, so the header always matches the chart. Backends without
  the field → no header (safe with older backends).
- **Chart option inputs** on all 5 tools (backend already accepted these):
  - `option1` — Rat-hour (자시) rule: `0` Ya-jasi (default) / `1` Jo-jasi
  - `option2` — year-pillar season basis: `0` Ipchun (default) / `-1` Dongji
  - `loc` — birthplace region ID for overseas births
  - `is_leap_year` — lunar leap-month flag (with `is_lunar`)
  - `time_unknown` — marks the hour pillar as estimated in the header
  Strict coercion: only exact enum values are forwarded (e.g. only `-1` means
  Dongji; anything else falls back to the Ipchun default).
- `X-Channel: mcp` request header — channel marker for backend usage
  analytics (`mcp_usage_log`). Older backends ignore it.

## v0.6.1 — 2026-06-11

### Added
- `mcpName: io.github.dangamsoft/cafe-mcp` in `package.json` for Official MCP
  Registry ownership verification.
- `server.json` (registry metadata) for publishing to registry.modelcontextprotocol.io.

### Fixed
- `bin` value `./index.js` → `index.js` (npm 11 publish-time validation
  stripped the `./`-prefixed entry, breaking `npx`).

## v0.6.0 — 2026-06-01

### Added
- Local (stdio) MCP server (`index.js`) exposing **5 free birth-chart tools** —
  `saju_chart`, `ohaeng_balance`, `gyeokguk`, `eumyang_johu`,
  `yongshin_candidates` — forwarding to the 24Plus backend `POST /try/panels`
  (panel-extracted safe data only; no raw engine output).
- Published as `@dangamsoft/cafe-mcp` on npm.

## v0.5.3 — 2026-05-03

### Fixed
- `ontology/cafe-ontology.ttl` 헤더 정합 수정:
  - `owl:versionInfo`: `0.4.0` → `0.5.3` (패키지 버전과 일치)
  - rdfs:comment 표현 정리

### Changed
- `ontology/README.md`:
  - Version 배지: `0.5.0` → `0.5.3`
  - 다이어그램 표현을 메인 README와 통일 (ML ensemble)
  - Changelog 섹션 정리 + v0.5.3 entry
- 메인 `README.md` Version 배지: `0.5.1` → `0.5.3`

---

## v0.5.2 — 2026-05-02

### Added
- README의 Enterprise tier contact 이메일 명시: **info@dangamsoft.com**

### Confirmed
- Indie 가격: $19/mo
- Free quota: 30회/mo (cafe_analysis paid 기준)
- Enterprise contact: info@dangamsoft.com

---

## v0.5.1 — 2026-05-02

### Changed
- README 표현 정리 — 추상화 및 일부 항목 정리
- `Inference engine` 표현 추상화: `ML ensemble`
- `Calendar engine` 표현 단순화: multi-school options 중심
- `Built by` 섹션 단순화
- ontology/README의 CAFE 엔진 섹션도 동일 기준으로 정리

### Kept
- Performance 표 (91.10% / ROC AUC 97.76% / F1 / Precision / Recall) — 핵심 가치 제안
- `1,711 RDF triples`, `18 patterns`, `5 yongshin`, `75 sinsal` 온톨로지 통계
- Tier별 가격 노출 (Free / Indie $19 / Studio $99 / Business $499 / Enterprise)

---

## v0.5.0 — 2026-05-02

### Added
- **격국 종세격 (從勢格)** — `saju:FollowingMomentumPattern`
  - 식상·재성·관살 세 세력의 혼합 기세에 종(從)하는 격국
- **격국 종기격 (從氣格)** — `saju:FollowingChiPattern`
  - 두 오행이 결합된 큰 세력에 종하는 격국
  - 금수종(金水), 목화종(木火), 화토종(火土) 등
- 정격 10종 모두에 `saju:groundedIn saju:Jajupyeongjinjeon` 매핑 추가
- README에 `cafe_basic` / `cafe_analysis` 도구 명세 추가
- README에 5-tier Pricing 섹션 추가

### Changed
- 격국 분류 17종 → **18종** (정격 10 + 특수격 8 + 부모 2)
- 통합본 트리플 카운트: 1,672 → **1,711** (+39)
- 통합본의 EXTENDED PATTERN SUBCLASSES 중복 블록 제거

### Removed
- patterns.ttl의 중복된 EXTENDED PATTERN SUBCLASSES 섹션
- cafe-ontology.ttl 끝부분의 중복 lineage mapping 블록

### Fixed
- patterns.ttl 모듈 단독 파싱 검증 통과 (163 triples)
- 모든 모듈 단독/통합 파싱 일관성 검증

---

## v0.4.0 — 2026-05-02 (Initial public release)

### Initial public ontology release
- 격국 17종 (정격 10 + 특수격 6 + 부모 2)
- 용신 5종 (격국/억부/병약/조후/통관, 전왕 제외)
- 신살 75종
- 6대 고전 매핑
- 통합본 1,672 triples
- 옵션 B 라벨 정책 (음역 + 표준 영어)
- CC BY 4.0 라이선스

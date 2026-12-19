# Connect cafe-mcp to any AI app

cafe-mcp runs on the 24PLUS server at `https://mcp.24plus.ai.kr/mcp`. It is free with a 24PLUS account
(30 different charts and 1,500 tool calls a month). Pick the way your app supports.

## ChatGPT에서 어떤 서비스를 연결할까요?

### 오늘의 운세와 사주 풀이

1. [낭만만세력](https://chatgpt.com/plugins/plugin_asdk_app_6aed3f8d90648191bdd21d3f75f64c62)을 열고 **연결**을 선택합니다.
2. 대화에서 낭만만세력을 선택한 뒤 “호랑이띠 오늘 운세를 알려 줘”라고 물어보세요.
3. 개인 사주로 보려면 생년월일과 양력·음력, 성별, 태어난 시각을 알려 주세요. 시간을 모르면 “출생시간은 몰라”라고 적으세요.

### 만세력 원국과 대운을 데이터로 조회

맞춤 MCP 연결을 지원하는 환경에서 `https://mcp.24plus.ai.kr/mcp`를 추가하고 24PLUS에 로그인합니다.
연결한 뒤 아래 질문을 순서대로 사용해 보세요. 첫 질문은 가상의 예시입니다.

- “양력 2000년 1월 1일 오후 2시 30분 한국 출생 여성의 사주팔자를 표로 보여 줘. 일간과 일주를 구분해 줘.”
- “같은 사주로 대운의 시작 나이와 간지를 보여 줘.”
- “자평진전에서 정관격을 찾아 출전과 원문을 보여 줘.”

도구 목록에 `cafe_mcp_setup`만 보이거나 설정 안내가 나오면 아래에서 연결 방식과 키 설정을 확인하세요.
개인 키는 채팅창에 붙여 넣지 마세요.

## Apps that sign in (no key)

| App | How |
|---|---|
| claude.ai, Claude Desktop | Settings → Connectors → Add custom connector → `https://mcp.24plus.ai.kr/mcp`, then sign in to 24PLUS and allow |
| ChatGPT | Add a custom connector (MCP) with the same URL where your plan allows it, then sign in |

## Apps that take a URL and a key

Create a key at https://24plus.ai.kr/my, then:

```bash
claude mcp add --transport http cafe-mcp https://mcp.24plus.ai.kr/mcp --header "Authorization: Bearer mcp_live_..."
```

```json
{ "mcpServers": { "cafe-mcp": { "url": "https://mcp.24plus.ai.kr/mcp", "headers": { "Authorization": "Bearer mcp_live_..." } } } }
```

## Apps that only start local servers (npx)

```json
{ "mcpServers": { "cafe-mcp": { "command": "npx", "args": ["-y", "@dangamsoft/cafe-mcp"], "env": { "CAFE_MCP_KEY": "mcp_live_..." } } } }
```

The npm package is a bridge: it forwards each request to the server above and calculates nothing on your machine.
Before you add a key it lists two tools: `cafe_mcp_sample` (engine results for tricky births computed in advance)
and `cafe_mcp_setup` (how to get a key).

## First question to try

> Show my Saju chart. Born 1990-01-15 10:30, male.

Then ask about the current ten-year luck cycle, or which day pillars fall in a month you care about.

---
한국어 요약: 로그인 되는 앱(claude.ai·ChatGPT)은 주소만 넣고 로그인, 키를 받는 앱은 24plus.ai.kr/my 에서 키를 만들어 넣고,
로컬(npx)만 되는 앱은 `npx -y @dangamsoft/cafe-mcp` 에 `CAFE_MCP_KEY` 를 넣어요.

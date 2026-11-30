<p align="center"><img src="docs/images/logo.png" width="120" alt="toss-quant logo"></p>

# toss-quant: Toss Securities Open API × Claude

**English** · [한국어](#한국어)

toss-quant connects your own **Toss Securities (토스증권)** account to AI agents such as Claude and Cursor through a local **MCP server**.
Ask your agent "How is my portfolio doing today?" and it looks up your real holdings, profit and loss, prices, open orders and buying power.

- **Read-only by design:** the MCP server exposes no order, cancel or transfer tools.
- **Your keys stay on your computer:** credentials live in a local `.env` and are only sent to the official Toss Securities API.
- **Production details handled:** shared token cache (Toss allows one valid token per key), retries with `Retry-After`, automatic token refresh on 401, plain-language connection checks.

**Available on Agensi:** toss-quant is listed as a free skill on the [Agensi AI skill marketplace](https://www.agensi.io/skills/toss-securities-holdings-p-l-viewer-read-only), installable into Claude Code, Cursor and other agents.

| Ask your agent | One-command setup | Tools |
|---|---|---|
| ![Portfolio answer](docs/images/screenshot-1-portfolio.png) | ![Setup](docs/images/screenshot-2-setup.png) | ![Tools](docs/images/screenshot-3-features.png) |

<sub>Screenshots use sample data.</sub>

### MCP tools
| Tool | Returns |
|---|---|
| `list_accounts` | Your Toss Securities accounts |
| `get_holdings` | Positions with quantity, average price, last price, P/L and totals in KRW |
| `get_prices` | Current prices for KR (6-digit code) and US (ticker) stocks, up to 200 |
| `get_open_orders` | Orders waiting to be filled |
| `get_buying_power` | Cash available to buy with, KRW or USD |

### Quick start
1. Issue a `client_id` / `client_secret` at Toss Securities website → Settings → Open API, and register your public IP under Allowed IP management.
2. Run `python3 setup.py` (creates a venv, asks for your keys with hidden input, checks the connection).
3. Connect it: `python3 connect_claude.py` for Claude Desktop, or
   `claude mcp add toss -s user -e PYTHONPATH="$PWD" -- "$PWD/.venv/bin/python" -m toss_quant.mcp_server` for Claude Code.

### Roadmap
| Stage | Scope | Status |
|---|---|---|
| 1 | API client (token cache, retries, rate limits) | Done |
| 2 | Holdings / balance CLI | Done |
| 3 | Read-only MCP server for Claude | Done |
| 4 | Market data collection + backtest engine | Planned |
| 5 | Strategy implementation + dry run | Planned |
| 6 | Live orders (with mandatory safeguards) | Planned |

Tech: Python 3.10+, `requests`, `mcp` (FastMCP), `pytest`.

---

## 한국어

토스증권 Open API로 보유종목을 조회하고, Claude(MCP)에서 관리하며, 이후 퀀트 매매로 확장하는 프로젝트입니다.
[Agensi 스킬 마켓플레이스](https://www.agensi.io/skills/toss-securities-holdings-p-l-viewer-read-only)에 무료 스킬로 공개되어 있습니다.

## 진행 단계
| 단계 | 내용 | 상태 |
|---|---|---|
| 1 | API 클라이언트(토큰 캐시·재시도·레이트리밋 대응) | 완료 |
| 2 | 보유종목·잔고 조회 CLI | 완료 |
| 3 | Claude용 MCP 서버(읽기 전용) | 완료 |
| 4 | 시세 수집 + 백테스트 엔진 | 예정 |
| 5 | 전략 구현 + dry-run | 예정 |
| 6 | 실주문(안전장치 필수) | 예정 |

## 사전 준비 (본인 PC에서)
1. 토스증권 WTS → 설정 → Open API 에서 `client_id`/`client_secret` 발급
2. 같은 화면 **허용 IP 관리**에 이 코드를 실행할 PC의 공인 IP 등록 (미등록 IP는 403)
3. `cp .env.example .env` 후 키 입력 (`.env`는 gitignore 처리됨. 절대 커밋 금지)
4. `python -m venv .venv && . .venv/bin/activate && pip install -r requirements.txt`

## 사용
```bash
python -m toss_quant.cli accounts
python -m toss_quant.cli holdings
python -m pytest
```

## Claude 연동 (MCP)
Claude Code: `claude mcp add toss -- python -m toss_quant.mcp_server` (저장소 루트에서)
노출 도구: `list_accounts`, `get_holdings`, `get_prices`, `get_open_orders`, `get_buying_power` (조회 전용, 주문 도구 없음)

## 주의
- 토큰은 클라이언트당 1개만 유효합니다. 여러 프로세스가 각자 발급하면 서로 무효화되므로 `~/.cache/toss_quant/token.json`으로 공유합니다.
- API 데이터는 본인 매매 목적 외 제3자 배포 금지(공식 FAQ).
- 단기간 대량 주문은 어뷰징으로 제한될 수 있습니다.

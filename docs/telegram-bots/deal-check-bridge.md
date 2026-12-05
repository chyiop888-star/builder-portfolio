# Deal Check Telegram bridge

# Deal Check Telegram 橋接

A Cloudflare Worker, based on the grokbot-telegram architecture, connects Telegram chats to a Grok Bot routine. Deal Check is the live customisation of that bridge: group commands, engagement features, scheduled posts, and a split of duties with a Feiyang group-manager bot.

呢個 Cloudflare Worker 以 grokbot-telegram 架構為基礎，把 Telegram 對話接到 Grok Bot 例行程序。Deal Check 係呢條橋嘅正式定製版：群組指令、互動功能、定時訊息，以及同 Feiyang 群管機械人嘅分工。

The public-facing assistant is the Telegram bot `@deal_check_helper_bot`.

對外助手係 Telegram 機械人 `@deal_check_helper_bot`。

## Request path / 請求路徑

```
Telegram user
    → Telegram
    → POST /webhook  (worker checks the webhook credential in the header)
    → allowlist, address filter (groups: mention, command, or reply), dedupe
    → 200 to Telegram immediately
    → 👀 reaction + typing pulse (about every 3 seconds)
    → wake the Grok Bot routine with a short-lived reply token
    → Grok POST /send  (final: true, once per wake)
    → worker delivers sendMessage; the Telegram bot credential stays on the worker
```

Long jobs may send one short progress line first (`final: false`, silent), then keep typing until the answer. Endpoints the worker serves:

長時間工作可以先發一句進度（`final: false`，靜音），之後保持輸入狀態直到有答案。Worker 提供嘅路徑：

| Method | Path | Role |
| --- | --- | --- |
| GET, HEAD | `/healthz` | Readiness; reports which settings are present, never their values |
| POST | `/webhook` | Telegram updates |
| POST | `/send` | Outbound replies from Grok, authorised by the reply token |
| POST | `/typing/stop` | Stop the typing pulse for a wake |
| POST | `/typing/heartbeat` | Keep typing alive |
| POST | `/grab/digest` | Grab digest job |
| POST | `/announce` | Announce-role twin only |

A Durable Object (`CHAT_SESSION`) holds per-chat storage, typing state, and the delayed-delete alarm queue. Hourly cron runs only on the `main` role: Grab digest, hype, hongbao, shop, and stats. Twin roles exist so two deployments do not double-post:

Durable Object（`CHAT_SESSION`）負責每個對話嘅儲存、輸入狀態，同延遲刪除鬧鐘隊列。每小時排程只喺 `main` 角色跑：Grab 摘要、炒群、紅包、商城同統計。另外有分身角色，避免兩套部署重複發文：

- `main` — full behaviour, including cron and group replies
- `announce` — accepts only authenticated `POST /announce`
- `welcome` — keeps the webhook but stays silent (main owns welcome and verify state)
- `backup` — silent standby until it is explicitly marked active

The same source tree also has Vercel and Node adapters. The live Deal Check host is Cloudflare Workers.

同一份源碼亦有 Vercel 同 Node 介面。而家 Deal Check 正式環境用 Cloudflare Workers。

## Commands / 指令

Commands registered with BotFather (Chinese descriptions in the bot menu):

向 BotFather 登記嘅指令（選單說明係中文）：

| Command | Menu description |
| --- | --- |
| `/start` | 積分目錄／啟動面板 |
| `/ask` | 問助手 |
| `/help` | 簡短說明 |
| `/checkin` | 每日簽到 |
| `/luck` | 今日手氣 |
| `/rank` | 積分排行榜 |
| `/draw` | 積分抽獎 |
| `/task` | 每日任務 |
| `/redeem` | 兌換優惠體驗券 |
| `/invite` | 邀請連結（+2） |
| `/hongbao` | 搶紅包狀態 |
| `/shop` | 積分商城 |
| `/deal` | 分享優惠模板 |
| `/check` | 回覆優惠請人核實 |
| `/grab` | 搶紅包 |
| `/codes` | 信用卡／新客等有條件 Grab 碼 |
| `/topic` | 隨機話題 |
| `/promo` | 定時優惠佇列（管理員） |
| `/stats` | 今日活躍統計（管理員） |
| `/ad` | 廣告位申請／管理 |
| `/adgrid` | 格仔超連結鍵盤 |
| `/hype` | 優惠推／炒群狀態 |
| `/verify` | 新人驗證答題 |
| `/spam` | 舉報垃圾（回覆訊息） |

`/ask` and other mentions can wake Grok. Many of the other commands are handled on the worker so the group gets a quick reply without a full assistant wake.

`/ask` 同提及可以叫醒 Grok。其他好多指令由 Worker 即時處理，唔使每次都喚醒助手。

## Auto-delete / 自動刪訊息

In group chats, command cleanup is queued on the Durable Object:

喺群組，指令清理會排入 Durable Object 隊列：

- the user’s command message is deleted after 30 seconds
- each bot reply to that command is deleted after 60 seconds
- private chats are not auto-deleted

Join-welcome and verify prompts use a separate 10-second window (`WELCOME_DELETE_MS = 10_000`). Re-joins by the same user in the same chat within 10 minutes do not get a second welcome (`WELCOME_DEDUPE_MS`).

入群歡迎同驗證提示用另外一個 10 秒窗口（`WELCOME_DELETE_MS = 10_000`）。同一個人喺同一群 10 分鐘內再入，唔會再歡迎一次（`WELCOME_DEDUPE_MS`）。

Not everything is deleted on the command timer. The worker keeps, among other things: a live hongbao board until the round ends (then deletes it about 45 seconds later), a published ad card, a filled `/deal` card, an `/adgrid` grid, Grab digest posts, promo posts, nightly call-to-action posts, and cron hongbao boards.

唔係所有訊息都跟指令計時刪。Worker 會保留例如：進行中嘅紅包板（回合結束後約 45 秒先刪）、已發布廣告卡、填好嘅 `/deal` 卡、`/adgrid` 格、Grab 摘要、宣傳帖、每晚行動呼籲，同排程紅包板。

## Welcome flow / 歡迎流程

In a chat that Deal Check manages itself, a new member can get a welcome plus a maths verify challenge. A correct answer counts as a formal member; three wrong answers ask the person to rejoin. Administrators can toggle this with `/welcome on` or `/welcome off`. A short custom sentence can be added through the points shop (`/shop welcome`), without links, for a limited period.

喺由 Deal Check 自己管理嘅群，新成員可以收到歡迎加數學驗證。答對先算正式成員；答錯 3 次會請對方重入。管理員可用 `/welcome on` 或 `/welcome off` 開關。積分商城（`/shop welcome`）可以加一句無連結、有限期嘅自訂歡迎。

In chats listed as Feiyang-managed, Deal Check does not send that welcome, does not restrict new members for verify, and does not run its own spam ladder or ban/mute commands. Feiyang owns that join flow. Deal Check still serves points, hongbao, Grab digest, deal checks, ad applications, command auto-delete, and a child-safety gate, so the two bots do not double-reply.

喺標成由 Feiyang 管理嘅群，Deal Check 唔會發呢個歡迎、唔會為驗證限制新成員，亦唔會自己再做垃圾訊息階梯或封鎖／禁言。入群流程由 Feiyang 負責。Deal Check 仍然處理積分、紅包、Grab 摘要、優惠核實、廣告申請、指令自動刪，同埋兒童安全閘，避免兩個機械人重複回覆。

## What is not in this write-up / 呢份說明冇寫嘅嘢

Environment value names exist for bot credentials, webhook credentials, reply tokens, allowlists, and the Grok routine URL. Their values, chat identifiers, and cloud account identifiers are not published.

環境變數名包括機械人憑證、webhook 憑證、回覆令牌、允許名單，同 Grok 例行程序網址。佢哋嘅值、群組識別碼同雲端帳戶識別碼都唔公開。

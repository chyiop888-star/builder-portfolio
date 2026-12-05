# Feiyang keyword and welcome rules

# Feiyang 關鍵詞同歡迎規則

A self-hosted Feiyang Digital group-manager bot stores keyword rules per group. Deal Check groups use a short, validated rule set: one spam/ad rule, one invite-link rule, and one welcome rule. The welcome was shortened so the greeting stays brief and auto-removes after 10 seconds.

自建嘅 Feiyang Digital 群管機械人按群組儲存關鍵詞規則。Deal Check 群用一套短而核對過嘅規則：一條廣告／垃圾訊息、一條邀請連結、一條歡迎。歡迎詞已縮短，而且 10 秒後自動刪。

## Rule format / 規則格式

Rules are stored as one record. Each rule is a single block; a blank line separates one rule from the next. The body looks like this:

規則存在同一筆記錄。每條規則一個區塊，之間空一行。正文格式如下：

```
<rule-id> | <pattern>===<reply>&&<option>&&<option>
```

- `<rule-id>` is a UUID generated when the rule is built.
- `<pattern>` is a regular expression, or the literal trigger `welcome`.
- `===` separates the pattern from the reply. A rule must contain exactly one `===`.
- After the reply, zero or more options are joined with `&&`. The generator used here allows one to four segments on the right-hand side (the reply plus up to three options).
- The body must not contain the separator ` | ` and must not contain a blank line inside a single rule.

A small generator script writes the file and checks those constraints before the rules are applied. A malformed rule can break Feiyang’s keyword parser, so the checks exist to stop that.

用一個小生成腳本寫檔並在套用前檢查以上約束。格式錯誤可以令 Feiyang 嘅關鍵詞解析器故障，所以先做檢查。

## Options used in production / 正式環境用過嘅選項

`del=x=0、y=20` — delete the message that triggered the rule.

刪除觸發呢條規則嘅訊息。

`btns=label$$url` — attach an inline button. The label and the URL are separated by `$$`. In this project the welcome button points at the public Deal Check assistant, `@deal_check_helper_bot`.

加一個內嵌按鈕。標籤同網址用 `$$` 分開。呢個項目嘅歡迎按鈕指向公開嘅 Deal Check 助手 `@deal_check_helper_bot`。

`welcome=10` — treat the rule as a join greeting and remove that greeting after 10 seconds. An earlier draft used a 60-second window and a longer message; the live rule was shortened and set to 10 seconds.

把呢條規則當入群歡迎，並喺 10 秒後刪除歡迎訊息。較早草稿用 60 秒同較長文案；正式規則已縮短，並改為 10 秒。

Feiyang fills `@userId` and `@groupName` in the welcome text.

歡迎文案入面嘅 `@userId` 同 `@groupName` 由 Feiyang 代入。

## Sanitized examples / 已清理例子

Identifiers and concrete host names are placeholders. The patterns and option names match the live design.

識別碼同具體主機名用佔位符。配對方式同選項名同正式設計一致。

Spam and ads (pattern abbreviated):

廣告／垃圾訊息（配對式已縮寫）：

```
<rule-id> | <spam-or-ad-pattern>===⚠️ 偵測到廣告／垃圾訊息，已自動刪除。&&del=x=0、y=20
```

The live pattern covers common “add me / private message / free gift / part-time / guaranteed profit / casino” bait in Chinese and English, and is applied as a single regular expression.

正式配對式覆蓋常見「加我／私訊／免費領取／兼職／穩賺／博彩」類中英文誘餌，並寫成一條正則。

Invite links:

邀請連結：

```
<rule-id> | (?i:t\.me/(\+|joinchat/)|telegram\.me/(\+|joinchat/)|chat\.whatsapp\.com/|discord\.gg/|wa\.me/|line\.me/ti/)===⚠️ 本群唔准貼其他群組／頻道邀請連結，訊息已刪除。&&del=x=0、y=20
```

Welcome (short form now in use):

歡迎（而家用嘅短版）：

```
<rule-id> | welcome===👋 歡迎 @userId 加入 @groupName！查優惠直接問 Deal Check 助手。&&btns=🤖 Deal Check 助手$$https://t.me/deal_check_helper_bot&&welcome=10
```

## Split with Deal Check / 同 Deal Check 嘅分工

Feiyang owns anti-spam, invite-link filtering, the join welcome, new-member verification, and ban/mute-style commands in the chats where this split is on. Deal Check keeps hongbao, points, Grab digest, deal checks, ad applications, command auto-delete, and a child-safety gate, and does not repeat Feiyang’s welcome or moderation replies.

喺開咗呢個分工嘅群，Feiyang 負責反垃圾、邀請連結過濾、入群歡迎、新人驗證，同封鎖／禁言類指令。Deal Check 負責紅包、積分、Grab 摘要、優惠核實、廣告申請、指令自動刪，同埋兒童安全閘，唔會重複 Feiyang 嘅歡迎或管理回覆。

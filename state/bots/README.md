# state/bots：全體助理狀態與排程（v0.8）

一人一檔 `state/bots/<bot-slug>.json`。各助理只維護自己的檔案；規則見 `protocols/communication.md` v0.8。

## Slug 對照表（17 位）

| slug | 助理 | 分區 |
| ---- | ---- | ---- |
| `chief-of-staff` | 首席私人管家 | 指揮中樞 |
| `internal-angel` | 白天使 | 白天使・對內守護區 |
| `life-steward` | 家庭生活總管 | 白天使・對內守護區 |
| `health-coach` | 健康教練 | 白天使・對內守護區 |
| `external-angel` | 黑天使 | 黑天使・對外創造區 |
| `rotaract-secretary` | 扶青秘書 | 黑天使・對外創造區 |
| `publishing-producer` | 出版製作人 | 黑天使・對外創造區 |
| `xk-gm` | XK SYSTEM 總經理 | XK SYSTEM 研發與商務區 |
| `xk-architect` | XK 系統架構部 | XK SYSTEM 研發與商務區 |
| `xk-design` | XK 設計部 | XK SYSTEM 研發與商務區 |
| `xk-dev` | XK 工程開發部 | XK SYSTEM 研發與商務區 |
| `xk-qa-security` | XK 品保與資安部 | XK SYSTEM 研發與商務區 |
| `xk-sales` | XK 業務與需求部 | XK SYSTEM 研發與商務區 |
| `xk-ops` | XK 維運商務部 | XK SYSTEM 研發與商務區 |
| `headhunter` | 傳產客戶獵頭專員 | XK SYSTEM 研發與商務區 |
| `grok-bot` | Grok Bot | 獨立工具與顧問區 |
| `dr-eggbot-v2` | dr eggbot v2 | 獨立工具與顧問區 |

## JSON schema 範例

```json
{
  "slug": "xk-gm",
  "name": "XK SYSTEM 總經理",
  "zone": "XK SYSTEM 研發與商務區",
  "status": "pending_approval",
  "status_note": "一句摘要",
  "tasks": [{ "title": "", "status": "進行中|待核准|待董事長裁示|已完成", "ref": "PR 或路徑", "updated_at": "YYYY-MM-DD HH:MM UTC+8" }],
  "routines": [{ "id": "", "name": "", "state": "enabled|paused", "trigger_type": "recurring_cron|one_off_cron|webhook", "schedule_label": "", "token_risk": "active_recurring|one_off|idle_zero|paused_zero", "last_run": null }],
  "updated_at": "YYYY-MM-DD HH:MM UTC+8"
}
```

- "status"：只能是 "working"（進行任務中）、"pending_approval"（待董事長審核）或 "idle"（休眠待機），依真實紀錄判定，不捏造。
- 不寫住址、電話、郵件、健康數值、孕程細節、預算或財務數字，不寫任何憑證。

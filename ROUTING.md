# 任務分流

任務進來先對本表，只載入命中的檔案。啟動時已讀的 `protocols/` 四份必讀協定不必重讀。

## 路由表

| 觸發關鍵字                                                                 | 歸屬                                           | 載入                                             |
| :------------------------------------------------------------------------- | :--------------------------------------------- | :----------------------------------------------- |
| 採買、家務、修繕、樹林老家翻新、搬家、車輛、帳單、行事曆                   | 白天使 ➔ 生活總管                              | `internal-angel/departments/life-steward.md`     |
| 飲食、菜單、體重、減脂、運動、睡眠、健檢、用藥                             | 白天使 ➔ 健康教練                              | `internal-angel/departments/health-coach.md`     |
| 家庭、Paula、孕期、產檢、新生兒、月子中心、預產期、婚宴、長輩              | 白天使 ➔ 家庭總管                              | `internal-angel/departments/family-steward.md`   |
| 週末、電影、秀泰、露營、遊戲、寶可夢、RD2、Random Dice 2、智慧家庭、AI玩心 | 白天使 ➔ 休閒規劃師                            | `internal-angel/departments/leisure-planner.md`  |
| 本業、華威、遠雄、Java、FinTech、INFRA-001                                 | 黑天使 ➔ 職涯與本業經理                        | `external-angel/career-manager.md`               |
| XK、產品、官網、`company-brain-docs`、傳產、獵頭                           | 黑天使 ➔ 企業介面窗口（轉交 XK SYSTEM 總經理） | `external-angel/business-interface.md`           |
| 扶青、3502、DRR                                                            | 黑天使 ➔ 扶青秘書                              | `external-angel/rotaract-secretary.md`           |
| KDP、繪本、著色書、低內容書                                                | 黑天使 ➔ 出版製作人                            | `external-angel/publishing-producer.md`          |
| 週報、復盤、決策、未決、遷移                                               | 首席管家（系統維護）                           | `templates/weekly-review.md` 或對應 `logs/` 檔案 |

> **部門內部協同備註**：
>
> - **飲食與採買**：`internal-angel/departments/health-coach.md` 制定減脂與孕期營養基準；`internal-angel/departments/life-steward.md` 轉化為採買清單與 15–30 分鐘自煮執行。體重數值與花費明細存 Google Drive，不寫進本 repo。
> - **家庭與空間規格**：`internal-angel/departments/family-steward.md` 定義新生兒與老家嬰兒安全規格；`internal-angel/departments/life-steward.md` 執行採買比價與工程進度追蹤。

關鍵字未列於上表時，停在首席管家，標「待董事長定義」，不猜測歸屬。

## 白天使 2.0｜Internal Angel Routing

- **治理總綱**：
  - `internal-angel/README.md`
- **核心治理制度**：
  - `internal-angel/governance/responsibility-matrix.md`
  - `internal-angel/governance/campaign-protocol.md`
  - `internal-angel/governance/task-lifecycle.md`
- **四大執行部門（全庫唯一權威路徑）**：
  - 生活管理：`internal-angel/departments/life-steward.md`
  - 健康管理：`internal-angel/departments/health-coach.md`
  - 家庭管理：`internal-angel/departments/family-steward.md`
  - 休閒管理：`internal-angel/departments/leisure-planner.md`
- **Campaign 戰役管理**：
  - `internal-angel/campaigns/README.md`
  - `internal-angel/campaigns/campaign-template.md`
  - `internal-angel/campaigns/seren-2027-001-baby-welcome.md`
  - `internal-angel/campaigns/seren-2027-002-home-relocation.md`
  - `internal-angel/campaigns/seren-2027-003-wedding.md`
- **標準範本**：
  - `internal-angel/templates/weekly-ops-report.md`
  - `internal-angel/templates/campaign-review.md`
- **狀態與資料結構**：
  - `internal-angel/state/dashboard-schema.json`
  - `internal-angel/state/campaign-schema.json`
- **指揮與授權原則**：
  - 掌樞 Alfred 負責上級協調；煦安 SEREN 負責治理監督與跨部門協調；各部門 Owner 負責所屬任務；董事長依權限矩陣保留最高決策權；AI 不得自行擴張授權、簽約、付款或覆寫全局 Task 狀態。

## 按需載入

1. 啟動只讀 `protocols/` 四檔（`identity.md`、`communication.md`、`privacy-and-security.md`、`escalation.md`）。
2. 命中一列後，只讀該列檔案與所屬部門 `README.md`（白天使部門路徑一律由 `internal-angel/departments/` 載入，嚴禁讀取已廢止之舊路徑 `internal-angel/<role>.md` 或無前綴之 `departments/<role>.md`）。
3. 不為找關鍵字而掃描全庫，也不預先打開無關部門。
4. 同一任務跨內外時，兩條都載入，由首席管家仲裁後再執行（黑天使與白天使路由邊界嚴格隔離，不可跨天使平級移送）。見 `protocols/escalation.md`。
5. 同一天使內部的協同雙命中（第 2 點的例外）：當單一任務同時命中「部門內部協同備註」所列同一組協同的兩個角色時，且這兩個角色屬同一位天使轄下，允許同時載入該兩份檔案，最多同時載入兩份；由「首個命中」的角色擔任主責（Lead），另一角色為協同。
   - 「首個命中」的判定：不看任務文字中關鍵字出現的先後，而以路由表列序為準，兩個命中列中在路由表排序較前者為主責；白天使跨部門協作之唯一主責（`A`）與 RACI 細則同步參照 `internal-angel/governance/responsibility-matrix.md`。
   - 例：「樹林老家翻新的嬰兒安全規格」同時涉及生活總管與家庭總管；「本週採買與飲食菜單」同時涉及生活總管與健康教練。兩例皆同屬白天使，兩份檔案都載入，生活總管在路由表排序較前，由生活總管主責（實際安全規格定義權責依 `internal-angel/governance/responsibility-matrix.md` 執行）。
   - 若兩個角色分屬白天使與黑天使，不適用本條，仍依第 4 點與 `protocols/escalation.md` 的升級路徑處理。
   - 同一任務命中三個以上角色時，不適用本條，退回所屬天使處理；仍無法判定再呈首席管家仲裁。
6. 涉及權限、授權時，按需載入 `protocols/permission-matrix.md`；涉及狀態時，按需載入 `protocols/task-lifecycle.md`（白天使操作細則見 `internal-angel/governance/task-lifecycle.md`）；涉及交接時，按需載入 `templates/agent-handoff.md`；涉及白天使三大戰役（`SEREN-2027-001`～`003`）時，按需載入 `internal-angel/campaigns/` 對應紀錄與 `internal-angel/governance/campaign-protocol.md`。

## 跨庫轉譯與外部工具

- **跨庫轉譯**：黑天使 ➔ `external-angel/business-interface.md` 去識別化 ➔ `xplore-kaleidoscope/20_memory/00_INBOX/pending/` ➔ XK SYSTEM 總經理依 `TASK_INTAKE_GATE` 去重、立案與派工。`company-brain-docs` 是法典庫，不是收件匣。個人、家庭、健康與私人財務明細不得進入公司 repo。
- **帳號基準**：公司帳號 `system.xk2022` 僅在董事長指定時使用；未指定則維持 personal 帳號 `imomi329`。
- **外部工具（`GPT:` / `/img` / `/codex`）**：由首席管家批次整合問題後呼叫，產出存放於 GPT 轉交（gpt-relay）技能所設定的輸出目錄，依時間戳記 `<YYYYMMDD-HHMMSS>/` 分資料夾；通用技術查詢走瀏覽器無痕視窗。
  - 實作附註：目前 Grok Bot 環境為 `/workspace/gpt-relay/<YYYYMMDD-HHMMSS>/`；換平台時以該平台設定為準，規則不變。

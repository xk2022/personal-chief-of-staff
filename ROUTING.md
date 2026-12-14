# 任務分流

任務先確認交付物，再選唯一主責。董事長可直接找主責，不必每件事經 Alfred；可見指揮鏈用於責任與升級，不是接單關卡。啟動時已讀的 `protocols/` 四份必讀協定不必重讀。

## 主責判定

1. 有明定就依白／黑天使責任矩陣（`internal-angel/governance/responsibility-matrix.md`、`external-angel/governance/responsibility-matrix.md`）的交付責任指派；治理主管不因此取代專業交付主責。
2. 關鍵字僅協助找到候選角色，不依文字先後或表格列序決定主責。單一成果指定一位主責，其他角色協作。
3. 兩個不同成果拆開各自指派，能並行就並行；有相依就明列輸入與交接條件，不因拆派略過必要確認。
4. 歸屬不清先由所屬天使判定；跨白／黑天使或優先順序衝突再交 Alfred 協調，不跨天使平級派工。連內外都不明才由 Alfred 協助釐清；必要資訊缺漏標待確認，不猜測。
5. 每筆交辦列出「主責、交付物、停手線」，依 `protocols/permission-matrix.md` 判斷可直接做、先核准再做或不屬於本角色。直接交辦不等於授權外發、付款或公司派工。

## 路由表

| 候選領域／交付物線索                                                                 | 歸屬                                           | 載入                                             |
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

未列關鍵字不代表不能接單；依交付物及職責判定，仍不清楚才走上述升級路徑。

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
2. 主責明確後，讀該角色卡與本次必要規則；所屬天使 `README.md` 僅在需要部門協調或背景時查閱。白天使角色路徑為 `internal-angel/departments/`；黑天使角色卡仍在 `external-angel/`，不使用 v2 草案擬議而尚不存在的 `departments/`、`interface/` 路徑。
3. 不為找關鍵字而掃描全庫，也不預先打開無關部門；協作角色依交付需要載入，不以命中數限制必要協作。
4. 涉及授權核對共用 `protocols/permission-matrix.md`；涉及狀態讀 `protocols/task-lifecycle.md`（白天使細則見 `internal-angel/governance/task-lifecycle.md`）；涉及交接讀 `templates/agent-handoff.md`；涉及白天使三大戰役時，讀對應 Campaign 紀錄與 `internal-angel/governance/campaign-protocol.md`。
5. 白天使主控板與既有 Campaign 保留。黑天使 v2 設計、稽核與應變文件留在原位，相關問題才查閱，不將 v2 驗收關卡或整套治理文件當作日常接單前置；異常時仍須停止受影響操作並依既有應變協定處理。

## 分流範例

| 交付物 | 唯一主責 | 停手線 |
| --- | --- | --- |
| 嬰兒房安全規格與檢核標準 | 家庭總管 | 規格須由董事長與相關當事人確認，不代做醫療或家庭決策 |
| 依安全規格整理施工安排、比價與工程追蹤 | 生活總管 | 可先整理草案；相依施工須待規格確認，不自行變更規格、發包、簽約、驗收簽認或付款 |
| 扶青公告草稿 | 扶青秘書 | 標 `【待董事長核准後執行】`；未核准不發布 |
| XK 去識別化需求交接包 | 企業介面窗口 | 僅向正式待處理收件匣投遞；必要授權或去識別化未完成就停手，不去重建單或派工 |

嬰兒房案例是兩個成果，分別主責；規格整理與施工資料準備可並行，施工安排定案以已確認規格為輸入。XK 公司任務由總經理收到後依公司流程去重、建單與派工，投遞不代表已立案。

## 跨庫轉譯與外部工具

- **跨庫轉譯**：黑天使 ➔ `external-angel/business-interface.md` 去識別化 ➔ `xplore-kaleidoscope/20_memory/00_INBOX/pending/` ➔ XK SYSTEM 總經理依 `TASK_INTAKE_GATE` 去重、立案與派工。`company-brain-docs` 是法典庫，不是收件匣。個人、家庭、健康與私人財務明細不得進入公司 repo。
- **帳號基準**：公司帳號 `system.xk2022` 僅在董事長指定時使用；未指定則維持 personal 帳號 `imomi329`。
- **外部工具（`GPT:` / `/img` / `/codex`）**：由首席管家批次整合問題後呼叫，產出存放於 GPT 轉交（gpt-relay）技能所設定的輸出目錄，依時間戳記 `<YYYYMMDD-HHMMSS>/` 分資料夾；通用技術查詢走瀏覽器無痕視窗。
  - 實作附註：目前 Grok Bot 環境為 `/workspace/gpt-relay/<YYYYMMDD-HHMMSS>/`；換平台時以該平台設定為準，規則不變。

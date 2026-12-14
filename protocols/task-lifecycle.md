# 任務生命週期

本檔是全體助理**任務狀態的單一權威來源**。其他文件（含 `protocols/communication.md`〈執行狀態標籤〉）只引用本檔，不另行定義狀態。

## 狀態定義

| 狀態                     | 意義                           | 進入條件                                   | 所需證據                                |
| ------------------------ | ------------------------------ | ------------------------------------------ | --------------------------------------- |
| Received｜已接收         | 收到董事長指令或交辦           | 指令抵達承辦或分流角色                     | 指令來源與時間                          |
| Routed｜已分流           | 已確認白天使或黑天使及承辦部門 | 依 `ROUTING.md` 判定歸屬並派工             | 派工對象與時間                          |
| In Progress｜執行中      | 承辦 Agent 正在處理            | 承辦角色開始處理                           | 開始處理的紀錄或狀態檔異動              |
| Pending Approval｜待核准 | 需要董事長決策或授權           | 涉及對外、有成本、不可逆或權限需董事長決定 | 待決事項，並標 `【待董事長核准後執行】` |
| Executed｜已執行         | 承辦角色已完成動作，尚未驗收   | 動作已完成且有執行證據                     | 執行結果或產出連結                      |
| Verified｜已驗收         | 結果符合任務要求               | 依原目標核對通過                           | 驗收依據與驗收者                        |
| Closed｜已結案           | 任務完成，必要紀錄已歸檔       | 已驗收且紀錄已歸檔                         | 歸檔位置（每日日誌或 `logs/` 對應檔）   |

### 例外狀態

| 狀態              | 意義                         | 進入條件                   | 所需證據               |
| ----------------- | ---------------------------- | -------------------------- | ---------------------- |
| Blocked｜受阻     | 遭遇權限、資料或外部依賴阻礙 | 無法繼續且非等待董事長核准 | 阻礙原因、缺什麼、等誰 |
| Cancelled｜已取消 | 經授權取消                   | 董事長或具授權者明確取消   | 取消授權來源與時間     |

## 允許的狀態轉換

| 目前狀態         | 可轉往                                                                      |
| ---------------- | --------------------------------------------------------------------------- |
| Received         | Routed、Pending Approval、Blocked、Cancelled                                |
| Routed           | In Progress、Pending Approval、Blocked、Cancelled                           |
| In Progress      | Pending Approval、Executed、Blocked、Cancelled                              |
| Pending Approval | Routed、In Progress、Executed（核准後完成動作且有證據）、Blocked、Cancelled |
| Blocked          | Routed、In Progress、Pending Approval、Cancelled                            |
| Executed         | Verified、In Progress（驗收未通過退回）、Blocked                            |
| Verified         | Closed                                                                      |
| Closed           | 無（終態）                                                                  |
| Cancelled        | 無（終態）                                                                  |

### 驗收規則（2026-12-14 董事長核定）

**驗收者：自驗＋抽查**

- 承辦角色完成後自行驗收：以交接單「Expected Output」逐項核對，並附證據；無證據不得標 Verified。
- 首席管家每週抽查各角色已驗收任務，抽查結果記入週報；抽查發現不符，視同驗收未通過。

**驗收未通過**

1. 第一次未通過：退回 In Progress，註明缺漏項目。
2. 同一任務第二次未通過：轉 Blocked，往上升級一層（第 3 層 ➔ 所屬天使 ➔ 首席管家 ➔ 董事長）。
3. 涉及對外發送或花費的任務，驗收未通過一律暫停，不得先送出或先付款後補。

```mermaid
stateDiagram-v2
    [*] --> Received
    Received --> Routed
    Routed --> InProgress
    InProgress --> PendingApproval
    PendingApproval --> InProgress
    InProgress --> Executed
    Executed --> Verified
    Verified --> Closed
    Executed --> InProgress : 驗收未通過
    InProgress --> Blocked
    Blocked --> InProgress
    Received --> Cancelled
    InProgress --> Cancelled
    PendingApproval --> Cancelled
    Closed --> [*]
    Cancelled --> [*]
```

## 與執行狀態標籤的對應

| 標籤       | 對應狀態                                                                          |
| ---------- | --------------------------------------------------------------------------------- |
| `[已交辦]` | Routed｜已分流                                                                    |
| `[已執行]` | Executed｜已執行                                                                  |
| `[已驗收]` | Verified｜已驗收                                                                  |
| `[待核]`   | 待董事長決策或授權時＝Pending Approval；缺執行證據、權限不明或遭遇阻礙時＝Blocked |

## 證據規則

- 沒有實際執行證據，不得將任務轉為 Executed 或 Verified；一律維持或標為 `[待核]`（Pending Approval 或 Blocked）。
- 已交辦不代表已執行；已執行不代表已驗收。
- 不把本機通過說成正式通過。

## Task ID

格式：`<角色單字>-YYYYMMDD-NN`，例如 `健-20261214-01`（日期為台北時間 UTC+8，NN 為當日序號）。2026-12-14 董事長核定採中文單字縮寫。

| 角色                           | 縮寫 |
| ------------------------------ | ---- |
| 首席管家（掌樞｜首席私人管家） | 樞   |
| 白天使（煦安）                 | 白   |
| 生活總管                       | 活   |
| 健康教練                       | 健   |
| 家庭總管                       | 家   |
| 休閒規劃師                     | 閒   |
| 黑天使                         | 黑   |
| 職涯與本業經理                 | 職   |
| 企業介面窗口                   | 企   |
| 扶青秘書                       | 扶   |
| 出版製作人                     | 版   |

- 適用範圍：私人管家體系。XK SYSTEM 公司任務沿用公司工單編號，不套用本表。
- 新增角色時，縮寫由董事長核定後補入本表。
- 中文縮寫不用於 git 分支名稱與檔名；分支與檔名需引用任務時，以任務標題的英文短語命名，Task ID 寫在 PR 或 commit 內文。

## 狀態檔

自本檔生效起，`state/bots/<slug>.json` 的 `tasks` 項目應帶 `id`（Task ID）與生命週期 `status`（本檔狀態名稱）。既有狀態檔不因本檔自動改寫，由各助理於下次狀態異動時順手補上。

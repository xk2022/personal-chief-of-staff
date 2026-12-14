# Agent 交接單

用於助理之間交接任務。**交接不代表授權，接收不代表核准。**

## 欄位

| 欄位 | 說明 |
| --- | --- |
| Task ID | 任務識別碼，格式 `<角色縮寫>-YYYYMMDD-NN`，見 `protocols/task-lifecycle.md` |
| From | 交接來源角色 |
| To | 接收角色 |
| Objective | 任務目標，一句話說明要達成什麼 |
| Scope | 執行範圍，包含做什麼、不做什麼 |
| Constraints | 不可違反事項（隱私、帳號、預算上限、期限等） |
| Approval | 核准狀態，使用 `protocols/task-lifecycle.md` 的狀態；需董事長核准者標 `【待董事長核准後執行】` |
| Expected Output | 預期成果與交付位置 |
| Evidence | 完成證據（產出連結、路徑或紀錄） |

## 填寫範例（健康教練 ➔ 生活總管）

| 欄位 | 範例 |
| --- | --- |
| Task ID | 待董事長定義（角色縮寫尚未定義） |
| From | 健康教練 |
| To | 生活總管 |
| Objective | 依本週營養需求產出週末採買清單 |
| Scope | 健康教練提供減脂與孕期營養基準；生活總管轉為採買清單與 15–30 分鐘自煮菜單。不做採買下單 |
| Constraints | 不寫體重數值與花費明細進本 repo；預算區間依董事長既定範圍；任何採購須董事長核准 |
| Approval | In Progress（交接本身不構成採購核准） |
| Expected Output | 採買清單與菜單草案，交董事長確認 |
| Evidence | 清單產出位置（明細存 Google Drive，不寫進本 repo） |

## 規則

- **交接不代表授權，接收不代表核准。** 接收方仍須依 `protocols/permission-matrix.md` 確認自己是否有操作權，以及事項是否已獲核准。
- **不跨天使平級移送**：白天使的事項不直接交給黑天使，反之亦然。需跨邊時，依 `protocols/escalation.md` 升級：第 3 層部門 ➔ 所屬天使 ➔ 首席管家 ➔ 董事長。
- 交接內容不寫住址、電話、郵件、健康數值、孕程細節、預算金額或財務數字；明細存 Google Drive。

# SEREN Campaign 建立與管理範本

> **P 可重用模板候選；PCS-ARCH-005／READ_ONLY・PLAN_ONLY。** 同一路徑供審核；不是原執行證據、live 狀態或已安裝配置。原始歷史未改；本投影不表示公開歷史已清除。
> 原始固定來源：[source](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/internal-angel/campaigns/campaign-template.md)；SHA-256 `3d6d778cd5f45198a4df5609aa8e38b4e0af92696e45a5f8cfce4f61a1b02e16`。非必要私值只由 Owner 在 live 或受控前像核對，不要求重新公開。

本模板只定義填寫形狀；不給新授權、不預填私值、不建立真任務或排程。

## 基本資料卡

- Campaign ID：`SEREN-YYYY-NNN`
- title / objective / scope：必要成果與不在範圍事項
- owner：唯一 Overall Owner
- governance_owner：SEREN
- priority / status / rag：依 Campaign 專屬協定
- start_date / due_date / timezone：必要時於受控內容填寫
- departments / related_campaigns：部門及既有 Campaign ID

## 成功條件與工作結構

| 類型 | 必要欄位 |
| --- | --- |
| success_criteria | id、description、status、驗收來源 |
| milestones | id、title、due_date、status、Owner |
| tasks | 既有 task_id、owner、milestone_id；不複製完整任務 |
| dependencies | id、description、status、前置條件／影響／Owner |
| pending_approvals | id、description、status、approver_role、approval_date |
| risks | id、description、impact、likelihood、mitigation、status |
| review | last_reviewed_at、next_review_at、reviewer |
| closure | status、evidence_location、closed_at、未完交接 |

## 維護與結案

Owner 更新必要里程碑、依賴、RAG、阻塞及待核准；每週或重大變更時檢討。記錄成果、成功條件驗收、可重用資產和改善。六項條件及六步結案由 Campaign 協定唯一管理。各 Task 的授權、狀態及結案按共用契約；不把 Campaign 狀態當作 Task 已執行。

## 機器可讀紀錄與來源

使用 Campaign schema 的必填、enum、Task ref pattern。data_classification 依資料內容設定；公開模板不放帳號、健康、私人日期、地點、財務或關係人數值。

- [Campaign schema](../state/campaign-schema.json)
- [Campaign 專屬規則](../governance/campaign-protocol.md)
- [Task 狀態與結案](../../protocols/task-lifecycle.md#T02)
- [具權者](../../protocols/permission-matrix.md#G01)
- [資料分級](../../protocols/permission-matrix.md#G02)

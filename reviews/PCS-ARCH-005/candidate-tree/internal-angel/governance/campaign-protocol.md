# 白天使 SEREN｜Campaign 戰役管理協定

> **P Campaign 專屬規格候選；PCS-ARCH-005／READ_ONLY・PLAN_ONLY。** 同一路徑供審核；不是原執行證據、live 狀態或已安裝配置。原始歷史未改；本投影不表示公開歷史已清除。
> 原始固定來源：[source](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/internal-angel/governance/campaign-protocol.md)；SHA-256 `2cf724c24052b3207f1eba1e81d0851d05b11191e6bda9708ea44debb7122546`。非必要私值只由 Owner 在 live 或受控前像核對，不要求重新公開。

Campaign 是跨部門、多里程碑的成果容器，保留家庭主控板、HomeAssistant 顯示、真任務與例行服務。它不另建一套 Task 狀態、授權或資料規則，也不取代日常直接專業承接。

## Campaign 建立與責任

需要跨部門協作、前置依賴、連續里程碑或重要風險追蹤時建立 Campaign。先確認目的、範圍與可驗收成果，選定一位 Overall Owner；SEREN 是 Governance Owner，協作部門交付自己負責的結果。具體核准事項由相應具權者決定，不因 Campaign 分類而新增授權。

1. 建立資料卡與草案，指定唯一 Owner、協作部門和成功條件。
2. 建立里程碑與依賴，辨識關鍵路徑、資源衝突和待核准事項。
3. 需要追蹤的子任務保留既有 Task ID 與 Owner 參照；未有真任務不捏造任務或執行。
4. 定期檢視成果、RAG、阻塞與核准，對變更留下必要紀錄。

## 識別與必要欄位

Campaign ID 格式 `SEREN-YYYY-NNN`；既有 ID 不重編。資料保留 campaign_id、title、objective、owner、governance_owner、priority、status、rag、start_date、due_date、timezone、departments、success_criteria、milestones、tasks、dependencies、pending_approvals、risks、review、closure 與 data_classification。格式由 Campaign schema 定義。私人內容放受控來源，公開候選用明示投影。

## Campaign 狀態與 RAG

Campaign 狀態保留 `Draft / Ready / Active / On Hold / At Risk / Completed / Closed / Cancelled`，這些是 Campaign 容器狀態，不能映射成 Task 已執行或已送達。RAG 保留 `Green / Amber / Red / Pending`；以成功條件、期限、關鍵依賴、風險與資源狀況說明判斷，未知填 Pending，不臆測已安全。Completed 表示成果提交，Closed 需要驗收與歸檔。

## 里程碑、依賴與例行檢討

里程碑保留 ID、負責角色、必要期限、狀態及驗收來源；依賴記錄前置條件、影響範圍、Owner 與阻塞。跨 Campaign 衝突由相關 Owner 提案，SEREN 協調；涉及具權者的預算、外部承諾、重要風險與個人意願維持必要核准。每週及重大變更時檢視 RAG、下一里程碑、阻塞、待核准與成果。此文件不建立或啟用任何排程。

## 既有 Campaign 保留

| Campaign ID | Overall Owner | 原路徑候選 |
| --- | --- | --- |
| SEREN-2027-001 | family-steward | [投影](../campaigns/seren-2027-001-baby-welcome.md) |
| SEREN-2027-002 | life-steward | [投影](../campaigns/seren-2027-002-home-relocation.md) |
| SEREN-2027-003 | family-steward | [投影](../campaigns/seren-2027-003-wedding.md) |

具體私人日期、預算、地點、關係人與個人狀況不在候選包重刊；原 ID／Owner／流程及來源仍可追溯。

## 六項結案條件

1. 重要工作已完成，或有具權者核准的後續方案。
2. 人身及居家安全完成必要驗收。
3. 殘餘風險交接給對應 Owner。
4. 相關家庭成員確認涉及自身的成果與意願。
5. SEREN 確認整體目標及成果。
6. 完成紀錄歸檔並符合共通 Task 結案規則。

## 六步結案流程

Owner 提交最終成果 → 協作部門確認交付 → SEREN 整體驗收 → 相關家庭成員確認自身事項 → 檢查殘餘風險及隱私 → 歸檔後轉 Closed。未符合條件維持 Completed、Active 或 On Hold，不能形式結案。未完成事項保留 Task ref、Owner、待辦與必要交接。

## 共用規則唯一權威

- [T01 分級與必要追蹤](../../protocols/task-lifecycle.md#T01)
- [T02 狀態與結案](../../protocols/task-lifecycle.md#T02)
- [C01 Owner 與協作](../../protocols/communication.md#C01)
- [G01 具權與停止](../../protocols/permission-matrix.md#G01)
- [G02 資料分級](../../protocols/permission-matrix.md#G02)
- [R01 例行服務保護](../../protocols/routine-core.md#R01)
- [Campaign schema](../state/campaign-schema.json)
- [Campaign 看板](../campaigns/README.md)

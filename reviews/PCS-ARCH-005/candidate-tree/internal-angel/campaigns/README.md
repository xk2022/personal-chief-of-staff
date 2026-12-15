# 白天使 SEREN｜Campaign 總覽看板

> **P 去敏化候選投影；PCS-ARCH-005／READ_ONLY・PLAN_ONLY。** 同一路徑供審核；不是原執行證據、live 狀態或已安裝配置。原始歷史未改；本投影不表示公開歷史已清除。
> 原始固定來源：[source](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/internal-angel/campaigns/README.md)；SHA-256 `1be16a0da83890ea86a5decf08025303067e65add46218f0674728534387932a`。非必要私值只由 Owner 在 live 或受控前像核對，不要求重新公開。

此看板是 Campaign 結果的衍生呈現，不另立 Task Registry，不改既有 HomeAssistant／主控板資料讀取關係。外部 readers、handlers、部署位置尚未查得；不因本候選停服務。

| Campaign ID | Owner | 基準狀態 | 原路徑 |
| --- | --- | --- |
| `SEREN-2027-001` | `family-steward` | `Draft` / `None`（非 live） | [P 投影](seren-2027-001-baby-welcome.md) |
| `SEREN-2027-002` | `life-steward` | `Draft` / `None`（非 live） | [P 投影](seren-2027-002-home-relocation.md) |
| `SEREN-2027-003` | `family-steward` | `Draft` / `None`（非 live） | [P 投影](seren-2027-003-wedding.md) |

## 維護欄位與協作

每次更新保留 ID、唯一 Owner、狀態、RAG、下一里程碑、阻塞、待核准、必要 Task ref 與驗收來源。進度依已驗成果及成功條件判斷，未知不填已完成。跨 Campaign 依賴保留相互參照及相關 Owner；資源衝突由 SEREN 協調，必要事項交對應具權者。私日期與數值由 Owner 從受控來源核對，投影不取消原義務。

## 來源與入口

- [Campaign 專屬制度](../governance/campaign-protocol.md)
- [建立範本](campaign-template.md)
- [定期檢討模板](../templates/campaign-review.md)
- [Campaign schema](../state/campaign-schema.json)
- [主控板 schema](../state/dashboard-schema.json)
- [Task 狀態](../../protocols/task-lifecycle.md#T02)
- [私資料分級](../../protocols/permission-matrix.md#G02)

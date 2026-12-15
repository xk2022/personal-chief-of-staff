# 共用Knowledge Query Contract（候選 v004）

本契約資料欄位為B邏輯模型，Grok adapter為C候選，真查詢/移轉或Memory操作為D。不是已部署API、中央資料庫或新授權。行為規則唯一權威為[Knowledge K01–K04](../knowledge-core.md)，公司介面見[E01–E06](../../external-angel/business-interface.md)；本文件只定envelope/驗證。

## request/response欄位

| 欄位 | 必填/意義 | 權威、缺值與失敗處理 |
|---|---|---|
| contract_version/design_status/maturity | 必填；PERSONAL_PCS_V3_004/P_CANDIDATE；B/C/D明分 | 版本Owner為本規格維護者；新版本不自動更新Bot |
| query_id/original_task_ref/intent | 必填；query_id只是本次關聯鍵，不是新Task ID；原單可null | 原請求及其Owner；T0不另建單，公司原單不另私編 |
| requester | role/domain/purpose/grant_refs | 原授權與資料Owner；有role不等於有scope或跨域轉交權 |
| source_registry_ref/resolution | 既有導航來源、公司/專案詞、原單/產品Repo；未解析可null | 原公司索引/原單；不建第二總表，不猜同名案 |
| required_claim_kinds | 所需8種證明範圍的子集 | 問題意圖；不每案強讀全部來源 |
| load_plan | 每來源必要slice/purpose；可為空待定位 | 當次暫時上下文，不強制持久化表單；缺來源只列gap |
| read_policy | READ_ONLY及三項禁止寫入/Memory/dispatch=false；max_source_reads可null | 當次已有預算；schema不新訂正式讀取配額或KPI；副作用不明即停 |
| source_observations | source id/kind/locator/Owner/domain/classification/status/navigation/approval basis；版本時間環境scope、access/freshness、observer platform | 原來源及觀測者。設定C/快照S/歷史H/治理D/設計P/執行R分開；看不到留NOT_VERIFIED，不假補SHA |
| claims | 每主張kind/text/status、source_ids、authority/version/environment/evidence | 原權責來源；SUPPORTED只指該主張/範圍，不是Grok Runtime PASS |
| conflicts | 各來源ID、版本時間環境scope、未決問題/原Owner | 不以新總覽覆原證、不重派；同公司規範衝突依公司原仲裁 |
| execution | 真正observer平台/runtime/trace與是否實際讀取 | DESIGN_ONLY例不得聲稱讀取；Codex trace不能記成Grok trace |
| response | 範圍內結果、目前狀態、阻擋、下一步及主責、限制/原窗口 | 原窗口只整合獲准結論；不能宣稱已派工、代驗或另改送 |
| failure_codes/runtime_status | 缺權/定位未明/缺件/過期/衝突/工具/額度/副作用/Runtime未得分開 | 不把BLOCKED/404直接當平台不支援。003 blocked及004 deferred不解除 |

`source_kind`八種值對應K01的正式/候選/狀態/工程/核准/客戶驗收/歷史/偏好。資料分類值以原Owner政策引用，不另造公司L級；出處的敏感payload不進本envelope。共享schema不共享內容或帳號。

## 去敏化範例與結構驗證

完整[synthetic JSON](examples/knowledge-query.json)沒有實際客戶、憑證、帳號或私人設定，execution=NOT_EXECUTED；它示範可導航但客戶驗收仍未知，不是實際答案。[Draft2020-12 schema](knowledge-query.schema.json)可本機驗型別、必填及基本條件：正式來源須CONFIRMED/EFFECTIVE且來源證據類別為F/D，不得用draft或P/U/S冒充、SUPPORTED需證據引用、客戶驗收SUPPORTED需權責/版本/環境、READ_OBSERVED需runtime/trace、只讀政策不得改true。

## 跨欄語義（schema之外仍要檢查）

1. claim.source_ids全部存在於source_observations，且主張環境/版本與來源proof_scope一致。
2. 客戶驗收SUPPORTED至少有非navigation的CUSTOMER_ACCEPTANCE來源；部署/工程/QA或approval alone不算。正式norm亦須有效正式來源/原核准，不能由candidate或Memory支撐。
3. 不把source_updated_at/observed_at/effective時間混同；mutable Issue/comment與固定SHA各標版本；來源as-of不被新的查詢時間抬升。
4. READ_OBSERVED需同平台實際trace；本例及本輪為NOT_EXECUTED，不因schema正例有效就有Runtime PASS。
5. 原授權scope、資料Owner允許用途/接收域與傳輸最小化仍人工/具權語義核對，不能靠schema授權。

本契約可在獨立副本以Schema與語義條件檢查；這不是Grok Runtime驗收，不新增服務。schema的必要欄不是所有T0都須落一份JSON檔，實作可用等價暫時結構；只有重要決策/交接/交付/驗收才依既有規則回原紀錄。

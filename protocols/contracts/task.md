# Task Contract 0.4（候選）

本契約是T01–T04的資料介面，不是另一份狀態政策、正式API或新表單。規則唯一權威為[Task Core](../task-lifecycle.md)，欄位形狀由[JSON Schema](task.schema.json)表達，機器矩陣為其衍生，不可分頭修改成不同語義。成熟度B；runtime NOT_VERIFIED／RUNTIME_VALIDATION_DEFERRED。

## 欄位

| 欄位 | 必填性 | 定義/約束 | 來源/責任與缺失行為 |
|---|---|---|---|
| contract_version/design_status/runtime_status | 必填 | 候選0.4／P／NOT_VERIFIED；模型有效不證live執行 | 本交付版本；本輪只B設計，C/D待驗 |
| governance_domain/task_id/legacy_record_ref/original_record_ref | 必填；ID依類型 | PERSONAL原紀錄與必要私人ID；COMPANY_REFERENCE只公司原ref且task_id=null | 原任務/原資料Owner；不重編、不建公司私人平行單 |
| classification_scheme/classification/native_classification | 必填 | 私人scheme PERSONAL_PCS_V3_004及T0–T4；公司private classification=null，保native scheme/level | T01；分類缺值不得默認成低風險授權 |
| state_scheme/state/native_state/record_mode | 必填 | 私人九態或公司native只讀投影，T0/T1不強制ORIGINAL_RECORD | T02；source缺失NOT_VERIFIED，不推已完成 |
| owner_role/ownership_revision/record_revision | 必填 | 原scope主責與單調revision；具權接手才更新owner | 原紀錄具權writer；CAS能力未驗時人工單一writer |
| current_epoch/closure_integrity/closure_events/reopen_history | 必填可空history | 同ID修正循環；closure_integrity表示最近歷史結案是否INTACT/CHALLENGED，不替代state；每closure含原epoch/驗收refs/歸檔/owner/時間；reopen含有效authority、same_scope、reason/finding、舊closure及expected revision | T03；未知授權不再開，歷史不刪，純新資訊不再開 |
| deliverables | 必填非空 | 每項deliverable_id唯一，owner/Expected Output/scope/version/environment明確；整合owner不取代專業owner | T01/C01；多成果驗收逐項核對 |
| authorization | 必填 | action_grant_refs/allowed_actions/requested_side_effects/stop_lines；真grant由正式權責及scope證明 | G01；工具有方法不授權，空grant不准未核副作用 |
| facts | 必填 | execution/delivery/acceptance/publication分欄；每acceptance具epoch/deliverable_id/verdict/actor/scope/version/environment/evidence | T02；latest有效事件才可證當前成果，不取any PASS |
| reply_window | 必填 | original_conversation_ref可未知，reply_owner固定；新目的地需新明確authority ref | C03；原窗不可達只留原紀錄，不自行轉送 |
| last_transition | 必填 | from/to/event與最少event證據；NORMAL/VERIFICATION_FAILURE/AUTHORIZED_REOPEN或公司只讀觀測 | T03合法31邊；未列邊禁止，Cancelled不能自動恢復 |
| finding_refs/lifetime_verification_failure_count/history_policy | 必填 | finding引用與既有同任務失敗次數append-only，保留原PASS/withdrawal/closure | T02/T03；再開不歸零繞過既有升級 |

## 去敏化範例

下例只演示同原ID、原授權內修正的epoch1，保留epoch0 PASS、爭議與closure。所有URI/權責/證據都是合成placeholder，不是真實Bot、核准或執行紀錄。

完整合成JSON只保留在[唯一範例檔](examples/task.json)，按需查閱；本段不再複製同一份123行資料。欄位、Schema外語義、九態與31邊均不變。

完整例另見[examples/task.json](examples/task.json)。

## Schema之外的必要語義

1. 每次private transition的to必等於current state，from/to須出現在31條合法邊；from=CLOSED只許AUTHORIZED_REOPEN。
2. 再開的new_epoch等於current_epoch且等於所引用prior closure epoch加1，prior_closure_ref確實存在且屬原任務先前epoch；expected_record_revision與原紀錄revision相符，actor/owner具該筆有效修正權且原scope不變。schema中的字串不是權限證明。
3. VERIFIED/CLOSED必逐一找到所有當前deliverable在current_epoch、同scope/version/environment的最新有效PASS；後來WITHDRAWN/DISPUTED不再有效，舊epoch不能代新驗收。多成果只一項PASS不夠。
4. CLOSED必有當前epoch的新closure event，不得拿舊closure作新結案。closure只追加、不覆寫原驗收/歸檔；life-time failure count不可因再開歸零。更新前從原紀錄核對，不以本地快取重寫他人新事件。
5. execution/delivery/publication證據所指版本/環境/範圍與實際source核對；RELEASED還需具權publish action及當次grant，不因VERIFIED自動發布。
6. COMPANY_REFERENCE的ID/native狀態僅只讀引用；不讓私人Task schema寫公司原單或擴大任務權。

## 缺失、衝突與失敗

缺原ref/owner/scope先整理為待確認，不造公司單。缺必要決策/核准的待辦按目前狀態的合法路徑進PENDING_APPROVAL；**EXECUTED首次驗收失敗且修正需新核准，先EXECUTED → BLOCKED，記必要決策/核准及待誰，再BLOCKED → PENDING_APPROVAL，不可直接跳轉**。VERIFIED首次抽查失敗且需新核准，仍可依法直接VERIFIED → PENDING_APPROVAL。第二次同任務失敗或同時有其他阻礙時BLOCKED優先，保留原證據，再依合法出邊處理。若來源是CLOSED且未確認有效再開資格、同scope或修正owner，仍保留CLOSED追加finding待確認；同scope、owner與有效修正grant已確認但有執行資料/能力阻礙，才依受控再開合法進BLOCKED。其餘已合法再開或非CLOSED狀態的資料/能力/權限/最新證據不足，按合法路徑屬BLOCKED；都以原窗口規則處理，不每個中間步驟發訊。404/拒權/未讀/過期/版本衝突分列，不把較新總覽當正式驗收。不能確認副作用是否已做時先核原證據，不盲重試。

沒有Grok CAS/安全附加寫/版本檢索能力時，原owner在原獲准紀錄人工序列；無writer權只留最小草稿及限制，不能藉建中央資料庫、另開對話或硬編Bot list補洞。平台依賴六欄及驗收在Task Core；本輪無正式操作。

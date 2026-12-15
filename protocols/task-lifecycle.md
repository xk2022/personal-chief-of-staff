# Task Core｜最小紀錄與合法狀態

規格版：PCS-V3-005-candidate-0.1。T規則在本檔為唯一候選權威；模型與Prompt為投影。候選未生效、未安裝。Runtime：RUNTIME_VALIDATION_DEFERRED；Implementation：IMPLEMENTATION_NOT_AUTHORIZED。總原則與成熟度見[Constitution](../README.md#candidate-status)。

## 日常使用者只需必要進度（T02的衍生呈現）

內部九態與31條合法邊不變，不要求使用者學會或逐步選狀態。一般回覆只說「目前到哪、缺什麼、下一步及誰負責」，依需要顯示待決策/受阻/待驗收；仍區分已執行、已交付、已驗收、已結案。未開工的已接收不可說已執行，未送達不可說已交付。T0不建單，T1只必要原紀錄；索引或狀態顯示不是新表單、Gate或排程。

<a id="T01"></a>

## T01｜分類與最小紀錄

分類方案固定`PERSONAL_PCS_V3_004`，不覆寫002的候選scheme，也不套公司原生level。先判實際成果與持續性，再判是否為整合專案及重大風險：T4 > T3 > T2 > T1 > T0。這是選擇描述，不是新的授權等級。

T4限實際重大/高影響事項；一般健康常識詢問仍可T0，不因關鍵字強制建單。T3是需要共同目標、相依及整合的跨角色專案；同時問兩個無相依問題可分兩個T0/T1成果，不強迫建立專案。任何類型都要核資料與動作授權：T0也不能越權讀，T4的分類本身也不授權外發或付款。

### T0 一般詢問

| 欄位 | 規格 |
|---|---|
| Task ID | 不強制；沿原對話引用，不為聊天建單 |
| 持久化 | 原對話與必要來源足夠，只有重要決策/需交接/交付或驗收事件才回原獲准紀錄 |
| 主責角色 | 具能力與讀取授權的直接入口/專業角色 |
| 狀態管理 | 可用短回覆表達完成/限制，不強制逐步落九態事件 |
| 交付證據 | 直接回答及必要版本/來源；未知明示 |
| 核准要求 | 分類不授權；跨域資料或外部動作仍依G01/G02 |
| 驗收方式 | 原問題與來源/範圍相符，自驗；不新增主管核章 |
| 結案條件 | 回答已提供或限制/待補已說明，對話工作可結束；沒有正式Task記錄時不宣稱已進CLOSED，不冒稱後續動作已做 |
| 重新開啟條件 | 原對話補正即可，不建立正式reopen審核；升為持續工作才沿原紀錄分類 |
### T1 單次交辦

| 欄位 | 規格 |
|---|---|
| Task ID | 不強制另編；已有原ID沿用，單份文件/原請求引用可唯一識別 |
| 持久化 | 原成果位置及必要主責/停手/證據；不另寫日誌全文 |
| 主責角色 | 該唯一成果專業主責，整合主管不取代 |
| 狀態管理 | 必要里程碑記原紀錄，不為每個草稿切態 |
| 交付證據 | 成果版本/位置、預期與限制；執行副作用另證 |
| 核准要求 | 可逆草稿/整理依既有授權；外發/付款等仍需有效當次授權 |
| 驗收方式 | 按Expected Output自驗，適用時原權責抽查 |
| 結案條件 | 依Expected Output完成輕量自驗且原成果/證據可定位；若只交付而未驗收，不標VERIFIED/CLOSED，不新增主管核章 |
| 重新開啟條件 | 已記CLOSED者按T03具權原範圍同ID再開；未持久化的小更正只原對話 |
### T2 持續追蹤

| 欄位 | 規格 |
|---|---|
| Task ID | 必要可追溯ID；有原單/索引沿用；舊資料原ref可作legacy key，不自動重編 |
| 持久化 | 原工單或獲准索引保留狀態、決策、下一步/主責、證據，事件異動才寫 |
| 主責角色 | 持續成果一位owner，必要協作者不共同持有同一交付責任 |
| 狀態管理 | 九態及每成果四事實；重試/等待不重開任務副本 |
| 交付證據 | 每次重要成果的版本/環境/範圍，當前與歷史分開 |
| 核准要求 | 持續追蹤不是持續外發授權；每動作核原grant與有效期 |
| 驗收方式 | 每成果按目標核對，長期服務沒有新資訊可留紀錄而不通知 |
| 結案條件 | 指定追蹤範圍完成、驗收與歸檔證據齊；具權終止走CANCELLED，不當成果已驗收結案 |
| 重新開啟條件 | 同追蹤範圍具權修正按T03；新期間/新成果先識別相依，不自動複製單 |
### T3 跨角色專案

| 欄位 | 規格 |
|---|---|
| Task ID | 沿原專案/Campaign ID，成果用deliverable_id，不為每個角色另造平行工單 |
| 持久化 | 原紀錄中成果owner、依賴與整合下一步；可並行就並行 |
| 主責角色 | 每成果一位專業owner＋一位必要整合角色；跨翼由Alfred協調 |
| 狀態管理 | 子成果獨立事實，母項只彙總已證範圍；部分完成不整案VERIFIED |
| 交付證據 | 分成果證據＋介面/相依整合核對，不能只貼轉述 |
| 核准要求 | 各域各動作依原權責；跨角色不擴資料scope或派公司工權 |
| 驗收方式 | 專業自驗/適用抽查；整合者只驗介面/整合成果，不代公司獨立QA |
| 結案條件 | 本次所有必要成果與相依已驗，或取消/排除項獲原權責確認並留證 |
| 重新開啟條件 | 同範圍問題重開受影響成果/必要整合範圍，保留其他已證成果；禁止全員重做 |
### T4 重大或高風險事項

| 欄位 | 規格 |
|---|---|
| Task ID | 必要原ID或legacy ref；公司只保公司ID及獲准私人索引 |
| 持久化 | 保留原核准範圍、責任、資料限制、重要決策/證據，不搬敏感全文 |
| 主責角色 | 該成果的既有具權專業owner；人類/公司權責保留不可委代決策 |
| 狀態管理 | 九態不替代風險與grant；待核與受阻分清，部分不得冒稱全案完成 |
| 交付證據 | 足以覆核版本/環境/實際副作用/驗收/核准範圍的最小證據 |
| 核准要求 | 沿既有高影響/不可逆/費用/外發/資料轉交核准，不另造正式風險KPI或全面Gate |
| 驗收方式 | 依適用原治理的具權驗收；公司ENG/QA/SEC/發布責任獨立 |
| 結案條件 | 適用核准與驗收/歸檔可核對，保留殘餘限制；未知不結案假成功 |
| 重新開啟條件 | T03之外再核原風險/授權是否仍有效；需新權責決策才PENDING_APPROVAL，不自動董事長逐項簽核 |
### 舊候選分類相容

002的T3「外部/成本/不可逆」改為獨立`authorization.requested_side_effects`及有效grant判斷；002的T4「跨體系/重大專案」依是否重大高風險判T4，單純跨角色專案可T3。**不得只按數字換碼**；舊scheme、原標籤與原grant留歷史，只有下一次有必要事件且具權維護者才按實際成果評估新scheme，不批次重編、不重開工單。公司維持原ID、原scheme與原生狀態；私人只保存獲准索引/唯讀投影。

持久化只在重要決策、卡住需交接、交付、驗收時更新原工單/索引，最少「目前狀態／已定決策（如有）／下一步及主責／證據」。日常小步驟和草稿往返不重寫日誌；公司既有結案摘要照留。已有原ID就沿用；新必要私人ID仍按現行角色單字、台北日期與序號，不另改公司編號。舊資料可先保留`legacy_record_ref`，不用為適配schema立即補單。

<a id="T02"></a>

## T02｜狀態與事實

九態是私人任務語義，Bot snapshot、日誌tag及公司狀態是不同視圖。每個狀態更新帶原ref、成果範圍、owner、revision、操作者authority與事件時間。`ROUTED`只證路由已定，dispatch/acceptance另依C02；沒有receipt不稱平台已派工或已接手。

| 狀態 | 進入所需事實 |
|---|---|
| RECEIVED | 原請求抵達及來源時間 |
| ROUTED | 成果範圍、分流依據及唯一專業owner已定 |
| IN_PROGRESS | 具權owner開始處理的可核對紀錄；不代表已交付 |
| PENDING_APPROVAL | 缺適用權責人的決策/核准；明列待誰及scope，不全部上提董事長 |
| EXECUTED | 指定範圍動作有執行證據；草稿產出不能冒稱寄送已做 |
| VERIFIED | 每個必要當前成果在本epoch/版本/環境/範圍有有效驗收PASS |
| CLOSED | VERIFIED基礎上原紀錄/證據可定位，追加closure event與歸檔位置 |
| BLOCKED | 缺資料/權限/能力/外部相依，列缺什麼/等誰/最後可證進度 |
| CANCELLED | 原權責明確取消與範圍，非成果完成；不自動恢復 |

### 四種事實不可互代

| 欄位 | 意義 | 最少證據及不能推論 |
|---|---|---|
| `facts.execution_status/execution_evidence_refs` | 原定動作已做 | 版本/環境/範圍/操作者及執行證據；不推送達/驗收 |
| `facts.delivery_status/delivery_evidence_refs` | 成果到約定原位置/原對話 | 位置/版本/送達receipt或原紀錄交付證據；UNKNOWN不重寄 |
| `facts.acceptance_records` | 指定成果經適用責任者核對 | epoch、deliverable、版本、環境、scope、verdict/驗收者與證據；測試PASS不代客戶驗收 |
| `facts.publication_status/publication_evidence_refs` | 對指定環境/對象正式發送/發布 | 當次有效grant＋實際發布證據；VERIFIED不授發布權，沒有發布範圍可NOT_APPLICABLE |

驗收以每個當前`deliverable_id+current_epoch+scope_ref+version+environment`的**最新有效事件**為準。舊epoch PASS、不同環境PASS，或之後已WITHDRAWN/DISPUTED的PASS均不可讓目前任務VERIFIED。多成果只驗完一份時仍不得整案通過。撤回/爭議只追加，不覆寫原PASS、原驗收者或時間。`lifetime_verification_failure_count`保留同任務既有失敗歷史，再開不歸零規避第二次受阻升級。

### 九態與兩組四標籤完整映射

「四執行標籤」是[已交辦]/[已執行]/[已驗收]/[待核]；每日索引另有「已完成/進行中/待核准/卡關」。不是同一組，不是新增狀態。下表每個九態都有明定：無真實等價用`null`，保留raw state與補充文字，**不造第五個日誌標籤、不拿近似標籤反推驗收**。若索引工具只能接四值且不能表達null，留原狀態連結/必要摘要，不硬寫錯標籤。

| 私人狀態 | 執行標籤 | 每日索引標籤 | 必帶文字 |
|---|---|---|---|
| RECEIVED | null（無等價） | 進行中 | 已接收，尚未開工 |
| ROUTED | [已交辦] | 進行中 | 已分流，不等於平台已派工/接手 |
| IN_PROGRESS | null（無等價） | 進行中 | 執行中，未交付/未驗收 |
| PENDING_APPROVAL | [待核] | 待核准 | 待誰/待何種核准 |
| EXECUTED | [已執行] | 已完成 | 動作完成，尚未驗收；不代表已送達 |
| VERIFIED | [已驗收] | 已完成 | 已驗收，尚未歸檔結案 |
| CLOSED | [已驗收] | 已完成 | 已結案；保留closure epoch；不代表已發布 |
| BLOCKED | [待核] | 卡關 | 缺什麼/等誰，不等同待董事長 |
| CANCELLED | null（無等價） | null（不適用） | 已取消，非成果完成；索引顯示raw state，四標籤欄不適用 |

### Bot snapshot及公司投影

`working`只證Bot自記活動，不能讓所有task變IN_PROGRESS；`pending_approval`要有原task ref及真正待核scope才投影；`idle`不代表全任務已驗收/結案；missing/UNKNOWN/過期來源全部保留NOT_VERIFIED與as_of，不當FAILED或完成。snapshot單點讀取可省喚醒，不能成為Task單一權威。

公司原生狀態只作唯讀顯示投影，完整12項在[模型](models/task-state-model.json)。REVIEW→EXECUTED只指待獨立審查，ACCEPTED→VERIFIED只指原驗收範圍，不能推客戶接受/發布；FAILED保留公司原生終止，無私人等價。`COMPANY_REFERENCE`不產私人Task ID、不修改公司狀態、不另建公司平行工單，公司動態回寫仍由公司具權角色。

<a id="T03"></a>

## T03｜合法轉換、抽查失敗及受控再開

[31條轉換與9×9完整矩陣](models/task-state-model.json)為本規格的機器可讀衍生，未列邊一律禁止。一般完成路徑下圖不代表T0/T1要逐步寫單；事件實際發生且有必要追蹤時才留紀錄。

```mermaid
stateDiagram-v2
    [*] --> RECEIVED
    RECEIVED --> ROUTED
    RECEIVED --> PENDING_APPROVAL
    RECEIVED --> BLOCKED
    RECEIVED --> CANCELLED
    ROUTED --> IN_PROGRESS
    ROUTED --> PENDING_APPROVAL
    ROUTED --> BLOCKED
    ROUTED --> CANCELLED
    IN_PROGRESS --> PENDING_APPROVAL
    IN_PROGRESS --> EXECUTED
    IN_PROGRESS --> BLOCKED
    IN_PROGRESS --> CANCELLED
    PENDING_APPROVAL --> ROUTED
    PENDING_APPROVAL --> IN_PROGRESS
    PENDING_APPROVAL --> EXECUTED
    PENDING_APPROVAL --> BLOCKED
    PENDING_APPROVAL --> CANCELLED
    BLOCKED --> ROUTED
    BLOCKED --> IN_PROGRESS
    BLOCKED --> PENDING_APPROVAL
    BLOCKED --> CANCELLED
    EXECUTED --> VERIFIED
    EXECUTED --> IN_PROGRESS : 驗收/抽查失敗 追加歷史
    EXECUTED --> BLOCKED : 驗收/抽查失敗 追加歷史
    VERIFIED --> CLOSED
    VERIFIED --> IN_PROGRESS : 驗收/抽查失敗 追加歷史
    VERIFIED --> BLOCKED : 驗收/抽查失敗 追加歷史
    VERIFIED --> PENDING_APPROVAL : 驗收/抽查失敗 追加歷史
    CLOSED --> IN_PROGRESS : 具權同scope再開 新epoch
    CLOSED --> BLOCKED : 具權同scope再開 新epoch
    CLOSED --> PENDING_APPROVAL : 具權同scope再開 新epoch
    CANCELLED --> [*]
    note right of CLOSED
        當前epoch可結案
        僅具權同範圍修正才新epoch再開
        原closure及驗收歷史不變
    end note
```

驗收/抽查失敗先追加原結果的缺漏、撤回或爭議證據，保留原驗收及歷史，並按來源狀態走合法出邊：

- **EXECUTED首次驗收失敗**：仍具原修正權且可修→IN_PROGRESS；若修正需新核准，先`EXECUTED → BLOCKED`，記錄必要決策/核准及待誰，再依合法`BLOCKED → PENDING_APPROVAL`處理。**沒有EXECUTED直達PENDING_APPROVAL的邊**。
- **VERIFIED首次抽查失敗**：仍具原修正權且可修→IN_PROGRESS；修正需新核准時可依既有合法邊直接`VERIFIED → PENDING_APPROVAL`。
- **同一任務第二次失敗**或另有scope/資料/能力阻礙：BLOCKED優先並沿既有責任升級；若同時需要新核准，先把待核事項列入阻礙，再依合法BLOCKED出邊處理。涉及外發/付款的受影響部分停止，不能先做後補。這是既有適用驗收/升級，不新設全面工程Gate。

### CLOSED後的四分支

1. **僅新資訊、過期總覽或來源矛盾**：原紀錄追加finding/差異，原CLOSED不動；不自動重派或因時間變化開單。
2. **同原範圍、原權責明確修正交辦，或主責本來就具有效修正權**：先核原grant仍有效且scope相同，追加`reopen_history`，保留原`closure_events`與驗收/撤回事件，`current_epoch`由所引用最近原closure epoch加1，沿**同原ID/原紀錄**受控再開。可立即在既有授權修正→IN_PROGRESS；有非核准阻礙→BLOCKED；缺必要新決策/動作授權→PENDING_APPROVAL。
3. **不同新成果或新增實質scope**：不是本reopen路徑；由原權責按既有授權決定新/關聯工作，記關聯但不自動另立私人/公司單。
4. **普通T0或未持久化單次回覆補正**：在原對話必要更正即可，無須為更正創造正式再開或董事長核章流程。

`closure_integrity`保留最近歷史結案的INTACT/CHALLENGED判定，不替代state或驗收。新epoch再結案必追加該epoch的新closure event，不能重用舊歸檔事件。

每筆再開必有authority_ref、authority_basis（原權責明確修正/既有修正grant）、same_scope_confirmed、reason、finding_ref、prior_closure_ref、owner_role、expected_record_revision、new_epoch。若來源仍為CLOSED且尚未確認有效再開資格、同scope或修正owner，維持CLOSED並追加finding待確認，不能先非法再開成BLOCKED；當同scope、owner與有效修正grant都已確認，僅有資料/能力等執行阻礙時，才可依受控再開合法走CLOSED → BLOCKED。已合法再開或其他非CLOSED狀態的阻礙，按其合法路徑處理。不能用`same_scope_confirmed=true`的自述當核准。原紀錄修正權足夠時不另要求董事長核准；只有原紅線要求的人類決策/副作用仍另核。

再開是新事件，不刪舊結案：例如epoch0在當時驗收結案，後來finding指出不符，追加DISPUTED與epoch1修正。epoch0仍可追溯；當前epoch1沒有新PASS就不能以舊PASS維持VERIFIED。取消任務沒有自動恢復邊，需要新的具權明確需求時先按原權責釐清，不把普通新訊息當恢復授權。

**相對002的候選變更**：002維持CLOSED終態，後續只關聯糾正工作；004依本輪要求補足同範圍受控同ID再開，避免為修正重造單且不破壞歷史。這是成熟度B設計，尚未改正式F、公司制度或任何live紀錄；未核採用前不得按此實際遷移。

<a id="T04"></a>

## T04｜去重、接手與事件一致性

任務辨識沿`original_record_ref+deliverable_id+scope revision`；執行與回覆分用去重鍵，詳C02/C03。重複事件保留alias/source，不另創成果Owner；相似文字但原請求不明只列候選關聯，不擅合併私人/公司或敏感領域。

owner變更必核`expected_record_revision`與`ownership_revision`、原授權及C04接手條件。沒有CAS/鎖能力時，由原單一owner在原紀錄人工序列核對，其他入口只做草稿/查證；不讓兩個Bot同時執行副作用。無法確認某動作是否已執行，先查原證據，不能把timeout當可盲重試。

狀態更新及同ID再開只由原紀錄具權writer執行；寫入權、帳號scope及資料可轉範圍不因Task分類新增。工作回寫觸發與原窗口仍沿C03/G01；公司工作只保公司原流程。


## 按需平台能力

必要能力、既有證據、未驗事項、主候選、降級與驗收集中在[38項平台待驗清冊](../runtime/grok/platform-dependencies.json)。這是遷移與能力驗收前置，不是日常接單Gate；沒有Grok Runtime PASS。具體操作仍需原具權角色與該筆有效授權。

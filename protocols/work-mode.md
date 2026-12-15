# Work Mode｜獨立呈現契約

規格版：PCS-V3-005-candidate-0.1。W規則在本檔為唯一候選權威；模型與Prompt為投影。候選未生效、未安裝。Runtime：RUNTIME_VALIDATION_DEFERRED；Implementation：IMPLEMENTATION_NOT_AUTHORIZED。總原則與成熟度見[Constitution](../README.md#candidate-status)。

<a id="W01"></a>

## W01｜單一入口、分域執行與保護範圍

命令「董事長上班了」→Alfred辨識WORK；「董事長下班了」→Alfred辨識OFF_WORK。Alfred負責scope/來源/相依與結果整合，不為此喚醒每個專業Bot互相轉述。私人路徑：董事長→Alfred→私人既有具權執行者→私人核准目標。公司路徑：董事長→Alfred→公司既有具權角色→公司核准目標。公司操作者/實際工具/技術scope均 `COMPANY_WORK_MODE_OPERATOR_UNVERIFIED`；不能自行指定GM/QA就當已有Profile權，更不能用私人治理職權或共用帳號補上。

實際可執行範圍為平台能力∩帳號scope∩角色授權∩當筆有效操作範圍。未授權目標標NOT_AUTHORIZED/待核，不為追求全成功擴權；這不取消完整WorkMode目標，而是如實呈現尚未套用範圍。原對話由Alfred依原窗口規則彙整一次；執行者只留必要receipt，不各自發承接/完成通知。

本功能只改 `presentation.avatar_color`。形狀、原核准專色定義、task狀態/owner、工作能力、排程、通知政策、資料/帳號權限、角色責任、長期Memory全部不變。WORK不代表開始工作，OFF_WORK不代表停任務或排程；真服務不依賴Office UI是否存在。任何受保護欄位出現異動即停止受影響操作並留finding，不藉修復擴權。

<a id="W02"></a>

## W02｜原色權威、最小契約與模式狀態

每個對象的shape與OFF_WORK色只取**原核准F定義＋有效變更核准**，核對版本；WORK恆為gray。機器契約保留17組F定義及原URL/commit，全部live觀測null。它不是17個當前可控Bot清單，也不是新顏色核准；缺獨立profile的邏輯角色不從主管複製形色，不新增實體Bot。F表、live形色、使用者新核准不一致先列版本/時間/範圍與衝突，不自行選新專色或將當前任意色覆寫權威。

| 欄位組 | 必填及語義 | 權威/Owner/缺值行為 |
|---|---|---|
| request id、request time/timezone、actor、command、desired mode | 每請求必填；首筆supersedes可null；時間不可得明示null/UNKNOWN | 原命令事件；Alfred整理，不編造實際發送/執行時間 |
| mode sequence、supersedes request、target scope、original reply window | 同scope意圖序列並保留逐target最新授權request/sequence；不同scope若目標重疊也逐target排舊重試；原窗口/目標不可自行換 | 原請求/既有紀錄；無可靠序列能力則人工依命令順序核對並標技術去重未驗 |
| authorization refs、approved profile version refs、dispatch status | 授權與形色來源分開；派送沒有receipt維持NOT_VERIFIED | 各體系權責/操作者；空grant不能做color write |
| per-Bot bot ref/physical ID/system/executor | 邏輯與實體分欄；現有實體ID未知可null | live registry與既有mapping；不把routine id3d當Bot ID |
| per-Bot capability/authority/ref、desired color | 每目標當次核對；WORK gray，OFF只取該Bot核准專色 | 平台/帳號/原核准；未知profile或權限不操作 |
| observed shape/color/time、operation status、error、receipt、attempt | 逐Bot讀回實際值；null/UNKNOWN不能等於desired | 實際平台read/operation receipt；只有成功回應而不能核色/shape時不判APPLIED |
| protected state evidence refs | 任務/能力/排程/通知/權限/責任等保護項的可觀測前後對照 | 原體系來源；未取得證據不能宣稱「已驗證未變」 |
| retry guard/limit、aggregate status | 只限最新意圖/具權失敗項，預算未核null | 原操作授權；無上限不自動重試，不新增定時補救 |

模式請求狀態機是獨立投影，不寫Task或Bot工作狀態：

```mermaid
stateDiagram-v2
    [*] --> REQUEST_RECORDED
    REQUEST_RECORDED --> READY_AUTHORIZED: scope/profile/capability有可用證據
    REQUEST_RECORDED --> BLOCKED: 必要授權或來源不明
    READY_AUTHORIZED --> IN_PROGRESS: 後續具權操作開始證據
    IN_PROGRESS --> APPLIED: 全部核准目標讀回正確且shape不變
    IN_PROGRESS --> PARTIAL: 至少一成功且有失敗/未授權/未知目標
    IN_PROGRESS --> UNKNOWN: 無充分readback或receipt
    IN_PROGRESS --> BLOCKED: 受保護欄位異動/不安全副作用
    PARTIAL --> IN_PROGRESS: 最新意圖且已核准失敗部分可重試
    UNKNOWN --> PARTIAL: 只讀reconcile後仍有混合結果
    UNKNOWN --> APPLIED: 只讀reconcile證實所有目標
    BLOCKED --> READY_AUTHORIZED: 阻礙解除且原授權仍有效
    REQUEST_RECORDED --> SUPERSEDED: 更新意圖取代
    READY_AUTHORIZED --> SUPERSEDED: 更新意圖取代
    IN_PROGRESS --> SUPERSEDED: 新意圖使未完舊操作/重試失效
    PARTIAL --> SUPERSEDED: 新意圖取代舊重試
    UNKNOWN --> SUPERSEDED: 新意圖取代
    BLOCKED --> SUPERSEDED: 新意圖取代
    APPLIED --> [*]
    SUPERSEDED --> [*]
```

逐Bot狀態為PENDING/APPLIED/FAILED/NOT_AUTHORIZED/UNKNOWN/SUPERSEDED。只有全目標讀回正確才能總體APPLIED；對scope中未授權/未知項必列明，不偷偷刪目標來變全成功。新的命令形成新的request；既有APPLIED歷史不覆寫。

<a id="W03"></a>

## W03｜重複命令、部分失敗、復原與結果整合

1. **同request/同mode序列重送**：查原紀錄與逐Botreceipt，已APPLIED者不再呼叫；有相同意圖但缺可靠request ID時先核對最新序列/觀測，不把文字相同一律當同筆或一律重做。流程去重不能宣稱技術exactly-once。
2. **更新意圖**：同scope新序列使舊未完重試SUPERSEDED；scope部分重疊時只按每個已核實實體target的最新授權request/sequence取代，不把未重疊目標的原請求一併抹掉；舊WORK重試不得在新OFF_WORK之後把色改回gray。尚在途舊操作若無法取消，停止新增舊呼叫，先reconcile在途結果，再只按最新且仍有效授權修正；不將取消請求當已取消。
3. **部分失敗**：保留成功項，只重試「已確認失敗＋當次仍有權＋最新意圖＋額度/次數內」目標。UNKNOWN先讀回，不能盲改；任何scope外、shape變更或副作用立即停受影響部分。讀不到保護項不假稱它們已驗證未變。
4. **恢復原色**：OFF_WORK永遠根據原核准專色與版本；不以最後讀到的gray或失敗操作中間色當原色。部分失敗回復限該目標及原授權color，不能自動回復整個帳號或覆蓋其他合法新意圖。若需要額外未授權的color write，先留原紀錄待原權責決定，不自行補救。
5. **結果彙整**：Alfred在原交辦窗口彙整成功/失敗/未授權/UNKNOWN、來源版本與下一步一次；其他Bot不重複轉述。沒有平台dispatch/acceptance/operation/delivery證據分別維持未知，不能因候選adapter存在就說已通知全體。
6. **最小成本**：一個事件產生一次最小批次清單、重用已獲准profile版本、只讀必要變更與失敗項、沿原紀錄保存request/sequence。不得新增Office/status監控cron或喚醒全員確認。無可用Token meter只記calls/目標數/重試/必要payload量，不估精確節省，也不取消完整切色需求。

## 實作候選與不可用降級

| 候選 | 保留語義/主要優點 | 平台/成本依賴 | 失敗與回復 |
|---|---|---|---|
| W1 獨立WorkMode adapter（主候選） | 同一contract處理兩命令，與Office場景解耦；可按scope批次 | Grok合法Profile read/write與目標mapping，皆U；不要求新中央service | 逐Botreceipt/sequence，撤binding與限scope前像回復；不能假有批次能力 |
| W2 獨立輕量mode service（比較） | 可獨立處理mode但不能接管所有角色 | 新host/保管/費用/維運及雙體系scope未核 | 故障與集中權限風險，前像/版本/binding可回復後才可選 |
| W3 拆既有handler mode部分（比較） | 沿既有觸發，前提是能證純mode解耦 | handler/deploy/readers未定位；最易誤傷真task/routine | 先讀程式與依賴；混合/不可回復即不選，不本輪拆 |
| W4 受控逐Bot操作（退路候選） | 保留全部形色目標，但不宣稱即時自動全套 | 各域具權操作者、合法操作入口與讀回仍U | 每步留前像/receipt；未知就未套用，不越權補救 |

平台不支持或無存取時，原命令可以留下desired與限制，交原具權者以既有合法介面人工處理；若人工也無合法入口就保持BLOCKED/UNKNOWN，不能宣稱已切換。不得為省Token取消WorkMode、改專色、借公司權限或假稱平台已支援。六欄平台能力、降級及待驗條件統一見[平台依賴](../runtime/grok/platform-dependencies.json)。


## 按需平台能力

必要能力、既有證據、未驗事項、主候選、降級與驗收集中在[38項平台待驗清冊](../runtime/grok/platform-dependencies.json)。這是遷移與能力驗收前置，不是日常接單Gate；沒有Grok Runtime PASS。具體操作仍需原具權角色與該筆有效授權。

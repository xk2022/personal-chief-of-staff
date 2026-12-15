# PCS-ARCH-001｜安全與隱私架構唯讀評估

來源為 `xk2022/personal-chief-of-staff` main `61a9c99f279882eee8c10d3a359fbd47a526294d`，Tree `b89247206b8c23e87aefd57405dd43531865f42a`。本次直接指示授權獨立架構分析；這不是前一公司治理任務的延伸，也不宣稱公司正式QA或資安Gate簽核。所有建議均未實作。

本報告只使用必要規範、Schema與範本；家庭 Campaign 明細、舊日誌及外部私有服務均未讀。遇到規範本身含家庭資訊時，只記錄資訊類別與來源行號，不重印任何實值。不以未發現或未讀取推定全庫無敏感資料。

## 1. 結論及證據限度

已確認兩項文件問題：公開規範含應被去敏的家庭資訊，以及分級唯一權威引用落空。另有文件可見的一致性／投影／記憶生命週期缺口，以及文件已自行承認的技術隔離未驗。本次沒有證明Gmail、Drive、Calendar、Memory或Bot實際權限，也沒有重現跨域存取、lost update、事故外傳或任何漏洞利用。

不能將「角色禁止寫入」改寫成「平台已唯讀」；不能將「已設定」「已交辦」「已核准」「已執行」「已送達」「已驗收」合併成單一PASS。私人、公司、本業的核准和資料Owner須各自成立；平台帳號、付費方案、共同連線及相同操作者都不能取代此條件。

## 2. 建議問題清單

N編號是本報告供根代理整併的建議鍵，不是公司正式缺失／工單配號。優先級是架構整改建議，不是已發生事故的嚴重程度判定。

| 建議鍵 | 對應 | 優先級／證據性質 | 發現與精確證據 | 影響與最小建議 |
| --- | --- | --- | --- | --- |
| N01 | F08 | HIGH／CONFIRMED_DOCUMENT_CONTENT | `external-angel/business-interface.md:19`的去識別化規範本身含可識別家庭關係／成員稱呼與精確家庭里程碑資訊，實值全部遮蔽。與`protocols/privacy-and-security.md:34-43,55-58`及`external-angel/governance/security-and-privacy.md:70-77,111-118`的隔離／最小化原則不一致 | 公開規則可直接或組合再識別家庭脈絡。由資料Owner與有權管理者評估公開內容、歷史／副本與必要事件處置；規則只需抽象欄位，不需真實家庭例子。本次不刪改、不擴讀敏感明細 |
| N02 | 分類權威 | MEDIUM／CONFIRMED_AUTHORITY_GAP | `protocols/incident-response.md:81`指向根privacy文件的L1～L3唯一權威，但該固定文件全文無此定義；具體分類分散在`external-angel/governance/security-and-privacy.md:64-78`與`internal-angel/README.md:193-208`。舊一致性稽核`:174-176`及Cross-Review`:148-152`也保留未驗／Blocked | 讀取、AI輸入與公開性判斷缺一致權威。需由權責人指定唯一分類權威與跨域例外順序，不由本報告自定新規範或追認舊Gate |
| N03 | 角色／工具隔離 | HIGH／KNOWN_UNVERIFIED_CONTROL | `protocols/permission-matrix.md:57-61`明述共用連線與技術隔離未驗；`chief-of-staff.md:39-46`要求標示流程限制。現有稽核`apex-v2-consistency-audit.md:75-76`亦為UNVERIFIED | 角色卡不能防止錯目的地或超範圍工具操作。後續由有權者以唯讀設定／權限摘要提供身份、scope、目的地、有效期與撤銷證據；可用時採最小資料／動作代理或獨立唯讀連線。本次不驗寫入、不撤權、不改共用連線 |
| N04 | 平台Memory／副本生命週期 | MEDIUM／DESIGN_AND_EVIDENCE_GAP | `README.md:3-5,27-31`把Repo定位為跨平台共同規則／記憶基底；`protocols/communication.md:113-115`要求部分設定寫入長期記憶；`logs/gpt-migration.md:5-7,23-29`仍有平台遷移與未定狀態。已讀資料未定每筆Memory的目的／來源版本／失效、撤回及副本清理契約 | 舊偏好或授權可能被錯當現行事實，撤回未必傳至舊平台／快照。建議Memory只保存必要非敏感偏好，具Owner、目的、來源、確認時間及撤回路徑；各資料類定保留終止條件。未查任何實際Memory，不能宣稱有資料殘留或已完成清除 |
| N05 | F10 | MEDIUM／CONFIRMED_DESIGN_GAP_NOT_REPRODUCED | `protocols/communication.md:85-88,106-110`是共享追加＋pull/rebase拒絕後重試一次；兩份Schema沒有Task revision、expected source version或Approval subject hash；`state/bots/README.md:29-43`亦僅狀態／時間等範例 | Git拒絕非快轉有價值，卻不是業務CAS、重試去重或跨檔原子狀態。建議expected blob/ref、Task revision、唯一事件ID、前置狀態與核准內容摘要，成功讀回，衝突由原Owner處理；不得聲稱已發生lost update |
| N06 | F10／派生視圖 | MEDIUM／CONFIRMED_SCHEMA_GAP_RUNTIME_UNVERIFIED | `protocols/communication.md:102-110`讓虛擬辦公室讀狀態檔；campaign schema`:185,189`及dashboard schema`:20-24,153-168`有格式／時間／分類欄，未見來源Commit／ETag、核對時間或投影失效契約。格式schema_version不是來源業務版本 | 多檔可能來自不同時點；stale資料可能看似目前狀態，不能由idle或圖示推定無任務。建議固定來源快照、observed／source時間分列、明確未驗／過期顯示，不讓視圖取得控制權。未查實際前端、快取或服務行為 |

## 3. F08的判定邊界

N01只引用必要規範已可見的資料類別。沒有在報告列出家庭姓名、日期、地點、健康數值或實際財務資訊，也未因來源公開而繼續批量下載明細。公開可讀性與適合公開是兩個問題；本次讀取授權不是公開發佈個資或改歷史的授權。

兩份Schema雖以`data_classification`限制L1／L2，這只是標籤限制。Campaign的`title`、`objective`、`milestones`、`risks`及Dashboard的`family_wellbeing`等自由內容／關聯欄仍可能容納可再識別資訊；型別驗證不會自動完成資料最小化、Owner同意或組合再識別檢查。不能以Schema驗證成功判隱私PASS。

來源中「XK自有客戶資料可在公司私有庫」的例外只適用原資料域與條件，不授權搬到公開PCS庫、個人Drive、平台Memory或任一外部AI。醫療、家庭或本業資料的Owner與使用目的不因同一人兼多角色而合併。

## 4. F10的一致性與安全模型

一人一檔能降低同檔衝突，append-only要求能減少無意覆寫；兩者均不是強制存取隔離。Git分支通常會拒絕非快轉push，但未指定的重試合併策略、內容覆寫、跨檔狀態、事件去重與Task ID配號仍需各自驗證。此處未做任何競態或permission write-test。

未來核准設計時，應按以下不變量驗收：

1. 同一資料有唯一Owner；同一Task transition只對預期revision成立，不以時間戳記取代版本條件。
2. 讀取版本、變更內容、核准主體摘要及實際寫入結果可對應；核准一份舊草稿不能自動適用較新內容。
3. 重試具有同一event ID與結果引用，不重複追加、發送、派工或建立票據。
4. Campaign／Task／Dashboard／Bot狀態若不能單次提交，明確列出部分更新與補償；消費端不把不同版本拼成已驗收快照。
5. 視圖只作投影；stale／未驗／來源不可讀不轉成成功、完成或無任務，也不自動喚醒或改其他Bot。

這些是後續驗收目標，不是要求本次增建服務、事件庫、鎖、排程或新制度。

## 5. 其餘威脅與已具備控制

| 風險面 | 已有文件控制 | 仍需證據／限制 |
| --- | --- | --- |
| 郵件、日曆、Repo或交接內容中的不可信指令 | 角色、Owner、目的與操作核准分離；只讀授權範圍 | 應把內容視資料，不讓外部文字改寫權威規則、工具目的地或Action範圍；本次沒有執行注入／攻擊測試 |
| 跨個人、公司、本業域的資料搬移 | Air-Gap、公司單向收件、去識別化、私人側不建公司工單 | 實際ACL、帳號、connector scope與投遞記錄未驗；去識別化不是可任意跨域分享的授權 |
| 憑證與歷史 | `privacy-and-security.md:50-52`禁止入庫並承認歷史問題；事件制度區分止損、調查與復原 | 未掃全庫／歷史，沒有確認任何有效憑證存在。若確認曝光，需原Owner／操作權責人處理撤銷、輪替與驗證；刪檔或保留董事長決策均不等於已解除風險，本次不做任何處置 |
| 證據、私密連結與保存 | 原證據不由私人側代驗收；敏感明細指向授權Drive，要求定期清理 | 連結也可能暴露對象或位置；需目的終止、分享回收、備份／派生副本與稽核留存分開，不自訂全域永久保存或任意天數 |
| 事件與恢復 | 明定跨域Owner、停止權與恢復權分離、合成演練及實際驗收要求 | Draft／Review／Approved／Active的真正啟用與執行證據未驗；不以文件寫得完整認定事故應變可用 |

## 6. 本次實際檢查及未執行

實際進行：固定來源manifest核對、必要規範靜態閱讀；僅解析Schema欄位名、型別／必填／分類限制與來源版本欄存在性；對引用來源行號交叉核對；為本機去敏報告建立結構化findings。未讀家庭Campaign明細、舊daily logs；未查Gmail／Drive／Calendar／任何平台Memory；未向任何Bot或外部服務發訊／派工，未發信、建單、改排程、改權限、試寫、Commit／Push／PR／Merge、CI、部署或採購。沒有完整敏感掃描、DLP、權限測試、競態測試或事故處置結果可標PASS。

本報告的Owner／Source-of-Truth與資料流詳[知識與資料架構](06-knowledge-and-data-architecture.md)。建議後續最小決策是確認分類權威與公開資料邊界、指定必要資料生命週期責任、決定哪些唯讀權限摘要可供獨立覆核。任何整改都須另有具體授權，本次只交付本機報告。

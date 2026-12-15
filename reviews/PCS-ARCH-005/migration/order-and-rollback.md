# 遷移順序與回復｜尚未執行

狀態：候選文件可審閱；**RUNTIME_VALIDATION_DEFERRED／IMPLEMENTATION_NOT_AUTHORIZED**。本輪僅本機文件與scratch Patch QA，NT0，安裝0、003-G/CT執行0。以下各階段是未來候選，沒有任何正式Repo、Bot、Prompt、Memory、排程、Profile、權限、連線或部署變更授權。

所有動作逐次遵守[PRE01–08](../evidence/install-prerequisites.json#/common_before_each_operation)：quota/identity/scope、原具權Owner受控安全前像、docs一致、精確操作授權、無隱含Memory/通知副作用、drift guard。這些是本遷移與能力驗收前置，不增加日常接單Gate。

## 有序階段

| 階段 | 可審閱結果與後續條件 | 受影響部分停止條件 |
|---|---|---|
| M00 本機候選與安全審閱 | 固定[baseline](../evidence/fixed-baseline.json)與[prior provenance](../evidence/prior-assets.json)，檢完整candidate tree/連結/唯一authority/Prompt A-B-C/角色與資料邊界；實際metadata/hash由最終manifest固定 | 版本/路徑/authority/隱私影響不一致先修候選，不改formal來源 |
| M01 原生安全唯讀能力 | 後續另有有效授權，先003-G原窗口可見工具/宿主/scope/副作用metadata，再依原scope/限額兩個公司來源查詢；保R trace與版本時間 | 安全read/identity/quota不明，自動Memory寫入、通知或無trace即停相關項；C非R |
| M02 原Owner盤點與受控前像 | 由各域Owner核17S→live registry/實際Prompt與工具/形色/Memory/Task/routine/cursor/in-flight/原窗口，保最小受控hash/版本，不把秘密納包 | 17S不等於17live；4unmapped只role/skill prepared；公司/外部Owner未核即不碰 |
| M03 適用能力樣本 | 依[38依賴映射](../evidence/install-prerequisites.json#/dependency_validation_map)選當次適用CT01–08及額外Task/Memory/Routine/Office驗證；每樣本另核精確預算/清理/回復 | 不將全部deps強套每Bot；CT不替公司收件、完整Task/CAS、Memory、cutover或Prompt安裝背書 |
| M04 文件/Prompt候選最終對照 | 核候選版本與實際宿主、A/B/C選項、原Owner配置/前像；個人化設定只放既有受控層，敏感原值留Data Owner | 外載能力不明用候選C人工具權退路，不能聲稱全mode已支援；8公司/2外部不由私人改Prompt |
| M05 正式文件變更待獨立核准 | 原Repo Owner指定精確路徑、版本、隱私處置與回復方式，處理baseline drift；本包不執行或提交 | RootPatch固定舊SHA與新內容；不能套新分支來覆後續變更，不恢復敏感原值到公開Repo |
| M06 精確私人安裝待獨立核准 | 僅對已核live target按[17×11計畫](../installation/bot-plans.json)點名執行；先小樣本並留逐欄receipt/讀回，沿原窗口一次整合 | Prompt、Memory、排程、權限、Profile各自授權；不得由候選推導grant，不建立4unmapped Bot |
| M07 WorkMode與既有服務保護 | Alfred統一入口、分域具權者；CT07最多2私人樣本，公司另核；CT08只fixture。只核准color，WORK gray/OFF核准專色、shape固定；routine按自然歷史分軸核 | shape/task/能力/Memory/paused/in-flight/通知/權限/來源窗口變動即停受影響項；未知不補cron/不喚醒全體 |
| M08 純Office最小退出待獨立核准 | Owner定位handler/deploy/webhook/readers，區分純呈現與混合依賴，證獨立WorkMode與真服務保留後，另列精確純UI清單 | handler/deploy/readers任一未定位或consumer相容未知，停止受影響階段；id3d routine不可當Bot或整筆停用 |
| M09 原窗口驗收與持續性 | 按該次實際scope查逐target receipt/readback、原Task/主控板/Campaign/Home Assistant/排程/history與較新合法事件 | 未觀測未來自然執行不得預先PASS，不能以本機QA宣稱runtime/持續可靠性通過 |

M05文件批准不自動批准M06安裝；M03 CT批准不自動批准M05–08，特別不含公司工單/派工/部署、改Memory、排程cutover、服務停用或公開歷史處理。若只部分能力驗證可用，保留完整需求並如實標BLOCKED/UNKNOWN，不擴權補足。

## RootPatch與本機QA邊界

RootPatch是forward-only **Git binary literal**：包含新去敏化候選內容與舊blob SHA，不包含removed私值、舊payload或reverse段。固定基準為commit `61a9c99f279882eee8c10d3a359fbd47a526294d`、tree `b89247206b8c23e87aefd57405dd43531865f42a`。它是候選變更可檢查證據，不是可直接執行的遷移授權。

本輪只由root在`/tmp`獨立source副本檢`git apply --check`、實際`git apply`並比對完整candidate path-set/bytes/hash；不套target、不commit/push/PR、不保留含原私值source副本於交付包。重套應被拒絕。不能對此Patch使用`git apply -R`當回復：舊payload刻意不提供。Patch QA通過只證本機固定來源與新候選一致，不證live consumers、外部autoload、部署或Grok runtime可用。

root的[Patch本機驗證紀錄](../evidence/patch-validation.json)應區分forward-apply、候選hash drift拒絕負例與固定原source重建73paths／移除僅scratch新增檔的回復rehearsal，逐項核SHA；不使用`-R`、不作用target、私有原body不打包。這只驗Repo文件可重建，不是Bot/Memory/通知/排程回滾實測。尚未生成或未通過的檢查不得在此預稱PASS。

## 逐路徑/欄位回復候選

回復同樣是需原具權Owner與該筆精確授權的操作，不是自動補救。任何回復先核最新revision/hash/事件與mode sequence，對照當次postimage及受控preimage；若已有合法新事件、更新Prompt/設定、在途操作或來源漂移，停止並由原Owner協調保留/重套範圍，不用整庫或整帳號舊快照覆蓋。

| 對象 | 合法來源與精確回復範圍 | 保護與限制 |
|---|---|---|
| 文件/新候選檔 | 原核immutable版本或Owner受控preimage，逐已核路徑恢復必要非敏感內容；新增檔只在無新引用/依賴且Owner核准後處理 | 保歷史與新事件；舊SHA不等於可公開舊值，removed敏感原值留受控層，不用reverse Patch或reset整庫 |
| 私人Prompt/工具設定 | 安裝前原Owner受控原Prompt/設定版本＋本次精確欄位postimage，先核revision/drift | 不從候選/去敏化snapshot重造原Prompt，不順帶改Memory/帳號scope/工具grant |
| 公司/外部配置 | 原公司或外部Owner自有受控前像/原核准版本，由其具權操作者處理 | 本私人計畫無重寫Prompt或回灌公司配置權；保持原獨立QA/工程/部署/核准/客戶責任 |
| WorkMode color | 原核准F專色/有效版本＋當次授權/逐target receipt；先reconcile在途結果，依最新意圖修正已核欄位 | shape不寫；OFF不以gray或任意當前色當原色；只重試已確認失敗、最新意圖且仍具權項，不盲改UNKNOWN |
| Routine/trigger/binding | 原Owner核實live配置版本、timezone、paused/enabled、cursor、in-flight與Task refs，限定已核變更部分 | 不自動resume paused、不重送到期/已完成occurrence、不新建排程補洞、不重放在途事件；舊新雙活未知先停受影響cutover |
| Memory/敏感原資料 | 原Data Owner合法受控來源，只有獨立精確授權才處理必要欄位 | 不搬全Memory、完整聊天、健康/家庭/財務/日期原值進公開包；不以回復重新公開私值 |
| Office component/binding | 已定位實際handler/deploy/readers與原核准component/version，由原service owner回復精確scope | 未定位不能宣稱可回復/安全停服；不影響真Task/routine、主控板、Campaign、Home Assistant或歷史 |

已消耗Token、已送訊息或已被第三方讀取內容不能假稱可撤回。清理只限已核隔離fixture，保audit，不刪正式歷史。前像缺失或疑似drift時維持原狀/BLOCKED並交原Owner，不擅自挑舊版本、不借帳號或換原窗口補救。

## 資料與安全待核

採[三層保存方案](../evidence/security-storage-plan.json)：公開generic治理、受控個人化設定、原Owner敏感原資料。候選同路徑/ID/結構保留與byte改動分開記錄；redacted snapshot/routine label不是live配置。精確日期、原值及原配置只從Owner live/受控前像查，不將placeholder匯入。

F08原文缺失保持NOT_VERIFIED，PCS2-SEC-01保持OPEN_DATA_OWNER_REVIEW，兩者不合併。本輪不改Repo visibility/history/ACL/secret/服務，不宣稱原公庫或外部copy/cache已清除。原002–004只作封存provenance；本包必要規格均可由[candidate-tree](../candidate-tree/README.md)及包內文件取得，不依賴外工作區local路徑。

完成本機交付後停止，Next：**WAITING_FOR_RUNTIME_VALIDATION_AND_MIGRATION_APPROVAL**。

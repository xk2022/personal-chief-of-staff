# Routine Core｜主動服務與排程保護

規格版：PCS-V3-005-candidate-0.1。R規則在本檔為唯一候選權威；模型與Prompt為投影。候選未生效、未安裝。Runtime：RUNTIME_VALIDATION_DEFERRED；Implementation：IMPLEMENTATION_NOT_AUTHORIZED。總原則與成熟度見[Constitution](../README.md#candidate-status)。

<a id="R01"></a>

## R01｜服務目錄、唯一排程主責及最小持久化

每個 `logical_service_key` 表示一個資料域內的用途＋受眾＋交付物，恆有一個 `owner_role`；`human_owner_ref` 是授權/升級的人類權責，並非第二個執行Owner。平台 routine ID、執行Bot與帳號binding是實作，不自動成為主責或新的授權。不同治理體系不合併成中央排程；公司排程由公司具權角色管理。

| 服務類 | 觸發與來源 | 主責與交付 | 既有/候選界線 |
|---|---|---|---|
| 每日 DAILY | 原daily規則/時區；按需讀獲准增量 | 原用途Owner；約定簡報或專業交付 | 指向既有配置，不為本規格補建每天任務 |
| 每週 WEEKLY | 原週別/時刻/時區；原任務與分類來源 | 各專業Owner；週方案/摘要 | 健康08/09不選，不改GPT或Grok |
| 每月 MONTHLY | 只有既有月服務授權成立才有binding | 原用途Owner；月份coverage與摘要 | 本輪未識別月度binding，僅型別，不新增月排程 |
| 單次 ONE_OFF | 原到期時刻、事件、完成/取消權責紀錄 | 原提醒Owner；同目的地一次提醒 | 缺時刻/已過期不自行補建、重啟或重送 |
| 事件 EVENT | 已核准event/command及來源水位 | 原用途Owner；事件對應成果 | 不用新定時輪詢替代事件；WorkMode依W01–W03 |
| 持續專案 PROJECT_FOLLOWUP | 原單重要決策、卡住交接、交付/驗收，或原已核准routine | 原成果Owner；目前狀態/決策/下一步及主責/證據 | 不為每次觀察新開單，不建公司私人平行單，不另設sync cron |

完整六類服務定義與13S/9前輪C逐筆去敏化基準在[服務目錄](models/routine-service-catalog.json)。未知用途標 `UNRESOLVED`，不依ID猜業務；未知live state標 `UNKNOWN`，未看見不等於Missing/Disabled。`id=3d`為混合Office/WorkMode事件routine，不是Bot。

只在服務設定/重要狀態異動與例外時回寫獲准原紀錄。每次run的既有平台歷史可引用，不強制新建表單、日報、看板或Task ID。一般詢問與小步驟依Task核心，不另建Routine。

### 候選資料契約（B）

| 欄位組 | 型別/必填 | 定義、來源、責任與缺值行為 |
|---|---|---|
| `contract_version/logical_service_key/routine_ref/system_id/service_class/purpose` | 版本/用途/system/class必填；平台ref可null | 原服務定義與Data Owner；來源不明先UNRESOLVED，不創造新ID替代原排程 |
| `owner_role/human_owner_ref/authorization_refs/authorized_actions` | 必填，授權可明確空集合 | 原權責紀錄；空授權不允許新增副作用，owner不能自授操作權 |
| `source_refs/source_watermarks` | 必填可空 | Knowledge Core的獲准來源與增量水位；未讀完保留coverage UNKNOWN，不假報無新訊 |
| `destination_ref/notification_policy_ref/quiet_policy_ref` | 必填可null | 原核准受眾/原窗口/quiet；未知不自行選對話或安靜時間 |
| `configuration` | 必填object | desired/observed分開，snapshot單列；帶版本、時區、讀回時間，未知值為UNKNOWN/null |
| `occurrence` | 必填object | key、scheduled_for/event_id、triggered_at與trigger receipt；未觀察不填假時間 |
| `execution` | 必填object | status、start/end、coverage、content、output/version、receipt/error；詳R02 |
| `delivery` | 必填object | required、status、目的地、delivery key、attempt time、receipt、supersedes/error；詳R02/R03 |
| `retry/budget/control` | 必填object，未核限值null | 重試上限/已用/退避/deadline、讀取與Token預算、停恢授權/遷移ref；無授權不自動重試/停啟 |
| `runtime_verification` | 必填 | 實際平台證據才可變更；本輪NOT_VERIFIED，不能由F/S/H或schema通過升級 |

欄位本輪由原服務Owner維護候選定義；將來有效配置由有權平台操作者按原核准變更，讀回觀測由實際觀測者留證。機器模板全部去敏化，沒有實際帳號或授權binding。

<a id="R02"></a>

## R02｜設定、觸發、執行、送達及通知

四個操作軸各留證據，不從任何一軸自動推其他軸：

| 軸 | 合法描述值 | 證據要求/不能推論 |
|---|---|---|
| configuration | ENABLED、PAUSED、DISABLED、UNKNOWN | C讀回才是當前observed；S.enabled只是快照。desired pause不等於已暫停 |
| trigger | NOT_DUE、TRIGGERED、MISSED、UNKNOWN | scheduled slot/event＋實際trigger receipt；時間到不等於已觸發，無事件不能猜MISSED |
| execution | NOT_STARTED、RUNNING、SUCCEEDED、FAILED、UNKNOWN | 本次start/end、coverage、輸出與receipt/error。建立run不是執行完成 |
| delivery | NOT_REQUIRED、DEFERRED、DELIVERED、FAILED、UNKNOWN | 應通知時才送；原目的地與receipt。execution成功不是DELIVERED；DELIVERED也不證人已讀 |
| content（補充） | NEW_INFORMATION、NO_NEW_INFORMATION、UNKNOWN | 完成核准範圍來源檢查才判無新訊；讀取失敗不能冒稱無新訊 |

`NO_NEW_INFORMATION`只在原服務政策允許不通知時配`NOT_REQUIRED`；若原約定要求每次出簡報/回報平安，仍依該有效契約，不能由成本優化單方取消。quiet僅影響原核准通知時機，不改工作能力或task/routine ownership，不等同WorkMode。正常任務進度僅留原紀錄；需要決策或承諾時間可能失守才由原窗口提前通知。已核准的例行主動服務另按其明確用途及受眾交付，不藉此追加無關進度通知。

成功但送達失敗時保留執行成功/原輸出，只查或重試授權的送達部分；不得重新分析並送第二份不同結果。原對話不可達標delivery FAILED/UNKNOWN，留原紀錄，不改送信箱、其他聊天或公司帳號。缺資料、拒絕存取、工具不支援、超額、結果未知分開列錯誤，不拿UNKNOWN當成功/失敗/無新訊。

<a id="R03"></a>

## R03｜去重、重試、停恢、遷移與成本

**去重鍵。** `occurrence_key`＝system＋logical_service_key＋設定版本＋排定時槽或原event ID；所有attempt共用。`delivery_key`＝occurrence＋output version＋原核准目的地。多平台同用途先對purpose/recipient/owner/timezone/occurrence及已有receipt，不能僅相近時刻就宣告重複。尚無技術鎖時為流程去重、互斥未驗，不宣稱exactly-once；先查原紀錄，不再喚醒另一Bot試探。

**重試。** 只有仍在scope、具既有重試授權、未超最大attempt/時限/額度，且副作用可核對時才可重試。`max_attempts=null`表示未定，不是無限；timeout或無receipt先reconcile原run/目的地，不能盲重送。已成功目標不重做。新版本修正要留supersedes與證據，再依原窗口/授權傳達，不用舊去重key吞掉有效更正。

**暫停/恢復。** 原Routine具權操作者依有效授權保存設定前像、版本、最後occurrence/cursor與在途run；pause回執只證不再新觸發，不保證在途已取消。恢復前查原授權、期間已完成成果、在途結果與目的地；不自動補發停用期間所有提醒，不新建另一ID。任一步權限/回執不明則不做新停啟，保留現有設定；本規格不是操作授權。

**遷移。** 候選證據順序：inventory→有權者依原scope核准→新端prepared-disabled→舊端禁新觸發回執＋在途reconcile→新端啟用回執→首筆run/delivery對照。新舊同用途不可雙active；無法原子切換就承認核准空窗，不以不中斷為由雙啟。舊端未知時新端不啟；失敗回復也先核新端副作用/在途，不整庫覆蓋或把已送達再送。這些是將來變更的必要證據，不是日常接單Gate；公司平台由公司具權角色分別操作。

**成本。** 最小增量檢索、共享已獲准來源版本、一次生成可重用輸出、避免成功項重試；不以全量Memory/Repo搬運節省查詢。預算/用量不可見用null與已標範圍的calls/字元/latency代理值，不虛構Token節省。額度不足先checkpoint於獲准原紀錄，未給停排程權就不擅自pause；交原owner處理，不新增付費資源或定時喚醒。必要主動服務、資料邊界、WorkMode與公司獨立QA不因成本取消。


## 按需平台能力

必要能力、既有證據、未驗事項、主候選、降級與驗收集中在[38項平台待驗清冊](../runtime/grok/platform-dependencies.json)。這是遷移與能力驗收前置，不是日常接單Gate；沒有Grok Runtime PASS。具體操作仍需原具權角色與該筆有效授權。

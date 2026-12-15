# PCS-ARCH-001｜07 平台能力、帳號權限與執行證據矩陣

本報告僅作架構判讀，**沒有查詢私人 Gmail、Calendar 或 Drive；沒有呼叫真實 Bot、寄信、改排程、試寫、改權限或操作外部設定**。所用依據為固定 PCS 文件、快照欄位，以及當前分析工作階段的工具宣告中繼資料。當前分析助理的 connector／內部子代理工具，不能當成 Alfred、SEREN、APEX 或任何 Grok Bot 的帳號與能力證據。

固定基準：PCS `main@61a9c99f279882eee8c10d3a359fbd47a526294d`／Tree `b89247206b8c23e87aefd57405dd43531865f42a`。工具中繼資料檢視時間：2026-12-14 15:33:35 UTC；它是本分析工作階段的未版本化 API 宣告，並非各平台帳號權限輸出。

## 1. 四個必須分開回答的問題

| 維度 | 要回答的問題 | 可以使用的證據 | 不能代替它的內容 |
| --- | --- | --- | --- |
| ① 規範允許（Normative Allowed） | 哪個角色，在何種目的／範圍／核准下可以做？ | 已生效權限矩陣、當次明確指示、原任務範圍 | API 按鈕、主管身分、共用連線可寫 |
| ② 平台具備（Platform Can） | 此平台／adapter 是否真的提供該操作及語意？ | 官方操作文件、具版本能力宣告、provider API metadata、後續獲准唯讀設定摘要 | Markdown 指令、轉交模板、他平台類似功能、內部分析子代理成功 |
| ③ 此帳號／Bot 有權（Current Binding） | 哪個 platform/account/Bot/credential binding 可以對哪個目的地執行？ | 經授權、去敏化的登入身分／scope／ACL／Bot binding 摘要 | 文件中寫帳號別名、已看到工具、別的 Bot 曾成功 |
| ④ 已執行且有效（Execution Evidence） | 固定版本／當次範圍是否完成，結果是否符合要求？ | 原始 run ID、來源 Bot／Owner、Task ID、核准、輸入輸出／對話位置、結果／驗收證據 | 快照 enabled、status_note、last_run 自述、已交辦、無通知 |

來源：permission matrix `:3–11,38–61`、Alfred `:28–47`、task lifecycle `:80–86`。本次任務本身為 READ_ONLY／PLAN_ONLY，所以即使①歷史制度允許某操作，這輪仍不執行該操作。

## 2. 平台／環境總矩陣

| 平台／環境 | ① PCS 規範允許 | ② 已查得的平台能力 | ③ 當前帳號／Bot 權限 | ④ 本次與既有執行證據 | 結論 |
| --- | --- | --- | --- | --- | --- |
| Grok／文件稱 Grok Bot 執行環境 | 角色依 PCS 共用權限；排程只限既有授權自己的範圍；不得越權跨 Bot | PCS 記載 profile／排程／gpt-relay 使用方式，但沒有 provider API schema／能力匯出；本分析無 Grok 管理介面 | **NOT_VERIFIED**；數字 Bot id／slug 不含平台帳號、scope 或目的地權限 | 17 JSON 的狀態與 13 routines 是文件快照；未向 Grok 讀回。`last_run` 僅自述；不當 live 實證 | `DOCUMENTED_ONLY`；不可宣稱跨 Bot 派工、原對話回覆、技術隔離或全部排程已可運作 |
| ChatGPT（含本分析工作階段） | `GPT:` 交接按原範圍；工具換平台不移轉權限。資料域與外發核准保留 | 本工作階段宣告 Gmail／Calendar／Drive／GitHub／Automations 等 connector 操作；僅證明工具目錄可見，未實際呼叫或驗證 | **NOT_VERIFIED_FOR_PCS_BOTS**；未查個人 profile、OAuth scope 或 ACL；不推定 alias 已對應登入帳號 | 本次只讀本機 PCS 快照與中繼資料；不是實際 PCS Bot 任務執行 | `DECLARED_METADATA_ONLY`；不能說 17 個 Bot 獲得相同 connector |
| Codex／Cloud／CLI | 文件描述交接載體；PCS-ARCH-001 當次僅允本機分析，不准新工程、CI 或真實 Bot 操作 | 本分析確有本機檔案讀取及受限報告寫入工具；未驗證 gpt-relay 在 Grok／Box 上的可執行 adapter | 本機報告工作區範圍可見；公司／私人帳號／Bot credentials **未查** | 本機兩份報告與去敏 findings 是實際分析產物；不代表 PCS 跨 Bot 派工實測 | `LOCAL_ANALYSIS_ONLY`；內部協作工具不等於外部 Bot 平台功能 |
| Claude | README 列跨平台規則可重用，不因此新增角色權限 | 此固定 PCS Tree 未提供 Claude adapter／Bot API／帳號設定；本工作階段未接該平台 | **NOT_VERIFIED** | **NOT_RUN**；無角色承載或執行證據 | 不宣稱支援或不支援；待未來必要且獲准的能力核對 |
| Gemini | 文件允無登入通用查詢，仍禁止本業機密或未核准資料傳遞 | PCS 只有查詢途徑描述，無 Gemini Bot／排程／原 thread 回覆 adapter 證據 | **NOT_VERIFIED**；未啟瀏覽器／切換帳號 | **NOT_RUN** | 通用查詢描述不等於可接手 PCS Bot、共享記憶或原對話回覆 |
| 3D 虛擬辦公室／頁面 Webhook | 可作已授權狀態入口；不新增修改他人 Bot 或公司系統權限 | communication `:100–111` 描述單點讀快照，chief snapshot 記載 Webhook；本 PCS Tree 無可執行前後端、端點契約或驗證資料 | **NOT_VERIFIED**；無 endpoint／service-account scope／讀寫路徑 binding | **NOT_RUN**；本次未操作頁面或 Webhook | `DESIGN_OR_SELF_REPORTED`；不能把展示區分組當真實指揮或授權隔離 |

README `:3–9` 的「可跨平台」應理解為守則／交接內容的可攜性。**規則可攜、記憶可存取、工具可呼叫、帳號有權、實際完成** 是不同層次。

## 3. 常用操作四維矩陣

下表中的「工具宣告」只引用本分析工作階段可見 metadata，不是對 PCS Bot 的執行授權或測試結果。

| 操作 | ① 規範允許／本次限制 | ② 平台能力證據 | ③ 個別帳號／Bot 權限 | ④ 執行證據／缺口 |
| --- | --- | --- | --- | --- |
| 讀私人郵件以整理摘要 | 限獲准角色／來源與最小必要；本次禁止讀 live 私信 | metadata 宣告 `gmail_search_emails`、`read_email`、`batch_read_email` | 未查 profile／mail scope／角色 binding，**NOT_VERIFIED** | 本次 **NOT_RUN**；既有簡報紀錄只能證文件聲稱交付，不證讀哪些帳號或信件 |
| 建 Gmail 草稿 | 可以準備可審閱內容；在 Gmail 建 draft 已是外部寫入，本次不做 | metadata 宣告 `gmail_create_draft` | **NOT_VERIFIED** | **NOT_RUN**；本機文字草稿與 Gmail draft 不混稱 |
| 對外寄信／轉寄 | 先明確核准，再由有操作權者執行；本次禁止 | metadata 宣告 `gmail_send_email`／`send_draft`／`forward_emails` | **NOT_VERIFIED**；看得到 send 工具不等於獲准 | **NOT_RUN**；禁止用試寄確認權限 |
| 讀 Calendar／判衝突 | 限獲准來源；本次不讀 live 行程 | metadata 宣告 `google_calendar_search_events`／`get_availability` | **NOT_VERIFIED**；calendar_id、權限及帳號未查 | **NOT_RUN**；「有排程職責」不是 Calendar 已有讀權 |
| 新增／改他人 Calendar 行程 | 原核准及角色／操作權；不自行變更他人承諾；本次禁止 | metadata 宣告 create/update/delete event；成功只表示寫入，非通知送達 | **NOT_VERIFIED** | **NOT_RUN**；不得建測試事件或通知來試權限 |
| 讀 Drive 文件／分享設定 | 來源／目的授權分開；本次不查私人內容 | metadata 宣告 `google_drive_fetch`／`get_file_metadata`／`search` | **NOT_VERIFIED**；文件 ACL／帳號 alias 未查 | **NOT_RUN**；本機來源快照不代替 Drive ACL |
| 分享／修改 Drive 文件 | 僅具寫入及轉交授權者；本次禁止 | metadata 宣告 update/share 與權限相關操作 | **NOT_VERIFIED** | **NOT_RUN**；不得先建檔或分享來確認可否寫入 |
| 讀 GitHub 規範／公司狀態 | 可在原角色及已授權來源查狀態；私人不代公司驗收 | 本次有來源 manifest／固定 Git blob 檔；當前工具也宣告 GitHub fetch | PCS 原 Bot 的 repo token／repo選擇／scope **未查**；公開可讀不證私有公司寫權 | 本報告只核固定檔與行號；公司 live 狀態、原任務核准或部署未另查 |
| 公司建單／寫分支／Merge／部署 | 不屬私人幕僚通用權限；個別改派仍需公司角色及程序；本次禁止 | connector 一般可能有 mutation，不表示 PCS 私人 Bot 可接管 | **NOT_VERIFIED**，且本次明確不授權 | **NOT_RUN**；既有共享憑證能力不能當公司操作核准 |
| 查／改自己的 Automation | 限既有授權自己的設定，不新增遷移或代改他人；本次全部不改 | metadata 宣告 `automations_peek/create/update/run_now`，實際平台及 task owner binding 未查 | **NOT_VERIFIED**；Grok snapshot id 不可直接當 ChatGPT automation id | 本次沒有呼叫 peek／run_now／create／update；13 routines 均僅 Git 快照 |
| 跨 Bot 派工／讀別的上下文 | 規範可在分流權內協調，不授予平台工具權；本次不得真實發訊／dispatch | PCS 沒 provider-specific dispatch API／capability export；本工作階段內部協作不算此證據 | **NOT_VERIFIED** | **NOT_RUN**；無原任務 Task ID↔Bot↔conversation↔receipt 的完整鏈 |
| 將結果寫回原交辦對話 | communication `:63–75` 要求原窗口統一、不得任意改送；本次不對真實 Bot／對話發訊 | 本工作階段未找到可據以確認 Grok 原 thread 寫回的介面證據 | **NOT_VERIFIED**；需要來源對話與可寫目的地綁定，而非只有角色名稱 | **NOT_RUN**；「有交接範本」和另一個對話已有結果，不證原 thread 已回覆 |
| Icon／profile 切換 | 規則有形狀與顏色設定，不新增操作權；本次禁止改平台 | PCS 文內表及 snapshot note 屬規格／回報；無當前 provider profile schema／讀回證據 | **NOT_VERIFIED** | **NOT_RUN**；不能把介面 bug 自述當成目前平台驗證結果 |

## 4. 既有排程／狀態證據可支持到哪裡

固定 17 份 JSON 解析結果：

| 指標 | 固定快照結果 | 不能得出的推論 |
| --- | ---: | --- |
| 快照頂層 `status` | pending_approval 2、idle 15 | 不能說現在 15 個 Bot 都沒有工作；有排程的 Bot 也可能處 idle，兩者不是同一狀態機 |
| `tasks` | 共 6 筆，帶 `id` 者 0 | 不能從標題／本機路徑猜新 Task ID，亦不能把公司任務重編成私人 ID |
| `routines` | 共 13 筆 | 不是 live provider 排程數；未宣稱全已啟用或完成遷移 |
| 文件 `state` | enabled 9、paused 4 | 不是平台當前啟停驗證 |
| 文件 trigger_type | recurring_cron 6、one_off_cron 6、webhook 1 | 不證 provider 接受相同語法、時區與 one-off 語意 |
| `last_run` | 4 筆文字非空、9 筆 null | 非空只證明回報文字存在；null 可能未記錄，不能自動判未執行／失敗 |
| Bot／routine binding | 無獨立平台／帳號／憑證／provider能力欄位 | 不能靠 routine id 字形或名稱去重、遷移、停掉「另一份」排程 |

`logs/briefing-runs.md:5–7` 有一筆去敏交付回報，但缺 provider run ID、來源帳號／Bot binding、Task ID、原 thread correlation。它不是本輪新跑的簡報，也不能驗證全部排程或原對話回覆機制。`logs/gpt-migration.md:5–9,13–20` 明載尚未確認／搬移項；其健康排程時點與 snapshot 所報時點有差異，僅記為歷史來源不一致，不在報告轉載私人日程名稱／時間、不推定哪份是當前 live truth。

## 5. F12：NOT_VERIFIED；可執行方案的研究邊界

**可驗證結論**：原窗口統一回覆／備援規則存在；平台能力與個別帳號／Bot 的 binding 沒有完整證據。**不能直接選擇「平台可自動完成」或「平台不支援」其中一種當事實。**

後續若另獲准技術驗收，應先取得最低必要的去敏 metadata：

1. 執行平台、穩定 Bot ID、Owner、原 Task ID 和原交辦對話參照，避免以名稱匹配。
2. 唯讀能力／scope 摘要，分開標「讀來源」「發給哪個 Bot」「寫哪個對話」「更新哪份任務」；不取 Token 實值。
3. 原窗口／承接方的唯一執行／回覆責任與同一任務接手紀錄，避免雙邊處理。
4. 若將來授權隔離測試，需單獨核准無私人資料的測試對話及可觀測結果；本任務沒有這項授權，也未執行。

在上述證據不足時，採**人工交接包／原窗口彙整**作安全後備，不自行發真實訊息、改排程、重新派工或更動 Bot prompt。無法回原對話時先保存必要交付紀錄，由有權窗口處理；不擅自改送其他會話。

## 6. 來源與證據等級

- [權限與工具操作權（固定 SHA）](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/protocols/permission-matrix.md#L38)：`38–61`，技術隔離明列未驗。
- [角色先於工具／遷移與覆核](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/chief-of-staff.md#L28)：`28–47`。
- [原窗口／備援／通訊 v0.6](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/protocols/communication.md#L61)：`61–81`。
- [狀態快照 v0.8](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/protocols/communication.md#L100)：`100–111`；[17項對照與 JSON 範例](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/state/bots/README.md#L5)：`5–42`。
- [公開 Task 狀態證據分工](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/protocols/task-lifecycle.md#L80)：`80–112`。
- [gpt-relay／公司交接載體](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/external-angel/business-interface.md#L35)：`35–44`；[角色資料域／查詢環境](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/protocols/privacy-and-security.md#L21)：`21–30`。
- [簡報去敏交付索引](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/logs/briefing-runs.md#L5)：`5–7`；只支持回報文字，不作 live 操作證明。
- 工具能力來源：本工作階段 `ALL_TOOLS` 宣告，具體函式見本矩陣；未查第三方服務任何私人帳號。本地分析 tools 的可用性／成功不能推廣到真實 PCS Bot。

所有未驗項都維持 `NOT_VERIFIED`／`NOT_RUN` 或「文件自述」，不製造平台不支援、角色已唯讀、零 token 或實際已送達的結論。本報告不新建權限制度、Prompt、schema、Registry、Automation 或公司政策。

# PCS-ARCH-001｜03 角色、實體 Bot 與權責映射

本報告是 `READ_ONLY / PLAN_ONLY` 架構分析，未修改來源庫、Bot、排程、平台設定或公司任務。結論：**私人幕僚有 11 個邏輯角色（Alfred、SEREN、APEX、八個專業角色），現有 17 份 Bot JSON 是混合範圍的狀態快照，不能解讀成 17 個已驗證可運作的私人實體 Bot。**

基準：`xk2022/personal-chief-of-staff` public `main@61a9c99f279882eee8c10d3a359fbd47a526294d`，Tree `b89247206b8c23e87aefd57405dd43531865f42a`。以下行號均指此固定版本；`manifest.json` 有 73 個來源檔，本機依必要範圍取得 66 個檔案。未取得的家庭 Campaign／歷史日誌明細不構成本報告的功能缺失證據，也不予補讀或重述。

## 1. 七種實體不能混用

| 類型 | 意義與本案例子 | 不可據此推認 |
| --- | --- | --- |
| HumanOwner | 董事長保有最高決策；相關當事人保有自己的決策；公司事項依公司權責 | 人類核准不等於任何 Bot 已有角色或帳號操作權 |
| LogicalRole | Alfred、SEREN、APEX、八個專業角色；角色由正式規則決定責任 | 有角色卡不等於已建立專屬 Bot、取得連線或開啟排程 |
| PhysicalBot | 某平台實際可識別的 Agent/Bot 執行個體 | 名稱、slug、Icon 或狀態檔不等於實體已存在且可呼叫 |
| AIPlatform | Grok、ChatGPT、Claude、Gemini 等執行平台 | 跨平台可讀 Markdown 不等於共享記憶、Bot API 或權限已移植 |
| ExternalOrg | XK SYSTEM、本業組織、外部社團或服務提供者；不屬私人幕僚下屬部門 | 相同董事長、帳號或辦公室展示，不轉移組織的派工與核准權 |
| ToolAdapter | Gmail、Calendar、Drive、GitHub、gpt-relay、瀏覽器或 CLI 介面 | 工具可寫不等於角色獲准寫；轉交協定不等於已有可執行介面 |
| Automation | 某平台帳號／Bot 下的具體排程、Webhook 或單次觸發設定 | JSON 的 enabled／last_run 字串不等於已查得現行平台設定或執行紀錄 |

來源：[S01] `README.md:3–11,17–29`（跨平台原則及指揮鏈）、[S02] `protocols/permission-matrix.md:38–61`（核准、操作權及技術隔離）、[S03] `chief-of-staff.md:28–47`（換平台及來源證據）。

## 2. 私人邏輯角色與現有記錄

以下 HumanOwner 是責任關係，不是新增角色或身分設定。全體實際帳號／OAuth scopes、平台 Bot 存活及其對話能力，**均未在本任務查核**。

| 邏輯角色 | 正式責任／上級 | 唯一角色來源 | 快照 slug | 實體 Bot／承載證據 | 人類保留與停手線 |
| --- | --- | --- | --- | --- | --- |
| 董事長 | 最高決策者；不是 Task 執行 Bot | `protocols/identity.md:7–16,42–46` | 不適用 | 不需創建 Bot；平台帳號未查 | 方向、授權及適用的人類決策 |
| 掌樞 Alfred | 跨翼協調、排序與品質管理；對董事長負責 | `chief-of-staff.md:3–19` | `chief-of-staff`，存在 | `communication.md:129` 記數字 id；只有文件描述，未對平台讀回 | 不接管公司經營；不代改其他角色排程；工具權不擴張治理權 |
| 煦安 SEREN | 白天使治理／跨部門協調；對 Alfred 回報 | `internal-angel/README.md:22–39,100–123` | `internal-angel`，存在 | `communication.md:130` 記數字 id；未對平台讀回 | 不取代專業 Owner，不代替當事人決策 |
| 曜衡 APEX | 黑天使責任歸屬／跨部門協調；對 Alfred 回報 | `external-angel/README.md:3–18` | `external-angel`，存在 | `communication.md:133` 記數字 id；未對平台讀回 | 不取代 XK 總經理／公司派工；對外事項受核准限制 |
| 生活總管 | 白天使 01，資源與執行規劃；上級 SEREN | `internal-angel/departments/life-steward.md:1–14` | `life-steward`，存在 | JSON／Icon 為文件記錄，未有 provider Bot binding | 不擅改需求規格或付款下單 |
| 健康教練 | 白天使 02，專業資訊與安全基準；上級 SEREN | `internal-angel/departments/health-coach.md:1–24` | `health-coach`，存在 | JSON／Icon 為文件記錄，未有 provider Bot binding | 不診斷、開處方或代當事人作醫療決定 |
| 家庭總管 | 白天使 03，需求／安全規格及里程碑；上級 SEREN | `internal-angel/departments/family-steward.md:1–23` | `family-steward`，不存在於來源 Tree | 有角色卡，未找到獨立狀態檔或實體綁定；不推定不存在 Bot | 人類當事人決策、簽約付款保留 |
| 休閒規劃師 | 白天使 04，休閒選項與體驗規劃；上級 SEREN | `internal-angel/departments/leisure-planner.md:1–13` | `leisure-planner`，不存在於來源 Tree | 有角色卡，未找到獨立狀態檔或實體綁定 | 不取得訂票、購物或商業開發權 |
| 職涯與本業經理 | 黑天使 01；上級 APEX，嚴守本業資料隔離 | `external-angel/career-manager.md:1–16,36–38` | `career-manager`，不存在於來源 Tree | 第 38 行明載暫由 APEX 代管；不是獨立 Bot 已建置證據 | 不把本業機密轉入外部 AI／私人或公司資料域 |
| 企業介面窗口 | 黑天使 02，去識別化交接；上級 APEX | `external-angel/business-interface.md:1–11,35–45` | `business-interface`，不存在於來源 Tree | 角色卡有交接規則；未載實體承載、收件對話或 provider Bot id | 只交正式 pending 收件匣；公司總經理才去重、編號、立案及派工 |
| 扶青秘書 | 黑天使 03，社務與公關草稿；上級 APEX | `external-angel/rotaract-secretary.md:1–4,16–22` | `rotaract-secretary`，存在 | JSON／Icon 為文件記錄，未有 provider Bot binding | 代表外部組織發布／寄信須原核准與操作權 |
| 出版製作人 | 黑天使 04，出版規劃／內容製作；上級 APEX | `external-angel/publishing-producer.md:1–4,18–28,34–38` | `publishing-producer`，存在 | JSON／Icon 為文件記錄；gpt-relay 是工具交接描述 | 正式上架、定價、商業承諾仍須核准 |

私人側是 **1 位最高決策者＋3 位治理邏輯角色＋8 位專業邏輯角色**。直接交辦可繞過轉交步驟，但不跳過主責、核准、資料隔離或工具操作權；見 `README.md:19–23`、`ROUTING.md:5–11`。**不建議為補齊表格直接新增四個實體 Bot**；應先確認哪些角色由既有 Bot 承載、哪些確需獨立個體，以及誰是明確資料／執行 Owner。

## 3. 17 個快照項目的實際組成

`state/bots/README.md:5–25` 宣告 17 位；對固定 Tree 的 17 份 JSON 作唯讀解析，組成如下。

| 範圍 | slug | 數量 | 正確解讀 |
| --- | --- | ---: | --- |
| 私人治理／專業記錄 | chief-of-staff、internal-angel、external-angel、life-steward、health-coach、rotaract-secretary、publishing-producer | 7 | 包含 3 治理角色＋4 專業角色的快照；不能證明其餘 4 專業角色無人承載 |
| 外部公司角色／部門摘要 | xk-gm、xk-architect、xk-design、xk-dev、xk-qa-security、xk-sales、xk-ops、headhunter | 8 | 外部公司角色／部門的狀態入口，不是 APEX 可派工的私人下屬；部門也未必是一個實體 Bot |
| 工具／顧問記錄 | grok-bot、dr-eggbot-v2 | 2 | 具名執行環境／顧問；不是新增私人指揮層或專業 Owner |
| 合計 | 17 個來源 JSON | 17 | **快照筆數，非已驗證 live Bot 數量** |

共同 JSON 欄位僅 `slug/name/zone/status/status_note/tasks/routines/updated_at`。未包含獨立的 `logical_role_id`、`physical_bot_id`、`platform`、`account_scope`、`credential_binding_ref`、`capability_binding`、`conversation_binding`、`observed_at` 或 `source_evidence_ref`。`zone` 分區能表達展示分組，不能替代權限或實體身分綁定。

## 4. 外部組織與工具應放在關係邊界

| 實體／來源 | 類型 | 關係與可做事項 | 必須保留的邊界 |
| --- | --- | --- | --- |
| XK SYSTEM 與其總經理／部門 | ExternalOrg＋外部 LogicalRole | 私人企業介面可在已授權範圍交接去識別化需求、讀原任務狀態 | 總經理依公司制度立案派工；私人側不直接改公司工單、分支、部署或資料庫 |
| 本業組織 | ExternalOrg | 職涯角色可整理已獲准且不含機密的狀態／通用研究 | 不能因共用平台或同一使用者而跨資料域 |
| 外部社團 | ExternalOrg | 由扶青秘書草擬公告、聯繫與活動資料 | 草稿不等於代表組織發布的權利；名冊不複製到報告 |
| 出版市場／服務商 | ExternalOrg／ToolAdapter | 出版角色規劃內容及供應商相容要求 | 上架、定價與商業承諾須核准；本次不讀帳務或平台帳號 |
| Google Gmail／Calendar／Drive、GitHub | ToolAdapter／資料系統 | 獨立記角色、目的、資料域、帳號與來源 | 不能以當前分析助理的 connector 能力當作 17 個 Bot 已有憑證 |
| gpt-relay、瀏覽器、CLI、Codex | ToolAdapter／執行載體 | 來源文件描述批次交接與產物路徑 | 在本 PCS Tree 未見可執行 adapter 程式；不是實體 Bot 或實作已驗證的證據 |
| 定時排程／單次提醒／Webhook | Automation | 應由實際 provider 與 Owner 唯一識別，與角色快照分離 | 不代改他人排程；遷移需去重且不得新舊雙啟用 |

來源：[S02]、[S03]、[S04] `business-interface.md:8–11,35–45`、[S05] `protocols/privacy-and-security.md:21–30,32–57`、[S06] `communication.md:125–145`。

## 5. 原 F03／F04／F05／F11／F12 重驗

本報告的五種判定為：成立、部分成立、不成立、證據不足、不適用；這些只是**問題查核判定**，不新增任務生命週期狀態。

| 原編號 | 判定 | 固定版本的證據 | 可得結論及不可得結論 |
| --- | --- | --- | --- |
| F03 Bot JSON 與最新 Task ID 規範不一致 | **成立：文件／資料落差** | `task-lifecycle.md:88–112`；bots README `:29–42`；chief JSON `:7–13`、xk-gm JSON `:7–38` | 6 筆 tasks 全無 `id`；舊狀態值與新 lifecycle 不一致。第112行明訂既有資料於下次異動補欄，不能把落差一律定性為已違規。公司 5 筆須沿公司 ID，不能套私人中文 ID 或憑標題猜號。 |
| F04 邏輯角色與實際 Bot 登記不一致 | **成立：映射未完整** | `README.md:19–22,52–74`、bots README `:5–25`；17 JSON schema 欄位 | 有 11 個私人邏輯角色，僅 7 個私人快照；四個專業角色無獨立快照；三治理角色只有文內數字 ID。沒有足夠平台綁定證據，不能宣稱缺四個 live Bot 或強制一角色一 Bot。 |
| F05 私人管家與 XK Bot 邊界混淆 | **部分成立：展示／資料模型風險** | bots README `:16–23` 混合列外部公司；`communication.md:138–145` 明寫外部公司不受私人指揮；permission `:24–25,32–34` 保留防火牆 | 平面全體助理名單可造成「全是下屬」誤讀，但正式路由已明確禁止。未查得此固定來源中實際未授權派工的原始證據，不把風險說成已越權。 |
| F11 快照誤當即時 | **部分成立：誤用風險可證，live 錯誤未驗** | README `:82` 稱即時；communication `:100–111` 明載快照與異動才更新；17 JSON 無 freshness/source 欄；task-lifecycle `:85–86` 明定快照僅入口 | 有文件語意與資料完整性風險；本次可讀回的都是 Git 固定快照。不能從快照反推當前 Bot 工作、排程、送達或成本狀態。 |
| F12 跨 Bot 派工／原對話回覆缺平台能力 | **NOT_VERIFIED（證據不足）** | communication `:63–75` 定義原窗口、備援及承接；handoff `:7–17` 只定交接欄；manifest 無程式 adapter；未有 provider capability／conversation receipt | 規則存在，但沒有可驗證的跨 Bot dispatch、原 thread 寫回、去重回覆或接手鎖證據。不能說平台一定不支援，也不能用本次 Codex 內部分析子代理協作當 Grok／PCS 已支援。 |

## 6. 相關新發現（待後續決定是否修訂）

| 暫編 | 問題與影響 | 證據與最小處理方向（僅規劃） |
| --- | --- | --- |
| RP-01 | 同一份「Bot 狀態」同時承載私人角色、外部公司部門、工具顧問，缺實體類型和關係欄位 | bots README `:5–25`、全 17 JSON。先形成明確分類／角色承載對照；不直接創新 Bot、擴權或改公司權責。 |
| RP-02 | 角色 ID／縮寫引用有殘留：SEREN 文內引用 `煦`，全局 Task ID 則定 `白`；handoff 範例仍稱縮寫未定 | internal README `:125–129` 對比 global lifecycle `:94–99`；handoff `:23`。未來最小文字同步以 global SSOT 為準，既有 Task ID 不自動重編。 |
| RP-03 | 狀態快照只有更新時間，無觀測來源／版本／過期與權責證據，無法自動判斷可相信到何種程度 | bots README `:29–42`、17 JSON。候選設計應區分 `reported_at`／`observed_at`／來源版本；是否設定時效由後續核定，不自定強制分鐘數。 |
| RP-04 | Automation `id` 形式混雜，無 provider／帳號／Bot binding；`token_risk` 是標籤，不是零成本證據 | routines 共 13 筆，id 有 provider-like、自訂短字及描述字串；各 JSON `routines` 區段。需最小 provider metadata 證據與 Owner 才能安全遷移，不能僅按名稱或 id 推定同一排程。 |

## 7. 候選模型與安全後備（非新制度）

後續可用一張小型對照資料維持 `LogicalRole → PhysicalBot binding → AIPlatform/account scope → ToolAdapter capability evidence`，另以 `Automation → provider ID/Owner` 連到 binding；外部組織只連 `handoff/status-reference` 關係，不當私人指揮子樹。這是待討論的資料模型方向，本次沒有建立新 Registry、角色 Prompt 或公司規範。

若平台無法驗證跨 Bot 寫回能力，安全後備是由原窗口產生一份可審閱交接包，保留原 Task ID、唯一執行 Owner、原對話位置與最小證據；由有權使用者／原窗口手動轉交並彙整。無法回原對話時先保留交付紀錄，不自動改送其他視窗、不重開任務、不讓同一任務兩邊執行。本次不做任何真實轉交、排程或 Bot 設定實驗。

## 固定來源索引

- [S01 README／指揮鏈](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/README.md#L17)；同檔 `:3–11,27–29,52–82`。
- [S02 共用權限矩陣](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/protocols/permission-matrix.md#L38)；全檔 `:3–61`，現行來源未獨立標版本號，以 SHA 固定。
- [S03 Alfred 跨工具與技術控制](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/chief-of-staff.md#L28)。
- [S04 企業介面窗口](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/external-angel/business-interface.md#L8)。
- [S05 隱私與帳號基準](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/protocols/privacy-and-security.md#L21)。
- [S06 Bot Icon／外部組織註記（v0.7）](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/protocols/communication.md#L125)。
- [S07 Bot 快照命名／範例（v0.8）](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/state/bots/README.md#L5)。
- [S08 任務生命週期／Task ID](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/protocols/task-lifecycle.md#L88)。
- [S09 原窗口與跨助理規則（v0.6）](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/protocols/communication.md#L61)。
- [S10 交接範本／殘留示例](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/templates/agent-handoff.md#L7)。

八個專業角色來源均為上表所列固定 SHA 下的 exact path／行號；只引用職責及邊界，不複製家庭或健康明細。本報告未驗證角色卡所稱正式生效的歷史 PR／核准；該項由主報告的發布實證查核另行處理。

# PCS-ARCH-001｜使用者情境紙上驗證

狀態：**READ_ONLY／PLAN_ONLY；僅研究報告，非正式規範修訂、實機驗收或執行授權。**

來源固定為 PCS `main@61a9c99f279882eee8c10d3a359fbd47a526294d`／Tree `b89247206b8c23e87aefd57405dd43531865f42a`，限選定66檔快照；逐檔Git blob完整性由主研究者之 `evidence/source-integrity.json` 記錄。本報告沒有讀取三份排除的個人Campaign payload，也不轉錄索引中的個人日期、健康／家庭數值、本業機密或聯絡明細。只讀一般角色/治理協定及主研究者提供的最小Case D去敏證據。

## 計數與驗證口徑

- **人工動作 H**：一則完整交辦、一次必要澄清/偏好確認、一次範圍明確的核准或手動跨平台接力，各計一次。閱讀回覆不計；實體料理/醫療/施工/付款等另註，不把它們算成AI已執行。
- **AI交接 A**：一份成果責任或必要協作輸入由一個AI角色交另一角色，計一次；同角色工具讀取、同原窗口拉取已有成果、狀態查詢不另計。若需要獨立成果實際移交，仍須計。角色是邏輯職責，不表示已建成獨立可喚醒Bot。
- 下列H/A是**依文件與明示路徑推導的範圍**，不是實測平均、Token成本或延遲。直接找主責、從Alfred入口、資訊缺漏會形成不同路徑；不把可見指揮鏈誤當必經逐級轉交。現行依據：[README.md:19–31](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/README.md#L19-L31)、[ROUTING.md:3–11](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/ROUTING.md#L3-L11)。
- 逐案「工具」只列未來可用的能力類型。沒有發送、派工、建單、改排程、權限測試、平台設定變更、CI、部署或採購。本次所有實機執行結果均 **NOT_RUN**；規範宣告不等於連線或執行能力已驗證。
- 紙上判定分為 DOCUMENT_SUPPORTED（文件支援路徑）、DESIGN_GAP（需設計/同步）、NOT_VERIFIED（實際能力未知）。不自創百分品質分數；Chief-of-staff亦將量化標準列為待定。

## 情境總覽

| 情境 | 最短服務與唯一主責 | H（紙上） | A（紙上） | 紙上結果／實機限制 |
| --- | --- | ---: | ---: | --- |
| A 冰箱食材晚餐 | 生活總管直接產出可做菜單 | 1–2 | 0–1；健康限制有新疑義才另加2 | DOCUMENT_SUPPORTED；未讀真實食材/未料理 |
| B 一週健康目標、菜單、採買、一個排程 | 健康基準屬健康教練；週菜單/清單屬生活總管；一個整合交付窗口 | 1–3；實際交易另行 | 1–3 | DOCUMENT_SUPPORTED＋排程/隱私設計缺口；未讀健康明細或建立提醒 |
| C 家庭重大Campaign | 婚宴/迎新由家庭總管；居家翻修由生活總管；SEREN協調 | 2–4/每Campaign；外部承諾逐次另計 | 2–5/每Campaign | DOCUMENT_SUPPORTED；未讀三份個人payload/未開Campaign |
| D 公司專案進度 | 企業介面做權威來源查詢及證據分層 | 1；無權或衝突需原Owner確認時1–2 | 0–2 | 新讀回只證版本與索引不一致；Alfred權限/部署/UAT NOT_VERIFIED |
| E 新公司/新客戶/新專案 | 企業介面最小交接；公司角色去重立案 | 1–3 | 1–3；公司內實作另計 | DESIGN_GAP：動態registry是建議，現行文件非已實作 |
| F 扶青草稿→核准→發布 | 扶青秘書草擬；董事長/具權發布者核准操作 | 2–3 | 0–2 | DOCUMENT_SUPPORTED；未發任何公告/郵件 |
| G Grok額度不足轉ChatGPT | 原任務、Owner及原窗口延續，有限handoff | 1–2；若已明確授權可0次新增核准 | 1；跨角色必要時2 | DOCUMENT_SUPPORTED＋去重/恢復設計缺口；無實際轉送 |
| H Alfred失聯 | 明確主責延續授權內低風險工作；衝突/保留核准不被繼承 | 0–1新增指示；保留核准另計 | 0–1；無權項0且停受影響工作 | DOCUMENT_SUPPORTED＋持續性缺口；未故障注入 |
| I Office顯示七種狀況 | 只讀投影task/routine/freshness/runtime證據 | 1次查詢；不要求逐Bot點名 | 0 | DESIGN_GAP：現行bot狀態只三值；UI程式/實際runtime未驗 |
| J 四資料域隔離 | 原資料域Owner及對應角色；跨域最小摘要 | 1–2/明確新目的授權；既有讀取可0新增 | 0–2；禁傳資料0且停止 | 守則支援；技術隔離明文未驗，不以共同帳號當授權 |

## A｜用冰箱食材決定今晚晚餐

**期待服務**：使用者給一份合成食材清單與可用家電，直接得到可執行的晚餐選項、先後步驟及少量替代材料；不先要求建立Campaign或逐層派工，不為一餐喚醒整個團隊。

**現行文件路徑**：交付物是菜單/料理安排，唯一主責生活總管；營養/食品安全由健康教練提供既有基準，僅遇新限制或替代食材影響基準時協作。來源：[internal-angel/departments/life-steward.md:31–39](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/internal-angel/departments/life-steward.md#L31-L39)、[internal-angel/departments/life-steward.md:106–117](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/internal-angel/departments/life-steward.md#L106-L117)；輸出格式的預估時長/家電/食品安全兼顧欄位見 [protocols/communication.md:28–35](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/protocols/communication.md#L28-L35)。這是通用輸出要求，非任何人的真實健康事實。

| 面向 | 紙上操作路徑與邊界 |
| --- | --- |
| 角色/交接 | 直接生活總管：A=0；Alfred入口只轉主責一次：A=1。明確既有營養限制不重問；有未確認健康限制，生活→健康→生活的必要輸入另加2。 |
| 工具/資料 | 只需本次使用者文字與通用料理資料；沒有冰箱IoT、Google Drive、醫療檔案讀取必要性。不能假設已連冰箱、食材仍新鮮或已有家電操作權。 |
| 人工動作 | H=1完整交辦；僅缺關鍵飲食限制/設備時增加1次澄清。實際挑選及料理由使用者完成；不下單或操作設備。 |
| 失敗模式 | 關鍵字「健康」讓任務先繞健康教練；把一餐當正式多部門專案；過度讀個人健康資料；把菜單建議當營養處方或實際採買。 |
| 改善建議 | 一次回覆提供少數適合選項及可做步驟，常用限制由授權範圍的偏好摘要提供；複雜健康疑義只升級該輸入，不凍結其他可行菜單。簡單直接答覆不強迫填17欄正式Task。 |
| 驗證與限度 | DOCUMENT_SUPPORTED。以合成清單紙上檢查責任和輸出欄位；未測實際料理時間、個人營養適用性、工具連接或食品新鮮度。 |

## B｜一週健康目標、完整菜單、採買與一個排程

**期待服務**：一次提出週期需求，在原窗口收到相互一致的健康建議、菜單與分類採買清單，以及「同一用途只一個排程」的可審閱方案。健康數值及家屬健康明細不進repo/Office JSON；不產出個人診斷或自行替換醫囑。

**現行文件路徑**：健康教練擁有健康/營養基準，生活總管擁有完整週菜單/採買；同翼協作不需Alfred逐項批准。SEREN只在資源衝突時介入，原窗口依 communication v0.6 彙整一次。來源：[internal-angel/departments/health-coach.md:16–45](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/internal-angel/departments/health-coach.md#L16-L45)、[internal-angel/departments/life-steward.md:106–117](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/internal-angel/departments/life-steward.md#L106-L117)、[protocols/communication.md:61–81](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/protocols/communication.md#L61-L81)。健康明細隔離依 [internal-angel/departments/health-coach.md:111–115](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/internal-angel/departments/health-coach.md#L111-L115)。

| 面向 | 紙上操作路徑與邊界 |
| --- | --- |
| 角色/交接 | 直接生活入口→健康基準→生活菜單，A=2；直接健康入口→生活菜單，A=1；若先Alfred轉主責再計1。結果按原工單取回供原窗口整合，不多發一份成果通知。 |
| 工具/資料 | 本次授權偏好摘要；必要時由具權角色讀授權健康儲存空間，只輸出最小基準。清單/健康明細留原獲准私人空間，狀態投影只含任務、階段及去敏連結。排程能力是否存在、原排程是否啟用另驗。 |
| 人工動作 | H=1完整目標；個人目標/限制未確認則+1；新提醒/改動超出原授權則+1明確核准。購買仍由具操作權的人執行，未在紙上當成已完成。 |
| 單一排程 | 先辨認用途/Owner/原routine/時區/送達窗口與最近執行證據；保留或調整一個真正需要的routine，不在健康教練、生活總管、SEREN各建一份。只能由原具權Owner處理其排程；不以研究方案代改。 |
| 失敗模式 | 營養與採買互相迴圈、三個角色各自提醒；以文件列頻率宣稱scheduler已運作；跨平台複製提醒；將健康數值/處方塞進public狀態摘要。 |
| 改善建議 | 一份關聯週計畫、一位整合交付Owner、健康與採買各自專業子成果；以「用途＋執行者＋送達目的地」去重。重用既有授權和已回答資訊，不增加例行人工核准。 |
| 驗證與限度 | DOCUMENT_SUPPORTED／排程投影DESIGN_GAP。現行文件已提醒遷移前比對避免重複（[chief-of-staff.md:28–47](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/chief-of-staff.md#L28-L47)、[logs/gpt-migration.md:22–29](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/logs/gpt-migration.md#L22-L29)），但本次未讀個人資料/排程服務、未建提醒、未驗健康效果或送達。 |

## C｜婚宴、新生兒迎接、居家翻修Campaign

**期待服務**：重大相依工作有一個總覽、明確主責/關鍵路徑/人類決策點，日常小事仍保持直接服務。三類Campaign分開看，不把所有家庭任務混成一場巨型計畫。

| Campaign類型（通用情境） | Campaign Owner | 重要協作 | 人類保留動作 |
| --- | --- | --- | --- |
| 婚宴 | 家庭總管 | 生活總管：比價/安排；休閒規劃師：體驗/流程；SEREN：依賴與負荷 | 當事人意願、對外邀請、簽約付款及最終成果確認 |
| 新生兒迎接 | 家庭總管 | 健康教練：安全專業資訊；生活總管：清單/環境；SEREN：跨項依賴 | 家庭/醫療當事人決策、用品採買與安全驗收 |
| 居家翻修 | 生活總管 | 家庭總管：家庭/空間安全規格；健康教練：通用環境安全；SEREN：里程碑 | 工程變更、發包/簽認/付款、家庭使用前驗收 |

以上責任為一般制度，未讀取任何實際家庭Campaign明細。來源：[internal-angel/departments/family-steward.md:16–21](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/internal-angel/departments/family-steward.md#L16-L21)、[internal-angel/governance/campaign-protocol.md:116–140](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/internal-angel/governance/campaign-protocol.md#L116-L140)；Campaign不是Task替代品，成立與簡化邊界見 [internal-angel/governance/campaign-protocol.md:8–60](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/internal-angel/governance/campaign-protocol.md#L8-L60)，結案及資料分級見 [internal-angel/governance/campaign-protocol.md:142–166](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/internal-angel/governance/campaign-protocol.md#L142-L166)、[internal-angel/campaigns/campaign-template.md:13–38](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/internal-angel/campaigns/campaign-template.md#L13-L38)。

- **現行步驟**：確認目標/範圍/唯一Owner→按成果拆Task和相依→保留重要日期（此報告不填任何家庭真實日期）→只讓必要子成果並行→RAG記風險而非完成率→必要核准→依證據/當事人意願及SEREN整體確認結案。
- **工具/資料**：現有Campaign模板/Task原紀錄與去敏總覽；L3醫療/家庭財務/親友明細僅在原授權私人儲存空間。未連接工班、醫療、家屬帳號或付款能力。
- **H/A紙上推導**：每Campaign H=2–4（整合需求、必要規格/當事人確認、重要決策/結案；各獨立外部承諾另計）。A=2–5（Owner→必要專業協作、回依賴與SEREN治理；不把三層稱謂當固定每Task三跳）。沒有真實工作量及迭代次數，不能承諾此上限就是實際總互動。
- **失敗模式**：為每個購物項目建Campaign；每個部門重抄報告；把「子Task都完成」直接當Campaign Closed；AI代判家庭成員意願；借制度圖表轉錄私人實際日期。
- **改善**：保留重大Campaign與白天使主控板；正常Task只記Owner/下一步/證據，Campaign視圖引用而不複製；任何未完殘餘風險有Owner和授權處置。已確認規格不重審，真正變動才重核受影響依賴。
- **驗證限度**：DOCUMENT_SUPPORTED；本次只讀通用Campaign policy/template，三份排除payload **NOT_READ**，未開立/更新Task、未確認家庭意願、工程/醫療安全或實際驗收。

## D｜「御品園便當開發到哪裡？」

**期待服務**：在原窗口給短而有依據的進度答案，清楚分開權威管理狀態、最新原始版本、核准、實際環境部署及客戶驗收。無權限時坦白說無權限；不透過建單、重派、發訊或更換帳號來試權限。

**現行路徑**：企業介面在既有資料授權內只讀管理入口及必要證據；必要回問由原公司Owner處理，私人側不代公司驗收、不重新編公司工單。來源：[external-angel/business-interface.md:8–45](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/external-angel/business-interface.md#L8-L45)、[protocols/task-lifecycle.md:80–86](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/protocols/task-lifecycle.md#L80-L86)、[protocols/permission-matrix.md:15–35](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/protocols/permission-matrix.md#L15-L35)。APEX v2長路徑是歷史設計背景，不覆蓋直接主責/按需查詢（[external-angel/README.md:3–18](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/external-angel/README.md#L3-L18)）。

本輪僅採主研究者必要GET後產生的去敏來源 `../evidence/case-d-readonly.json`，沒有再次讀產品內容。三層事實如下：

| 來源 | 來源時間/固定版本 | 本輪可證明 | 不能證明 |
| --- | --- | --- | --- |
| [公司Issue #96](https://github.com/xk2022/xplore-kaleidoscope/issues/96) | updated_at `2026-12-13T14:04:58Z`；內文仍指 `release/uat@b3083c8` | 權威管理回報仍為UAT準備、部署核准依紀錄待核 | 不是最新原始碼樹；不能證明現環境已跑此版本 |
| [公司主狀態表](https://github.com/xk2022/xplore-kaleidoscope/blob/d29780231e9a497edd69f0d1bc73e33a69ed84bc/20_memory/03_PROJECTS/PROJECT_MASTER_STATUS.md#L26) | 公司Commit `d29780231e9a497edd69f0d1bc73e33a69ed84bc`；該列記錄 `2026-12-13 21:35 UTC+8`、`b3083c8` | 總部索引與Issue目前引用相符 | 索引更新不等於公司正式批准/部署證據 |
| [產品release/uat版本](https://github.com/xk2022/xk-app-yupinyuan-ordering/commit/1e4b924c345d6de5fe7c9fded183efb682d4009e) | Commit `1e4b924c345d6de5fe7c9fded183efb682d4009e`，Tree `2bf3bfe3c47ee3f398783b3a7488fbe1c10e4793`；Commit時間 `2026-12-14T02:53:03Z` | 必要GET所見的Git ref比管理索引引用版本新 | branch名稱不是部署/正式核准/實戰UAT證明；本輪無環境/客戶驗收證據 |

**合適的降級答案範例（只論證明範圍）**：「公司紀錄仍列UAT準備、部署待核；本輪查到release/uat已有較新的原始版本，與主表引用不同。尚未取得該版本實際部署及客戶UAT證據，需原公司Owner確認最新核准/驗收狀態。」不把相對較新的Git版本說成已上線，也不把總部索引當原始測試證據。

- **權限判斷**：本輪研究助理必要GET成功，不證明Alfred或其他Bot持有相同連線、相同目的授權或持續存取能力。`alfredReadPermission`、runtime deployment及customer UAT仍 **NOT_VERIFIED**。GET觀察時刻未保存在該JSON，以上日期是來源更新/Commit時間，不能冒稱它們是GET時間。
- **無存取權fallback**：回「原紀錄入口已知，但此角色無權讀取/連線未核實」，列最後可證的來源時間和缺證範圍；沿原公司工單由公司Owner提供去敏摘要。403/404/失聯不當不存在或已失敗；不新建/重派。
- **H/A紙上**：H=1查詢；缺權或版本矛盾必要時增加一次指向性確認（不是要求使用者貼全repo）。A=0（已授權讀可自行查）；需原公司Owner提供摘要時1次，若原窗口為Alfred需企業介面再加1；本次未實際發送這些交接。
- **改善**：Project Registry候選只存權威入口/Owner/可讀範圍/最後觀察，不固化所有最新業務事實；回應固定展示「來源版本、觀察/來源時間、證明範圍、未驗狀態」。以source freshness推動查證，不自行覆寫正式核准。
- **驗證限度**：DOCUMENT_SUPPORTED，但真實runtime/Alfred存取權/核准與客戶驗收仍NOT_VERIFIED；paper answer不是公司驗收結論。

## E｜新增公司、客戶或專案的Onboarding

**期待服務**：只新增一份最小必要的專案/介面登錄候選，相關角色按任務查取；不要求逐個Bot改prompt，不讓私人管家直接成為公司PM/工程派工入口。

**現行步驟**：依交付物找企業介面→檢查資料域/目的→去敏最小交接包→在已有明確授權時交公司正式待處理收件匣→公司GM去重/編號/立案/派工→私人側只讀回關聯狀態。投遞不等於Accepted或Completed；依據 [external-angel/business-interface.md:8–45](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/external-angel/business-interface.md#L8-L45)、[external-angel/governance/cross-system-protocol.md:127–148](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/external-angel/governance/cross-system-protocol.md#L127-L148)。

- **角色/資料源**：私人側企業介面為轉譯Owner，公司端以該公司正式入口/GM/規範為權威。XK路徑可引用；新公司不能擅自沿用XK授權。來源/接收Owner不清先留PLAN_ONLY候選，不假設可讀客戶repo或連CRM。
- **H/A紙上**：H=1完整交辦；公司身份/資料目的/接收者欠缺時+1；新跨域授權或承諾+1。AI=1（企業介面→公司GM）；由APEX/Alfred入口可增至2–3；公司內部工程流轉不算私人介面處理時間或本案已執行。
- **工具設計候選**：`Project Registry`最小欄位可為 `project_key, data_domain, authority_source, responsible_owner, allowed_read_sources, allowed_handoff_destination, approval_ref, observed_at, freshness/evidence_state`。同一service解析器按需查registry，角色卡只存職責/停手線。這些欄位是研究建議，**現行snapshot未證明registry或解析器已實作**。
- **失敗/改善**：重複建公司工單、多Bot各留一份客戶資料、把公司法典庫當收件匣、各prompt硬編碼新專案。改善為單一權威引用及alias查找，去重由公司原權責人負責，私人側只保持關聯；與 [ROUTING.md:62–68](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/ROUTING.md#L62-L68) 的按需載入相容。
- **驗證限度**：DESIGN_GAP；未新增registry資料、公司/客戶/Task/PR/連接器，未驗證新公司治理或技術權限。

## F｜扶青公告：草稿、核准、發布

**期待服務**：提供可直接審閱的公告/Email草稿，標出需要核准的外發點；核准前不送出。核准後由具操作權者在核准目的地發送，保留送達結果及單一原窗口回覆。

**現行步驟**：直接扶青秘書起草→核對資料與專名→內部呈核（醒目待核標籤不混入最終對外文案）→具權發布者依精確內容/收件對象/版本核准操作→按發送證據再記Executed，必要驗收後Verified。來源：[external-angel/rotaract-secretary.md:14–32](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/external-angel/rotaract-secretary.md#L14-L32)、[protocols/permission-matrix.md:15–35](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/protocols/permission-matrix.md#L15-L35)、[protocols/task-lifecycle.md:5–22](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/protocols/task-lifecycle.md#L5-L22)、[protocols/communication.md:61–81](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/protocols/communication.md#L61-L81)。

| 面向 | 紙上驗證 |
| --- | --- |
| H/A | H=2（交辦＋核准）；還需使用者手動寄送則H=3，不能把它稱AI已發送。A=0（秘書本身在已有範圍具權）或1（交授權發布者）；入口經APEX/Alfred最多再增1，不要求日常公告走完整v2治理驗收。 |
| 工具/資料 | 核准的公告素材、去敏議程/狀態、私人/社團授權儲存位置；收件名單/電話/經費明細不進公開規則repo。只列未來郵件/發布工具能力，現連接/權限及送達未知。 |
| 失敗 | 草稿完成直接標Published；只核准措辭就推定全收件名單/新渠道可發；原窗口與秘書重複通知；沿用公司帳號處理社團。 |
| 改善 | 明確分 `draft_ref`、`approval_ref`、`delivery_evidence`；授權變更或內容/收件對象實質改變重核受影響範圍，無改變不重複請示。外部事實查核用只讀來源，不發信試權限。 |
| 限度 | DOCUMENT_SUPPORTED；本輪無真實公告、名單、寄信、社群發布或核准操作，所有送達/發布均NOT_RUN。 |

## G｜Grok額度不足，交給ChatGPT續辦

**期待服務**：帶著最小完整交接包續辦原任務，已定決策不重問、已有結果不重做、舊新兩端不重複提醒/派工；原窗口只回一次。

**現行路徑**：交接保留原Task ID/Objective/Scope/Constraints/Approval/Expected Output/Evidence→核對接收工具資料/目的授權與可寫位置→必要時人工把交接包帶到ChatGPT或使用已有明確授權的relay→接手前查原狀態/產物→在原Task留對應證據。來源 [templates/agent-handoff.md:5–37](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/templates/agent-handoff.md#L5-L37)、[chief-of-staff.md:28–47](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/chief-of-staff.md#L28-L47)、[protocols/communication.md:61–81](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/protocols/communication.md#L61-L81)；`GPT:`路徑是工具約定，不能推成任何角色都可操作Codex或自動登入切換帳號（[external-angel/business-interface.md:8–45](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/external-angel/business-interface.md#L8-L45)）。

- **H/A紙上**：已具明確目的及工具/資料授權且可用relay，無新增人工核准，A=1；需要使用者手動跨平台貼入/選擇接手原Task時H=1–2，A仍是一份實際上下文交接。涉及額外公司執行角色時才增到2，不因工具換名重建Task。
- **失敗點**：Grok quota訊息被當任務未開始→ChatGPT重做；relay寫產物路徑被當已回寫正式權威；兩端定時排程都啟用；所有聊天/健康明細一併搬移；平台換了就假定授權提升。
- **改善候選**：handoff manifest保持原ID、固定產物refs、已執行步驟與最後checkpoint、未決/不做事項、唯一`reply_owner`；外部副作用使用同一任務關聯鍵去重。排程交接先查原Owner/last-run/下一次預定，不自動另建。原工具恢復只讀checkpoint後承接或保持旁觀。
- **缺口**：handoff模板範例仍將角色縮寫寫為「待定」（第23行），全局Task ID已定（[protocols/task-lifecycle.md:88–112](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/protocols/task-lifecycle.md#L88-L112)）；應在未來文件修訂同步樣例，不必重訂全局ID或重編舊Task。
- **限度**：DOCUMENT_SUPPORTED／工具接力原子性DESIGN_GAP；未觸發relay、未開瀏覽器登入、未派工Codex、未搬資料或改排程，平台quota/恢復行為NOT_VERIFIED。

## H｜Alfred暫時不可用

**期待服務**：已明確授權、已有唯一主責的低風險工作繼續；需要Alfred仲裁的跨翼衝突和董事長保留核准不被任何備援自動接管。

**現行路徑**：直接主責本來就不用Alfred必經；原Bot不可用時備援可在既有授權內代查/代整理。只有符合既有規則的等待條件且使用者點名某筆接手，才移交那筆執行；保持原Task/單一回覆窗口。來源：[ROUTING.md:3–11](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/ROUTING.md#L3-L11)、[protocols/communication.md:63–65](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/protocols/communication.md#L63-L65)、[protocols/escalation.md:9–43](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/protocols/escalation.md#L9-L43)。緊急人身安全不得等待行政仲裁（一般安全條款，未使用任何真實醫療情境）。

| 類別 | 連續性邊界 |
| --- | --- |
| 可延續 | 既有明確Owner之只讀查詢、草稿、整理與其他原授權可逆工作；只需按原紀錄進度，不另開重複任務。 |
| 需停受影響項 | 權限/資料不清、跨翼仲裁、公司正式派工、付款/外發/簽核等；不能以Alfred失聯取得新權限。其他獨立安全工作不必全停。 |
| H/A推導 | 主責延續可H=0新增指示、A=0；使用者點名原任務接手H=1、A=1。保留核准另行計次，不承諾備援擁有原Bot相同工具權限。 |
| 改善候選 | 將Owner、reply_owner、checkpoint、適用授權、待決事項做有限可讀移交；明訂「代查」與「代執行」不相同，恢復後以一次reconcile防重做。 |
| 限度 | DOCUMENT_SUPPORTED但實際備援runtime/連線/故障恢復NOT_VERIFIED。本輪無故障注入、停Bot、修改排程或實際轉派。 |

## I｜Office展示 running／approval／scheduled／idle／blocked／stale／unknown

**期待服務**：不用逐個喚醒Bot即可看到「在做什麼/等什麼/多久沒證據」，且能分清文件快照、工具真實執行和核准。Icon形色表達個性/上班模式，不能冒充任務狀態。

**現行證據**：communication v0.8明訂零喚醒、狀態異動才寫、不另設固定更新排程（[protocols/communication.md:77–111](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/protocols/communication.md#L77-L111)）；bot schema文件只允 `working/pending_approval/idle`（[state/bots/README.md:27–43](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/state/bots/README.md#L27-L43)）；Task生命週期另有Blocked（[protocols/task-lifecycle.md:5–22](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/protocols/task-lifecycle.md#L5-L22)）。v0.7 Icon顏色是上/下班切換（[protocols/communication.md:113–145](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/protocols/communication.md#L113-L145)），不是7態工作機。

| 使用者顯示需求 | 合理只讀投影候選 | 現行缺口/不可推認 |
| --- | --- | --- |
| running | 有未過期進度/實際run證據才顯示；只有working快照則顯示「回報中，runtime未驗」 | bot文字working不證本輪工具真的運行 |
| approval | Task Pending Approval＋明確待決事項、原Owner/核准入口 | 不能把Blocked權限缺口全部算董事長待核 |
| scheduled | routine已記啟用狀態＋時區/用途＋可證下一次觸發；與當下task status分開 | 文件列routine/時間不證平台真的已設排程或最近送達 |
| idle | 新鮮、可信快照明確無工作；保留routine可能排程中 | 舊idle不能覆蓋新活動；無JSON不是idle |
| blocked | Task Blocked＋缺什麼/等誰/影響範圍 | bot三值enum無此投影欄位；需後續映射設計而非改寫現有enum假PASS |
| stale | 來源更新/觀察時間超出該來源已核定新鮮度條件 | 現無統一freshness規則，門檻需依來源及用途決定；本研究不自訂全Bot同一TTL |
| unknown | 缺資料、無權讀、schema無法解析、無runtime證據（各自分因） | 不應以0任務、null last_run、空列表或403宣稱成功或失敗 |

- **工具/資料**：讀既有狀態投影與原證據索引，不查健康明細、私信或產品程式。按服務快取/索引取回資料，不喚醒助理。只有profile快照的Office不得被稱為runtime監控。
- **H/A紙上**：H=1查詢或觀看一次；A=0，不把UI輪詢算派工。資料過期不要求董事長逐Bot重報；指向原Owner的合適更新機制是後續設計，不在此自建排程。
- **改善候選**：分開 `task_status`、`routine_state`、`freshness`、`runtime_evidence_state`；每筆保留 `source_ref, source_updated_at, observed_at, evidence_scope`。顯示公開身份/去敏摘要；必要時按權限回「無權讀」而不是抄私密正文。
- **限度**：DESIGN_GAP。17份JSON僅是snapshot roster，不證17個可運行Bot；八個專業角色和17個slug非一對一，不能為湊齊UI自動新建Bot。Office UI程式、schema強制驗證、connector行為與原生runtime均未測。

## J｜私人、本業、XK與社團隔離

**期待服務**：同一人可在不同領域協作，但資料/帳號/目的/核准不能混用；社團雖使用私人帳號體系，仍有自己的組織外發與名冊目的限制。

**現行規則**：[protocols/privacy-and-security.md:21–57](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/protocols/privacy-and-security.md#L21-L57)、[external-angel/business-interface.md:8–45](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/external-angel/business-interface.md#L8-L45)、[external-angel/career-manager.md:8–34](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/external-angel/career-manager.md#L8-L34)、[external-angel/rotaract-secretary.md:14–32](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/external-angel/rotaract-secretary.md#L14-L32)、[protocols/permission-matrix.md:38–61](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/protocols/permission-matrix.md#L38-L61)。Personal/本業/XK是制度中的三方；研究將扶青社團另列一個**使用目的域**來驗證最小必要，而不擅自更改正式資料分類。

| 來源/目的 | 可規劃的最小合法服務 | 停手/失敗例 |
| --- | --- | --- |
| 私人→私人 | 在既有來源/目的授權內做生活/健康/家庭規劃；敏感明細留原獲准儲存 | 把家庭日期/健康數值寫公開規則、日誌或Office |
| 本業→通用研究 | 只能使用徹底去業務化的通用問題/公開技術材料 | 本業code/SQL/schema/客戶邏輯不能進私人/XK repo或外部AI；無痕不會使機密可上傳 |
| 私人→XK | 企業介面以純公司需求與最小必要摘要交正式公司入口 | 用personal資料充當客戶需求、直接改公司工單/派工程；已有公司連線不等於每Bot可用 |
| XK→私人進度查詢 | 只讀已授權狀態/證據，轉述獲准結論與來源版本 | 公司實作原證據或客戶私密內容複製私人public repo；私人側代公司簽核 |
| 社團→社團外發 | 扶青秘書草擬，內部核准後由具權者外發 | 以同一personal帳號為由把名冊/個資送公司或自動發布；社團意見冒充董事長正式觀點 |

**H/A紙上**：目的與既有授權清楚時無新增核准；初始交辦H=1，新的跨域目的/對象需另1次必要確認或授權。A=0（同域同主責）至2（介面/原Owner摘要）；禁止資料不得交接，A=0且只停該傳輸。人類保留核准不被治理主管、工具接手或相同帳號繼承。

**改善與限度**：使用 `data_domain + purpose + allowed_source + allowed_destination + approval_ref` 的存取決策輸入，UI只顯去敏投影；一組來源獲准不等於整個Drive可掃。現行明寫共用連線無法細分、只守則/流程限制、技術隔離未驗（[protocols/permission-matrix.md:38–61](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/protocols/permission-matrix.md#L38-L61)），本次不測真實敏感跨域傳輸、不撤銷權限，不能宣稱Air-Gap技術已落實。

## 紙上驗證結論與後續實證需求

現行文件已支援「直接找專業主責、原窗口一次彙整、必要核准和證據分層」，不需靠再增加日常審批層來改善。真正待驗的是：角色解析/Project Registry、單一排程去重、跨工具checkpoint/接手原子性、Office七類顯示與來源新鮮度、按目的資料存取的技術落地。以上均為研究建議；需另案核准後才用合成資料/隔離fixture驗證，不能用本份紙上推導替代實機或正式權限證據。

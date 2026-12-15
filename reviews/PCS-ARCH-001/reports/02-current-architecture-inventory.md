# PCS-ARCH-001｜02 現況架構盤點

任務模式：**READ_ONLY／PLAN_ONLY**。本文件是獨立架構研究，不修改規範、不取得新授權、不實際派工。查核基準是 `xk2022/personal-chief-of-staff` 的正式預設分支 `main`；Commit **`61a9c99f279882eee8c10d3a359fbd47a526294d`**，Tree **`b89247206b8c23e87aefd57405dd43531865f42a`**。本庫是 public；分支回傳 protected=false。未做寫入測試，也不把本次審查帳號的能力轉移給管家角色。

## 1. 基準、文件範圍及效力

完整 Tree 是73檔，必要內容已讀66檔（47 Markdown、19 JSON），均與 Git blob hash 相符。另7檔只讀metadata，包括三份家庭Campaign、三份較舊日誌及weekly placeholder，避免無目的個資蒐集。完整路徑、blob、查核狀態與分類在[文件清冊與證據索引](../evidence/evidence-index.md)，[機讀清冊](../evidence/document-inventory.json)。未見AGENTS.md；本庫不自動繼承另一公司庫的工程規則。

| 基準面向 | 已確認 | 限制 |
|---|---|---|
| 預設／正式分支 | main，固定SHA與Tree如上 | 公開分支保護metadata不是完整企業ruleset審計 |
| PR清單 | 共24筆；開啟中0；#2、#10、#11、#12關閉未合併，其他已合併 | 不讀未必要的私事討論；不因所有PR已關閉推定功能驗收 |
| PR24 | merged=true；2026-12-14T11:36:22Z；合併Commit即基準main | PR body原草稿語句沒有推翻平台merged事實 |
| PR24 Head／Base | `6e98b79b4f26869477a8230bfa8d0fbe269e7812`／`fb026a467596cf5d642887d6bd199b234a60b1a2` | Head不是執行中Bot版本證明 |
| PR21–23 | merged_at、Head、Merge Tree、parents已GET核對 | 獨立核准comments/reviews未見，不指控未授權或自行補認口頭核准 |
| 規範效力 | README及全局protocols是目前規則入口；角色細則從屬；APEX v2有明示草案邊界 | main可同時包含正式規則、未生效草案與歷史事件，不能等同全檔Active |
| 排程／實體Bot | 角色卡、registry及JSON記有排程意圖與快照 | 未讀平台管理端、未觸發，現行啟用與送達均NOT_VERIFIED |

所有24筆PR的編號、主旨、SHA與狀態見[baseline-pr-index.json](../evidence/baseline-pr-index.json)；PR21–24實證見[governance-pr-readback.json](../evidence/governance-pr-readback.json)。正式董事長指示只能依可追溯來源判讀，未見的對話核准為NOT_VERIFIED。現行使用者READ_ONLY指令優先於舊文件中的寫回或派工要求。較早歷史日誌的「待合併」是當時事件，不當成今天的實際PR狀態。

## 2. 現況組織架構

```mermaid
flowchart TB
    O[董事長 Human Owner] --> A[Alfred 邏輯總協調]
    A --> S[SEREN 家庭內務]
    A --> X[APEX 外務]
    S --> L[生活管家]
    S --> H[健康教練]
    S --> F[家庭管家]
    S --> R[休閒規劃]
    X --> C[職涯經理]
    X --> B[企業介面]
    X --> T[扶青秘書]
    X --> P[出版製作]
    O -.可直接交付主責.-> L
    O -.可直接交付主責.-> T
    B -.經授權只讀或去敏轉譯.-> GM[公司GM與公司權威流程]
    A -.按需工具介面 非上下級.-> TOOL[獨立工具與顧問]
    PLATFORM[Grok / ChatGPT / Codex等平台] -.承載實體未全驗.-> A
```

這是責任與升級關係，**不是所有任務的必經呼叫鏈**。README:22–24及chief-of-staff:10允許直接找專業主責。私人共11種邏輯角色；17個state/bots JSON混含7個私人角色、8個公司角色及2個獨立工具，不證明17個私人Bot在線。角色與實體的完整映射在[03](03-role-and-bot-mapping.md)。

| 架構實體 | 實際可見資產 | 現況判讀 |
|---|---|---|
| Human Owner | 董事長、資料當事人及外部組織權責 | 人類授權與工具帳號權限分開 |
| Logical Role | Alfred／SEREN／APEX及八大專業卡 | 有責任設計；不能一律視為獨立Bot |
| Physical Bot | 部分平台ID、registry slug與快照 | 真實數量、平台帳號及可呼叫性未全面核驗 |
| AI Platform | 跨平台核心規則與平台附註 | Markdown可攜不等於記憶、權限或排程可攜 |
| External Organization | XK SYSTEM、本業與扶青組織 | 不因同帳號或角色調度取得組織操作權 |
| Tool Adapter | GitHub、Google連線、GPT Relay、Codex交接等規劃 | 文件列名不證明部署／授權／執行 |
| Automation | routines及角色卡排程 | 排程owner、單一觸發與送達證據需另驗 |

## 3. 系統治理及唯一權威來源

| 治理事項 | 唯一入口／從屬關係 | 現況與缺口 |
|---|---|---|
| 定位／規則優先序 | README.md:3–33 | 個人化跨平台系統；使用者新指示高於歷史紀錄 |
| 主責判斷 | ROUTING.md:3–11、chief-of-staff.md:10 | 依交付物而非字詞定責；不強制每件事逐級移交 |
| 操作權／核准 | protocols/permission-matrix.md:3、38–61 | 核准≠技術權限；共用連線僅流程隔離，技術隔離未驗 |
| 身分識別 | protocols/identity.md | 角色識別及跨平台表達；不取代可驗證principal ID |
| 通訊／工作紀錄 | protocols/communication.md；daily為事件投影 | daily四詞與全局九態映射未完整定義F01 |
| 升級／故障 | protocols/escalation.md、protocols/incident-response.md | 有規程；實際降級、代行及復原未演練 |
| 任務生命週期／Task ID | protocols/task-lifecycle.md:3、28–48、88–112 | 九態權威；Verified抽查失敗edge衝突F02；舊快照待遷移 |
| 責任矩陣 | internal/external-angel/governance/responsibility-matrix.md | 須服從全局權限與正式／草案邊界，不能反向授權 |
| Campaign | internal-angel/governance/campaign-protocol.md、campaigns/README.md | 有跨領域里程碑設計；家庭實際計畫內容本輪未讀 |
| 決策／待辦 | logs/decision-log.md、logs/pending-items.md、TODO_LIST.md | 歷史事件或隊列，不是自行生效的授權 |
| 排程及平台設定 | chief-of-staff.md:28–47、permission-matrix.md:23、57–61 | 只能原授權內操作本人排程；現行實例未知 |
| 隱私／資料 | protocols/privacy-and-security.md；其他文件從屬 | 公開Repo實際內容與最少化原則衝突F08；分類定義需釐清 |
| 虛擬辦公室 | state/bots/README.md；communication.md:106–110 | 狀態投影與一點拉取；不是runtime heartbeat |

[04治理衝突矩陣](04-governance-conflict-matrix.md)逐條列出正式／草案／歷史、生效證據及處理建議；本表只作架構導航，不新增第二份規範。

## 4. 資料與系統邊界

現行意圖為：GitHub存規則、去敏紀錄及狀態；Drive存私人詳細資料；Gmail／Calendar提供訊息與行程；AI Memory是平台內上下文；公司進度應回查公司權威工單、索引及實際來源。這些分工在文件存在，但帳號授權、資料分類、保留、同步及失敗回復尚未形成全面可驗證控制。

| 資料來源 | 查核方式 | 執行與權限證據 |
|---|---|---|
| 本Repo | 固定Commit GET、完整Tree、必要檔案blob核對 | 僅證明此次review可讀 |
| Google Drive／Gmail／Calendar | 只讀文件中的連線與儲存規則 | 未讀私人內容、未測讀寫，均NOT_VERIFIED |
| ChatGPT／Grok Memory | 只讀跨平台規則與交接敘述 | 未檢視實際Memory，Owner、同步與保留需另驗 |
| 公司治理庫 | 限CaseD，讀公司專案總表及Issue96 | 查到時間戳與聲明，並非公司核准或目前Bot權限證明 |
| 公司產品庫 | 只讀CaseD一個release/uat ref和Commit/Tree metadata | 不掃碼、不查部署、不改任何產品 |
| 虛擬辦公室／JSON | 17快照、2Schema、文字規則 | 無實際UI、服務程式或即時送達驗證 |

完整Data Owner／SOT／Read／Write／Authorization／Classification／Freshness／Sync／Retention／Failure矩陣及資料流圖見[06](06-knowledge-and-data-architecture.md)。權限與隱私風險見[08](08-security-and-privacy-review.md)。

## 5. 任務執行現況：四個證據層逐段分離

| 流程 | 文件設計 | 平台技術能力 | 現行帳號權限 | 實際執行證據 |
|---|---|---|---|---|
| 入口 | 使用者可找Alfred或主責；依交付物路由 | 一般對話可承載，但入口合流未驗 | 本次review僅自己的讀權 | 未把使用者指令當任何跨Bot事件 |
| 選Owner | ROUTING明訂責任及升級 | 可用提示分類；執行器未見 | 不因此取得對方Bot權限 | 只有文件規則；無routing runtime log |
| 派工／承接 | 交接範本及證據標籤 | 原對話回覆／跨平台承接API未驗 | 每個Bot不同principal的操作範圍未知 | 沒有跨Botack及去重驗證 |
| 執行 | task lifecycle及權限矩陣 | 本環境工具可讀GitHub，不代表PCS工具全可用 | 文件明示共享連線限制非技術唯讀 | 只取得本輪GET，沒有任何外部動作 |
| 結果回傳 | Executed需結果證據 | 回傳原始對話的能力未驗 | 交接不繼承發送權 | 未做外發或送達測試 |
| 驗收 | Owner自驗＋chief抽查，Verified→Closed | 程式化guard不存在於本庫來源 | 驗收角色的獨立帳號未知 | 無長期可靠驗收證據；F02是靜態衝突 |
| 更新紀錄 | 原紀錄優先回寫、共享daily及每Bot狀態 | Git可版本控制；商務CAS／跨檔交易未定 | 本次指令全面禁止寫入 | 沒有並行更新或資料遺失重現 |
| 中斷／額度／故障 | incident-response與指定備援原則 | 可攜格式≠可執行恢復 | 新平台需重新確認principal／scope | 沒有交接恢復、重複抑制或quota演練 |

完整生命週期與缺口圖在[05](05-task-lifecycle-review.md)，平台四層能力在[07](07-platform-capability-matrix.md)，十個情境的紙上分析在[10](10-user-scenario-validation.md)。本輪內部分析分工僅用於產出報告，絕不計為PCS跨Bot執行成功案例。

## 6. 跨庫最小查核實例

CaseD確認公司權威索引與實際產品ref可有時間差：公司總表／Issue96仍記UAT_PREPARATION並指舊ref；GET到的release/uat已是後續Commit。這只能證明來源不同步，不能證明新版本已部署、董事長已核准或客戶已UAT。應以來源、時間、版本、環境、執行與核准證據分欄回答；讀不到時說明降級，不能用記憶冒充即時進度。詳細固定SHA在[CaseD證據](../evidence/case-d-readonly.json)。

## 7. 盤點結論與未驗證範圍

本庫有相當完整的責任與流程設計，但主要是宣告式規則、草案、範本和狀態快照，尚不足證明可靠的多Agent執行系統。最重要的重新設計問題是「責任、權限、狀態與證據如何成為可驗證契約」，而非先增減Bot數量。重要未知包含實體Bot、各principal／scope、跨Bot承接與原對話回覆、排程唯一性／送達、Memory生命週期及虛擬辦公室runtime。本輪因此為PARTIAL_REVIEW，文件研究完成不等於端到端運作驗收完成。

# PCS-ARCH-001｜09 Token 與營運成本評閱

- **評閱模式**：READ_ONLY／PLAN_ONLY。僅檢視選定靜態匯出與在本機本報告寫入；不修改任何Repo、分支、Issue、PR、Commit、Bot、排程、平台權限或外部整合，不執行工程測試／CI、派工、訊息、部署、採購或LLM付費Token測試。
- **固定來源**：`xk2022/personal-chief-of-staff` main `61a9c99f279882eee8c10d3a359fbd47a526294d`，Tree `b89247206b8c23e87aefd57405dd43531865f42a`；66份選定快照的Git blob一致性由既有 `evidence/source-integrity.json` 記錄。原始匯出額外EOF已由主評閱者在匯出副本校正；下列僅採校正後穩定資料，不沿用先前多一換行的數字。
- **量測範圍**：29份明列制度／角色／範本／schema，加17份狀態JSON的大小及必要排程欄位彙總。未打開既有日誌內容、個人Drive、信箱、日曆或平台Automation清單；不轉錄家庭成員、健康、地址、期限與財務實值。統計不表示29份制度必須每次全讀，更不是全部Repo大小。
- **觀察時間**：2026-12-14 15:36:31 UTC。以下數字是**靜態文件量測**，不是PCS產品實際上下文、喚醒、耗時、Token或帳務觀測。此評閱代理的工具能力也不是Alfred／Grok Bot具備同樣權限的證據。

## 結論

現行文件已有直接找Owner、規則不重讀、一次交接、原窗口單一回覆與異動才更新快照等節流機制；主要固定負擔來自每個新代理明文啟動必讀四份協定，以及把長制度整檔載入的實作方式。四檔合計 **25,899 UTF-8 bytes、15,024 Unicode codepoints、210非空白行**。若每個邏輯角色都成為隔離且沒有已驗證快取的新LLM執行，同一底座可能重複注入；文件不能證明平台實際有這種重複，亦不能證明共享快取已存在。

17份狀態JSON共 **10,148 bytes／8,434 codepoints／334非空白行**，包含13筆排程文件條目（9筆自述enabled、4筆自述paused），**實際註冊／執行中的Automation數量、實際Token與成本均UNKNOWN**。3D辦公室應把它們顯示為有來源時間的快照；不得把圖示顏色、`idle`、`last_run`空值或`token_risk`字串冒充heartbeat、健康探測、正式啟用證據或實測零成本。

## 1. 明文要求與載入語意

| 事實／限制 | 固定來源（版本／行） | 對成本與UX的含意 |
| --- | --- | --- |
| 四份協定每代理啟動必讀；入口另依路由確認Owner、權限及角色卡 | [README.md:108](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/README.md#L108)；[ROUTING.md:64](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/ROUTING.md#L64) | 這是明文固定底座，不能為省Token自行省掉隱私／升級規則；「啟動只讀四檔」也不代表完成任務不需角色或授權。 |
| 啟動已讀四檔不用重讀；角色明確只讀該卡及必要規則，天使README只在協調／背景時讀 | [ROUTING.md:3](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/ROUTING.md#L3)、[ROUTING.md:65](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/ROUTING.md#L65)；[chief-of-staff.md:52](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/chief-of-staff.md#L52) | 可按固定Commit／檔案Hash確認已持有規則，做條件載入；不等於平台自動記憶／prefix cache已實作。 |
| 單一成果唯一Owner；可直接找主責，兩成果才拆派 | [README.md:22](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/README.md#L22)；[ROUTING.md:7](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/ROUTING.md#L7)；[internal-angel/README.md:102（v2.0）](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/internal-angel/README.md#L102) | 三層可視化指揮鏈是責任標示，不能直接換算成三次Bot或LLM呼叫。明確簡單需求可零角色轉交。 |
| 白天使仍有完整營運制度；不是每個Task都需Campaign | [白天使Task細則:18（v2.0）](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/internal-angel/governance/task-lifecycle.md#L18)、[internal-angel/governance/task-lifecycle.md:48](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/internal-angel/governance/task-lifecycle.md#L48) | 需先區分單次資訊／正式追蹤Task／Campaign，再選相應材料；不能自行取消正式Task的必要欄位與驗收。 |
| 黑天使保留v2草案，但不列日常前置 | [external-angel/README.md:14](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/external-angel/README.md#L14)、[external-angel/README.md:18](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/external-angel/README.md#L18)；[ROUTING.md:68](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/ROUTING.md#L68) | 整檔讀APEX README會把已明示非日常要求的歷史草案一併送入模型，增加上下文和優先級混淆。 |
| 私人進度查詢只讀獲准狀態；資料可讀不等於可轉交或可操作 | [protocols/permission-matrix.md:19](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/protocols/permission-matrix.md#L19)、[chief-of-staff.md:31](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/chief-of-staff.md#L31) | 主動性受來源／目的／接收者約束，不能用降低喚醒成本為由抓取所有信件、日曆、健康或公司資料。 |

## 2. 可重現的靜態量測

### 2.1 定義與限制

`UTF-8 bytes = len(path.read_bytes())`；`Unicode codepoints = len(bytes.decode('utf-8'))`（含換行、Markdown、表格、Mermaid及emoji codepoints；不是使用者可見字素）；`非空白行 = sum(bool(line.strip()) for line in text.splitlines())`。每個readset以檔案路徑去重，相同檔只計一次。沒有讀者／模型端的tool envelope、系統提示、對話歷史、回傳資料、私有來源或回答Token。

本機查核 `importlib.util.find_spec('tiktoken')` 為False；沒有安裝tokenizer、下載字典、呼叫LLM或付費count API。因此**不報精確Token數**。若僅需敏感度估計，可暫用 `ceil(codepoints/4)` 至 `ceil(1.5×codepoints)` 作未校準的示例區間（例如四檔約3,756–22,536 token-equivalent）；它不是可靠上下界或用量保證，不得用作KPI、帳單或效益百分比。真實tokenizer、model、長歷史、工具回傳及快取計價可能讓實際數值落在區間之外。決策優先用下列可重算bytes／codepoints。

### 2.2 選定Readset量級

這些是根據規則可構造的**整檔讀法情境**，不是現有平台執行軌跡或最小權限證明。它們不包含個案原始資料、實際Campaign紀錄、協作角色卡及公司側文件的額外payload；不把未選入快照的檔案說成全Repo不存在。

| 情境 | 不重複檔數 | UTF-8 bytes | Codepoints | 非空白行 |
| --- | ---: | ---: | ---: | ---: |

| B0｜明文啟動必讀四檔 | 4 | 25,899 | 15,024 | 210 |
| E0｜B0＋入口、路由及權限整檔 | 7 | 53,708 | 30,179 | 415 |
| S1｜單次晚餐、生活Owner、保守整檔冷啟動 | 9 | 74,970 | 41,818 | 615 |
| S2｜另需新營養交付之雙Owner冷讀 | 11 | 90,190 | 49,583 | 738 |
| H1｜持續健康追蹤之核心冷讀 | 11 | 88,416 | 50,481 | 740 |
| H2｜健康追蹤＋完整白天使營運規則 | 14 | 139,147 | 79,254 | 1,329 |
| C1｜通用Campaign建模／結案核心規則 | 16 | 165,465 | 95,496 | 1,722 |
| D1｜公司D查進度之PCS側保守冷讀 | 11 | 81,658 | 45,852 | 706 |
| W1｜規則已持有，只增生活角色卡 | 1 | 9,803 | 4,630 | 94 |
| W2｜規則已持有，只增健康／狀態／週報三檔 | 3 | 23,249 | 13,293 | 219 |

- B0＝identity／communication／privacy-and-security／escalation；E0＝B0＋README＋ROUTING＋permission-matrix。
- S1＝E0＋白天使責任矩陣＋生活角色卡；S2再加健康卡與交接單（僅當確有新的營養交付需求）。
- H1＝E0＋白天使責任矩陣＋健康卡＋全局Task規則＋全系統週報範本；H2再加白天使README、白天使Task細則及營運週報範本。
- C1＝E0＋白天使責任矩陣＋生活Owner卡＋全局Task規則＋白天使README／Task細則／Campaign協定／Campaign範本／Campaign週檢範本＋交接單。實際Campaign資料與其他Owner卡另計。
- D1＝E0＋黑天使責任矩陣＋企業介面卡＋全局Task規則＋交接單；僅算PCS一側。公司權責文件、Issue及版本證據另計，不套用私人Task ID到公司工單。
- W1／W2是假設底座及權限已在同一合適上下文、版本未變時的增量**文件**；如果角色卡亦已持有且未變，更可能無新規則文件；實際資料讀取與推理成本仍非零，快取命中及計費未驗證。

### 2.3 每份被量測文件（本表本身不含來源個人實值）

| 路徑 | UTF-8 bytes | Codepoints | 非空白行 |
| --- | ---: | ---: | ---: |

| `README.md` | 11,587 | 6,475 | 90 |
| `ROUTING.md` | 8,640 | 5,372 | 70 |
| `chief-of-staff.md` | 9,032 | 4,311 | 77 |
| `protocols/identity.md` | 3,030 | 1,540 | 36 |
| `protocols/communication.md` | 16,002 | 9,587 | 107 |
| `protocols/privacy-and-security.md` | 4,750 | 2,770 | 39 |
| `protocols/escalation.md` | 2,117 | 1,127 | 28 |
| `protocols/permission-matrix.md` | 7,582 | 3,308 | 45 |
| `protocols/task-lifecycle.md` | 7,702 | 5,092 | 89 |
| `templates/agent-handoff.md` | 2,053 | 1,073 | 30 |
| `templates/weekly-review.md` | 2,380 | 1,509 | 37 |
| `templates/briefing-run-record.md` | 592 | 288 | 8 |
| `internal-angel/README.md` | 19,383 | 9,958 | 220 |
| `internal-angel/governance/responsibility-matrix.md` | 11,459 | 7,009 | 106 |
| `internal-angel/governance/task-lifecycle.md` | 25,607 | 14,917 | 270 |
| `internal-angel/governance/campaign-protocol.md` | 12,890 | 7,101 | 132 |
| `internal-angel/departments/life-steward.md` | 9,803 | 4,630 | 94 |
| `internal-angel/departments/health-coach.md` | 13,167 | 6,692 | 93 |
| `internal-angel/campaigns/README.md` | 24,588 | 15,150 | 227 |
| `internal-angel/campaigns/campaign-template.md` | 16,721 | 11,178 | 253 |
| `internal-angel/templates/weekly-ops-report.md` | 5,741 | 3,898 | 99 |
| `internal-angel/templates/campaign-review.md` | 6,139 | 4,359 | 113 |
| `internal-angel/state/dashboard-schema.json` | 5,764 | 5,654 | 243 |
| `internal-angel/state/campaign-schema.json` | 7,446 | 7,266 | 325 |
| `external-angel/README.md` | 27,549 | 14,250 | 286 |
| `external-angel/business-interface.md` | 4,696 | 2,437 | 40 |
| `external-angel/governance/responsibility-matrix.md` | 13,499 | 7,071 | 132 |
| `external-angel/governance/cross-system-protocol.md` | 18,461 | 10,562 | 194 |
| `state/bots/README.md` | 2,288 | 1,596 | 37 |

### 2.4 必讀四檔Hash

以下Hash可用以重核靜態量測；這不是平台prompt-cache鍵或快取成功證據。

| 路徑 | SHA-256 |
| --- | --- |

| `protocols/identity.md` | `f5ee015a9a17c1f509febf60b7be3c0209a1e275c91755eff2bb9b09da16f4d5` |
| `protocols/communication.md` | `03a405e8ae55f35d07a0862a1a7b4f883133b08b1e6b00bb1b1081f53ed45b1e` |
| `protocols/privacy-and-security.md` | `726d9cf945f88106683ecf24aad89763488da611b6e018ecd0f5f67445aaddd3` |
| `protocols/escalation.md` | `518f9ce7da06aa366a4e0a488d52c11ac42aaa6ed563c25766f37cc132346a16` |

### 2.5 重算方式（僅示例，不新增執行排程）

```python
from pathlib import Path
root = Path("/workspace/pcs-arch-001/evidence/snapshot")
paths = ["protocols/identity.md", "protocols/communication.md",
         "protocols/privacy-and-security.md", "protocols/escalation.md"]
rows = []
for name in dict.fromkeys(paths):
    raw = (root / name).read_bytes()
    text = raw.decode("utf-8")
    rows.append((len(raw), len(text),
                 sum(bool(line.strip()) for line in text.splitlines())))
print(tuple(sum(row[i] for row in rows) for i in range(3)))
# 固定快照的B0結果：(25899, 15024, 210)
```

## 3. 四種模式的文件／角色／營運量級

「轉交」只指文件制度中可合理需要的邏輯Owner移交，不是已發生的Bot訊息或LLM呼叫數；同一模型可套多角色規則，多個Bot亦可能各冷啟動，現況未量測。讀取檔數同樣不是HTTP／MCP呼叫次數，工具可批次或有快取。

| 模式 | 合理最短與必要升級／協作 | 文件讀集參照 | 邊際資料與紀錄 | UX停手線 |
| --- | --- | --- | --- | --- |
| 單次晚餐建議（不改既有營養基準、不購買） | 明確生活成果可直接Owner，0次角色轉交；歸屬不清經SEREN／Alfred才可能1–2次。若另需新營養基準才新增健康Owner一次指定交付。不是每餐必須三層Bot串行。 | S1；有新專業營養交付才S2。入口與Owner已知則可用既持有版本＋必要段落，不自訂豁免必讀。 | 只讀本次明確食材／限制；純資訊草稿不擴成Campaign。正式任務及紀錄義務依原規則判定，不虛構已採買／已食用／已驗收。 | 回覆一次、列料理可行性，不把未授權採買／醫療判斷混入。 |
| 持續健康追蹤 | 專業Owner可直接承接0次轉交；週報向SEREN彙整／跨生活交付，可能增加1–2個有明確輸入的邏輯移交。醫療急迫事項不等內部層級。 | H1核心；需要營運／正式追蹤細則才H2。已持有規則以W2或更小增量為可能，而非每週重讀整套制度。 | 僅本次授權時窗的必要健康變化；詳細個資保留原授權空間，摘要引用受控證據。週報不可被當無上限掃描Drive的授權。 | 不自動問健康以外資料、不對未驗資料寫趨勢；「無新訊」與「無權讀取／未執行」分開。 |
| 跨部門Campaign | 至少明確Campaign Owner與各成果Owner；單一子Task可0移交，週檢與多Owner驗收可產生2–4個邏輯交付／協調，必要更高衝突另計。制度六步結案不是六次LLM必呼叫。 | C1規則16檔；相關Campaign記錄、協作卡與外部權威證據另計。此量級無法當固定每次成本。 | 只取里程碑、依賴、風險與變更；L3明細不因Campaign聚合而搬入Repo。可能多檔更新與一個彙整結果，不能讓全體Bot每日重述同表。 | 先確認需求與成功定義，將協作當有界交付，不為格式建立空工作或對稱治理。 |
| 公司D：獲准查公司進度／來源差異 | 只讀狀態有資料授權時可不派工；若需原權責人釐清，按企業介面1次必要查證／轉譯，不能藉「查進度」新建工單、轉工程或重做驗收。 | D1僅PCS側；公司原工單、權威索引及實際ref為額外定向讀取，不是全庫程式掃描。 | `evidence/case-d-readonly.json` 已明示目前評閱工具可讀不代表Alfred讀權；來源ref差異不等於已部署／已核准。只帶版本／時間／證明範圍與差異。 | 不以較新摘要替代原證據、不將本次分析代理的成功GET宣稱Bot已連通；不觸發正式公司派工。 |

依據：[ROUTING.md:3](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/ROUTING.md#L3)、[ROUTING.md:29](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/ROUTING.md#L29)、[ROUTING.md:77](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/ROUTING.md#L77)、[internal-angel/README.md:110](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/internal-angel/README.md#L110)、[Campaign協定:159（v2.0）](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/internal-angel/governance/campaign-protocol.md#L159)、[protocols/task-lifecycle.md:85](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/protocols/task-lifecycle.md#L85)、[protocols/permission-matrix.md:19](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/protocols/permission-matrix.md#L19)、[external-angel/business-interface.md:11](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/external-angel/business-interface.md#L11)。

## 4. 異動回寫、角色跳轉與平台耦合

### 4.1 回寫的固定負擔與條件負擔

現行 [communication:79（v0.6）](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/protocols/communication.md#L79) 已把回寫收斂到重要決策、卡住交接、成果／驗收，日常小步驟不另寫；[protocols/communication.md:81](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/protocols/communication.md#L81) 要求原工單留詳細證據、每日檔僅索引／必要摘要；[communication:109（v0.8）](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/protocols/communication.md#L109) 狀態JSON僅異動更新。這些是應保留的節流規則，不應再解讀為「每則訊息都寫日誌、狀態與週報」。

一筆**確有重要狀態變更**的工作，依適用情形可能觸及：①獲准原任務紀錄，②當日共享索引，③該Owner狀態JSON，④若為定時簡報則append簡報執行列（[templates/briefing-run-record.md:3](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/templates/briefing-run-record.md#L3)）。這是1–4個邏輯紀錄位置的情境範圍，不是每件事硬要四檔，也不是四次Commit／Push。具相同授權Repo／分支與Owner邊界時，可提議同批保存必要異動；跨私人／公司Repo或不同寫入權不能為減少工具呼叫而混寫。純進度詢問與無狀態變化可以沒有寫入。本次評閱全部不寫。

多人append同一日期檔仍可能形成Git競爭。[protocols/communication.md:85](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/protocols/communication.md#L85)、[protocols/communication.md:107](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/protocols/communication.md#L107) 各規定保存前pull及push拒絕後一次重試；只在實際發生競爭時才有這筆邊際成本，不能虛報已出現衝突率。每個Bot自有JSON降低同檔競爭，但沒有證據表明runtime會將日誌、狀態與工單合併成一次寫入。公司側的狀態回寫由具權公司角色負責，私人Bot不代寫（[protocols/communication.md:81](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/protocols/communication.md#L81)）。

### 4.2 訊息與角色跳轉

[protocols/communication.md:63](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/protocols/communication.md#L63) 明定原窗口一次彙整，[protocols/communication.md:74](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/protocols/communication.md#L74) 要求單向一次講清楚、不互回客套確認；[templates/agent-handoff.md:9](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/templates/agent-handoff.md#L9) 的Task ID／Objective／Scope／Constraints／Approval／Expected Output／Evidence足以構成有界交接包。若實作仍複製整段歷史、重新載入所有規則、每層另回覆使用者，成本與注意力負擔屬實作違反或未落實現行節流，而非制度必然要求。自驗＋週抽查可避免為每個低風險成果增加一位驗收Bot，但沒有證據不得跳過必要驗收（[protocols/task-lifecycle.md:40](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/protocols/task-lifecycle.md#L40)）。

### 4.3 平台中立原則與Grok實作附註

README宣稱可跨平台（[README.md:3](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/README.md#L3)），chief-of-staff要求角色先於工具、換平台不擴權（[chief-of-staff.md:30](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/chief-of-staff.md#L30)）。然而 `GPT:`／`/img`／`/codex`、時間戳輸出目錄、瀏覽器交接、Box登入環境與ChatGPT介面仍出現在日常協定（[ROUTING.md:85](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/ROUTING.md#L85)、[protocols/communication.md:35](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/protocols/communication.md#L35)、[external-angel/business-interface.md:41](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/external-angel/business-interface.md#L41)）。文件已註明gpt-relay目錄是當前Grok實作附註，不能把該路徑當所有平台都實際具備的目錄、可連線能力或公司工程授權。

成本來源包括跨工具摘要／文件複製、帳號範圍核對、產物路徑轉換及人類複製切換，不應為「省跳轉」而繞過去識別化與公司入口。可規劃一個平台中立交接契約（來源ref、任務／範圍、授權依據、資料分級、Expected Output與證據），把Grok UI／gpt-relay／CLI路徑留在明確的adapter說明；本報告不改文件、工具權限、Bot設定或既有交接路徑。

## 5. 狀態JSON、排程文件與虛擬辦公室資料面

### 5.1 量測與真實性界線

[state/bots/README.md:5（v0.8）](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/state/bots/README.md#L5) 列17個slug，[state/bots/README.md:37](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/state/bots/README.md#L37) 定義routines範例欄位。這17個檔案不表示17個常駐程序、17個獨立模型、17次排程喚醒或17份有效平台權限。

| 靜態觀察 | 數量／內容 | 可證明與不能證明 |
| --- | --- | --- |
| 狀態JSON | 17份；10,148 bytes；8,434 codepoints；334非空白行 | 可作快照讀量；未驗證3D前端是否實際載入。 |
| 頂層status | pending_approval 2、idle 15 | 文件自述，不是進程heartbeat、即時空閒率或工作已驗收。 |
| routines條目 | 13筆；自述enabled 9、paused 4 | 是**文件條目數**；實際registered/enabled Automation數UNKNOWN。 |
| trigger_type | recurring_cron 6、one_off_cron 6、webhook 1 | 是文件分類；未連平台核對到期／刪除／停用／遷移或執行者。 |
| 狀態×類型 | enabled recurring 3、enabled one-off 5、enabled webhook 1；paused recurring 3、paused one-off 1 | 不可把所有enabled one-off都當未來會再執行，也不可當作有6筆目前活躍定期排程。 |
| token_risk | active_recurring 3、one_off 5、paused_zero 4、idle_zero 1 | 作者標籤，不是用量量測；paused／webhook idle是否零計費未查。 |
| last_run | 有值4、null 9 | 有值仍需原執行證據；null不能推定失敗、從未執行或沒有成本。 |
| 平台Automation／原生執行及帳務 | UNKNOWN／未查詢 | 本案未要求操作性核查；未讀私人信箱、日曆或Automation，不能補成已驗。 |

上述分類由JSON欄位計數，不輸出tasks標題、私人內容或排程文案。即使JSON routine ID沒有重複，也不能證明用途相同的新舊排程沒有並存；遷移需由具權者核對一次來源與接手者（[chief-of-staff.md:33](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/chief-of-staff.md#L33)、[chief-of-staff.md:43](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/chief-of-staff.md#L43)），本次不執行。

### 5.2 資料面模型與輪詢成本

依 [protocols/communication.md:102](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/protocols/communication.md#L102)–[protocols/communication.md:111](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/protocols/communication.md#L111)，設計意圖是「各Bot有異動→更新自己JSON；辦公室／Alfred單點取得快照」，**不是**定時喚醒全體Bot生成heartbeat。`updated_at`只反映最後一次快照修改，無TTL、時鐘來源驗證、平台狀態一致性證明、renderer的讀取／快取／輪詢程式或變更事件實證。此快照檔時間在觀察時約12–32小時以前，只是年齡，不代表已失效或仍可信；沒有已核准TTL，不能自行標即時在線／離線。

靜態畫面刷新若只是讀Git／快取JSON，未必需要任何LLM，但仍可能產生HTTP請求、服務與權限成本；若以17個Bot各發一問來刷新，才會引入Bot喚醒與四檔冷啟動風險。兩者應分開驗證，不能由本報告測算就宣稱現有辦公室已採其中一種實作。一次Git拉取與17份JSON是文件建議的資料方式，不保證前端現況只產生一次網路請求。

計畫上可分開三個時間：source_updated_at、snapshot_fetched_at、rendered_at，UI顯示「快照／待同步／未驗」，stale只作資料新鮮度，不自創Task狀態。要獲得真正即時presence／queue depth／last successful execution，必須另有平台官方讀取API、角色最小權限與可追溯來源；不能靠avatar顏色或repo最後commit代替。

## 6. 固定成本、邊際成本及可比較的計畫方案

在沒有實際metering前，只用下面的成本模型，不填造單價或節省百分比：

`每次處理量 ≈ 必要規則底座 + 本次角色／專業增量 + 取得的最小授權資料 + 交接／驗收摘要 + 回覆 + 工具與歷史封裝`。

若有N個隔離新代理且各自必讀B0，規則重送量可表示為 `N × 25,899 bytes`（其餘角色及數據另計）；若同一合適上下文已持有相同Hash的底座，邊際重讀可以減少，但**實際prefix-cache命中／可持有多久／是否仍計費UNKNOWN**。同一對話上下文仍可能隨輪次增長，不能把不重新GET檔案等同不再輸入模型Token。

| 成本項 | 固定／邊際 | 建議（僅PLAN） | 需要的實證／權限 |
| --- | --- | --- | --- |
| 四檔規則底座 | 每新上下文固定；規則變更才重新讀 | 記錄來源Commit＋規則Hash；同一任務沿用已讀且未變版本，不把全文透過每層再轉貼 | 平台上下文／快取實證；授權與帳號狀態不可僅靠舊cache沿用 |
| 角色與制度 | 依本次成果增量 | 唯一Owner優先，讀所屬責任矩陣及必要卡；不全載兩翼、所有Campaign或APEX草案 | 固定readset trace與來源版本；不省掉必要安全規則 |
| 個案資料 | 依變化與本次時間窗 | 優先task ref＋改變欄位／摘要；L3明細留原授權來源，不用聊天逐輪複製 | 資料範圍／新鮮度／接收目的與可讀權；不能廣掃個人帳號 |
| 角色跳轉 | 每個必要交付／衝突才增加 | 直接Owner、一次交接、單一窗口；跨公司入口保留去識別化 | 原窗口及權責來源；本評閱不實際派工或發訊 |
| 工作紀錄 | 重要異動才增加 | 原紀錄留詳細證據、共享日誌只索引；同一權限範圍可提議原子批次，不做重複全文同步 | 每個目的地與Owner寫入權核對；本案無寫入授權 |
| 辦公室刷新 | 非LLM快照傳輸 vs Bot喚醒必須拆開 | read-through cache／ETag／版本檢查；背景或未變資料不重取；不要刷新時逐Bot問進度 | 前端程式、實際HTTP／平台指標、有效讀權與源端限制；本次未知 |
| 定時簡報 | 每次trigger即可能有固定底座，無新訊也可能消耗 | 以原生run證據分開「已交付／無新訊／未驗」；不可用無通知推斷零執行 | [templates/briefing-run-record.md:3](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/templates/briefing-run-record.md#L3)；本次不查或改排程／信箱 |

## 7. 有界預算建議（未核准、未實作，非正式KPI／配置）

1. **資料預算先於Token價格**：可先觀察S／H／C／D四類的實際readset、來源Hash、工具回傳bytes、邏輯交接數和可見重覆輸出；只有資料齊才評平台tokens、latency與費用。不要把本次內部評閱工具的量測當PCS平台telemetry。
2. **冷啟動預算**：以B0四檔25,899 bytes為固定參照；任何額外整份README、角色卡、Campaign／audit應有本次目的。提議「簡單單成果預設1位Owner、不預載Campaign／兩翼全部卡；增加第2Owner附第二成果或專業輸入理由」作設計警戒，不是禁止必要安全協作或新授權。
3. **交接包預算**：候選可試行一份機器／人均可讀摘要，目標約1,000–2,000 codepoints，超過時保留必要安全欄位並用有權讀取的固定ref承載詳情；這是待測試的UI／資料設計目標，不是Token上限、不能為守字數刪除授權、資料分級或證據。
4. **來源／歷史預算**：單次追蹤優先該Task最新有效狀態、增量與必要原證據；不預設讀全個人Drive、全信箱、全日曆或所有歷史日誌；無讀權時明示缺口而不是加大掃描。
5. **辦公室輪詢預算**：只有在可見畫面且具有效只讀來源時，才考慮一次批次資料面刷新；可提議30–60秒UI快取／未變以ETag避免內容重取、頁面隱藏停止或改手動。此值是**未核准的介面傳輸候選**，不是Bot喚醒排程、不是已啟用設定，也不是Task完成SLA。來源JSON沒有heartbeat承諾，即使每30秒拉取舊JSON仍不會得到30秒新鮮的事實。
6. **快照新鮮度預算**：可由使用者按工作性質選明示source age／到期提示，不直接把統一24h或任何自定TTL當正式狀態規則；若需即時資料，先完成源端證據與權限設計而非提高Bot輪詢頻率。
7. **帳務預算**：取得各平台原生、同一候選與同一任務類型的合法metering後，才試算成本。訂閱存在不代表邊際0元，idle_zero／paused_zero不是計費證據；本輪實際Token、美元／台幣單價、每Bot成本、每任務節省率均UNKNOWN。

## 8. 暫時發現編號（由主評閱者統一去重）

| 暫時ID | 判定／重要性 | 證據 | 計畫性改善與限度 |
| --- | --- | --- | --- |
| COST-N01 | 中：啟動必讀帶入較大的共用communication，四檔固定底座25.9KB | [README.md:108](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/README.md#L108)；communication共16,002 bytes，Icon段113–146行4,109 bytes／2,931 codepoints | 可規劃核心強制規則與UI附錄界線，保留必讀安全／權限；本案不修正文，不聲稱已節省任何百分比。 |
| COST-N02 | 中：懶載入有明文，但沒有平台端版本／快取／重讀實證 | [ROUTING.md:3](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/ROUTING.md#L3)、[ROUTING.md:64](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/ROUTING.md#L64) | readset＋Hash與增量資料參照；快取內容僅制度／有權範圍，不跨帳號保留個資或授權。 |
| COST-N03 | 中：簡單建議、正式Task、Campaign的實作分級若混用，可能載入巨大白天使治理／範本 | [internal-angel/governance/task-lifecycle.md:48](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/internal-angel/governance/task-lifecycle.md#L48)、[internal-angel/governance/task-lifecycle.md:73](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/internal-angel/governance/task-lifecycle.md#L73)；C1規則165,465 bytes | 明確判斷工作形態並載入適用層，不用「簡單」名義擅自免除正式Task證據／17欄位。 |
| COST-N04 | 中：同一重要事件有多個合法紀錄位置，批次原子性／衝突成本未驗 | [protocols/communication.md:79](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/protocols/communication.md#L79)、[protocols/communication.md:85](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/protocols/communication.md#L85)、[protocols/communication.md:107](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/protocols/communication.md#L107) | 詳細證據只一處、索引連結其他視圖；不混寫私人與公司權限。 |
| COST-N05 | 高（誠信界線）：9筆文件enabled與token_risk字串不能證實平台排程／零成本 | [state/bots/README.md:37](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/state/bots/README.md#L37)、[protocols/communication.md:108](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/protocols/communication.md#L108) | 顯示來源、觀察範圍、未驗；不查私人排程本身也不擅自停用任何任務。 |
| COST-N06 | 中：辦公室快照無heartbeat／TTL語意，頻繁拉取不會讓源資料自動變新 | [protocols/communication.md:109](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/protocols/communication.md#L109)–[protocols/communication.md:111](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/protocols/communication.md#L111) | 資料面讀取與Bot喚醒分離，顯示source_age／未知；輪詢頻率與傳輸成本先有實測。 |
| COST-N07 | 中：跨平台原則仍帶Grok relay/UI/路徑交接耦合，增加重包與使用者切換成本 | [chief-of-staff.md:30](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/chief-of-staff.md#L30)、[ROUTING.md:85](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/ROUTING.md#L85)、[external-angel/business-interface.md:42](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/external-angel/business-interface.md#L42) | 中立交接契約＋平台adapter候選；不把資料可讀或訂閱存在當可執行權。 |
| COST-N08 | 低至中：週報多層彙整仍可能重抄同一健康／生活結論 | [internal-angel/departments/life-steward.md:87](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/internal-angel/departments/life-steward.md#L87)、[internal-angel/departments/health-coach.md:83](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/internal-angel/departments/health-coach.md#L83)、[protocols/communication.md:63](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/protocols/communication.md#L63) | 摘要一次形成、按ref彙總，維持各Owner及授權，無需逐角色重發使用者。 |
| COST-N09 | 高（隱私界線）：降低Token不能靠擴張資料抓取／跨域快取 | [protocols/permission-matrix.md:17](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/protocols/permission-matrix.md#L17)、[protocols/privacy-and-security.md:34](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/protocols/privacy-and-security.md#L34)、[internal-angel/governance/campaign-protocol.md:166](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/internal-angel/governance/campaign-protocol.md#L166) | 所有資料讀取仍按本次目的／最小來源；私人細節與L3不進公司／Repo／成本報告。 |

## 9. 不可由此報告宣稱的結果

- 未驗證原生Bot Runtime、Grok工具權限、排程真的存在／啟用、mail/calendar/Drive讀權、公司寫入權、3D前端刷新程式、快取命中或實際心跳。
- 沒有跨Botdispatch／真實發訊、排程建立／修改、Repo寫入、平台權限驗證寫入、外部部署或採購。原實作程序的可執行性仍待獨立授權與證據。
- 本報告只做靜態量測與規劃分析；不給工程PASS、正式KPI、效率百分比、每月花費或每次任務Token精確值。未新增或解除任何治理授權。

# 05｜任務生命週期深度覆核

`PCS-ARCH-001`；READ_ONLY／PLAN_ONLY；固定main `61a9c99f279882eee8c10d3a359fbd47a526294d`／Tree `b89247206b8c23e87aefd57405dd43531865f42a`。本報告只分析文字規則，不改任務狀態、不建立Task ID、不dispatch、不寫任何Repo／平台。

## 結論

全局九態、證據門檻、Owner自驗＋每週抽查、Pending Approval與Blocked分責已相當明確。**真正未閉合的是Verified抽查失敗轉換**；每日四詞投影及交接範本舊例是較小的表達缺口。下列Mermaid將現行允許線與衝突線分開，虛線不是新增授權。

## 唯一權威與適用邊界

- [protocols/task-lifecycle.md:3](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/protocols/task-lifecycle.md#L3) 定義全局狀態唯一權威；[internal-angel/governance/task-lifecycle.md:11](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/internal-angel/governance/task-lifecycle.md#L11) 與:130–132明示SEREN細則從屬，不可另外創造狀態／轉換。
- 私人Task ID格式與角色縮寫已核定；[protocols/task-lifecycle.md:90](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/protocols/task-lifecycle.md#L90)、:106將適用範圍限私人管家，XK公司工單沿原公司編號。新角色縮寫待核定，不自行借用公司編號。
- [protocols/permission-matrix.md:45](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/protocols/permission-matrix.md#L45)區分核准與操作權。生命週期轉為In Progress或Executed，不構成付款、外發或公司操作權。
- [protocols/task-lifecycle.md:85](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/protocols/task-lifecycle.md#L85)：進度看原始執行證據；核准／正式驗收看權責紀錄。總覽及state快照只是入口，不取代底層證據，也不證明平台runtime已部署。

## 現行九態與最低證據

| 狀態 | 最低證據／限制 |
| --- | --- |
| Received | 指令來源與時間；不等於已派工。 |
| Routed | 明確唯一主責及派工對象／時間；交接不等於操作授權。 |
| In Progress | 開始處理紀錄或狀態異動；不能提前做待核准動作。 |
| Pending Approval | 等董事長決策／授權及待決內容；只有受該決策影響的部分停手。 |
| Executed | 動作已完成與執行產出；不能因已交辦或寫摘要而補認。 |
| Verified | 對照Expected Output與原目標核對通過，有驗收者及證據。 |
| Closed | 已驗收，必要原紀錄／證據可追溯並完成歸檔；日誌僅索引或必要摘要。 |
| Blocked | 無法繼續且不是等董事長決策；說明缺什麼、等誰及影響。 |
| Cancelled | 有明確取消授權、來源與時間；保留歷史，非刪除任務。 |

來源：[protocols/task-lifecycle.md:7](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/protocols/task-lifecycle.md#L7)–22、80–86。`Overdue`在SEREN [internal-angel/governance/task-lifecycle.md:213](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/internal-angel/governance/task-lifecycle.md#L213)–215明確是期限警示，不是第十個狀態。Bot頂層working／pending_approval／idle是可用性／工作快照，不應直接取代task.status的九態。

## 允許轉換表：現況不是建議稿

| From | 現行允許To |
| --- | --- |
| Received | Routed、Pending Approval、Blocked、Cancelled |
| Routed | In Progress、Pending Approval、Blocked、Cancelled |
| In Progress | Pending Approval、Executed、Blocked、Cancelled |
| Pending Approval | Routed、In Progress、Executed（先完成核准與動作且有證據）、Blocked、Cancelled |
| Blocked | Routed、In Progress、Pending Approval、Cancelled |
| Executed | Verified、In Progress（驗收未過）、Blocked |
| Verified | **只有Closed** |
| Closed | 無；終態 |
| Cancelled | 無；終態 |

權威：[protocols/task-lifecycle.md:24](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/protocols/task-lifecycle.md#L24)–36；SEREN複寫於:159–169。原Mermaid只畫主流程與部分例外，不能因簡圖省略箭頭就自創轉換；判定須回到完整表與驗收條文。

## 生命週期與抽查失敗衝突圖

```mermaid
flowchart TD
    R[Received] --> Rt[Routed]
    Rt --> I[In Progress]
    I -->|需核准的部分| P[Pending Approval]
    P -->|核准後依實際進度| I
    P -->|已完成動作且有證據| E[Executed]
    I -->|完成動作且有證據| E
    E -->|Owner核對通過| V[Verified]
    E -->|第一次驗收未過：已允許| I
    E -->|第二次未過：已允許| B[Blocked並升級]
    B -->|條件解除| I
    V -->|現行表唯一出口| C[Closed：終態]
    R --> X[Cancelled：終態]
    I --> X
    P --> X
    V -. 每週抽查 .-> S{已Verified成果抽查}
    S -->|通過並有紀錄| Keep[保留驗收證據]
    S -. 不符視同驗收未過 .-> Gap[衝突：Verified沒有失敗出口]
    Gap -. 條文要求第一次退回但表未允許 .-> I
    Gap -. 條文要求第二次受阻但表未允許 .-> B
    C -. SEREN已結案補正另有規則 .-> Preserve[保留原Closed與證據；重大錯誤呈Alfred]
    style Gap fill:#ffe0e0,stroke:#b00020
```

實線表示來源已明定的轉換／程序；**虛線是抽查規則與狀態表之間的衝突或旁支程序，不是本輪核准新edge**。本圖未宣稱所有task皆需走Pending Approval，也未把取消權交給任意Agent。

## F02：為何是實際文字衝突

1. 全局:34只允Verified→Closed。
2. 全局:43說每週抽查已驗收任務；不符視同驗收未通過。
3. 全局:47–48強制第一次退In Progress、第二次Blocked並升級。SEREN:195、201–202重複相同要求。
4. 因抽查對象已在Verified，規則要求的失敗處置不能由現行表完成。這與Executed驗收失敗（已有edge）不同，也不能靠把Verified悄悄寫成Executed規避。
5. Closed屬終態；SEREN:226–230要求保留原Closed證據，需補正／新需求時用關聯新任務並重大錯誤呈報。此規則不能倒推Verified已有退回權。

判定：**CONFIRMED（文字規則衝突）**。未查到任務執行器或實際抽查紀錄，因此不宣稱系統已發生非法轉態。

最小待核定方向：在唯一全局文件定義`sampling_failed`事件適用Verified、第一次／第二次次數如何沿原Task追溯、是否容許回退及如何保留驗收歷史；若採其他方案，也須明確替代衝突條文。下級只引用，不再複製表格。本輪只提設計，不選定或實施新規則。

## F01：四種不同資料語意應分開

| 視圖／欄位 | 現況 | 本輪判讀 |
| --- | --- | --- |
| task.status | 全局九態 | 唯一生命週期。 |
| 對使用者的執行標籤 | 已交辦／已執行／已驗收／待核 | 全局:71–78與communication:48–55已一致；待核須分Pending Approval／Blocked。 |
| daily表格狀態 | 已完成／進行中／待核准／卡關 | communication:90另限四詞，未完整說明如何投影Received／Executed／Verified／Closed／Cancelled。尤其已完成不可無條件等同Verified或Closed。 |
| bot頂層status | working／pending_approval／idle | communication:108作工作快照用途；不能與task.status一對一視為同欄。 |

PR24新增communication:80及全局:85–86，已要求交付與驗收分開、版本／環境／核准來源分層，減少混用風險；但沒有完成daily投影表。因此F01確認的是**文件映射缺口**，不是全局九態缺失，也不是daily四詞本身違規。

未來最小方案是daily仍只留索引／必要摘要，直接指向權威task狀態及其證據；若保留四詞就定清楚投影與歧義處理，不為daily新建另一個狀態流程。本輪不改表、不新增欄位或表單。

## 交接、回寫、備援與結案

- 全局模板有9個核心欄位，交接與操作授權分離；[templates/agent-handoff.md:15](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/templates/agent-handoff.md#L15)的Approval欄雖採生命週期詞，不能把In Progress當成批准付款／外發。現有說明已明確交接不構成該授權。
- **GOV-N01**：模板:23仍寫角色縮寫待定，與全局:90–108已核定表不一致；只需未來最小合成範例同步，不需新配號。
- [protocols/communication.md:63](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/protocols/communication.md#L63)–65的原窗口與指定備援：代查／代整理限既有權限，移交執行需既定等待條件加使用者點名特定一筆，不因時間到自動接管；沿原紀錄、單一回覆窗口，恢復後不重做。這是文字規則，未驗證平台具備技術去重。
- communication:79–81及全局:15要求關鍵時點回寫原紀錄，不重抄成果；日常小步驟／狀態無變不另寫。PR24不授權新增正式狀態、編號或管理體系。
- 缺證據或無權讀取時，全局:86要求分開標原因、不重派／重開；這不與SEREN對Closed新工作／重大補正的專用關聯任務規則自動構成衝突，因適用事件與任務範圍不同。
- Pending Approval只限尚待決部分，不應阻擋其他已授權且獨立的工作；Blocked只限具體不能繼續，不能因進度慢就標受阻。只讀任務的報告產出不等於授權派工或平台寫回。

## 驗收者、品質責任與發布證據

承辦角色自驗＋Alfred每週抽查是全局的明定模式，不把私人自驗硬套成公司獨立QA禁令。F07僅是chief-of-staff:21「未定義前只查格式」與實質抽查要求的語句張力；全局SSOT及chief:34的證據依據已確立。未來補清楚「不自訂分數」不等於只做格式審查即可，不需再造一個質量Gate。

PR24實際merge證實文件已進main；其body仍保留文件模擬驗收、Grok實測未驗之限制。本輪沒有啟動每週抽查、發訊、備援接手、任務狀態轉換或公司簽核測試。

## 下一階段只供審閱的驗收設計

1. 靜態檢查：全局表、Mermaid與SEREN引用不互斥；Closed與Cancelled終態保持明確。
2. 合成情境：正常自驗、Executed第一次／第二次失敗、Verified抽查失敗、Closed重大錯誤、部分Pending Approval、缺證據與無權讀取兩種來源差異。
3. 用同一原Task辨識碼保留執行／驗收／抽查事件與版本，避免把補證當新執行或重複計次；模板、daily與快照只提供必要索引。
4. 平台行為如送達、單一窗口與去重，待另案明確授權才做受控實測；本輪不測也不標PASS。

這些是PLAN_ONLY案例清單，不是已執行測試結果。與其他治理判讀的關係見 [04報告](04-governance-conflict-matrix.md)，機讀證據見 [governance-findings.json](../evidence/governance-findings.json)。

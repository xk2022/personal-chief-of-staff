# 04｜治理衝突與生效證據覆核

任務 `PCS-ARCH-001`；**READ_ONLY／PLAN_ONLY**。本報告是獨立本機分析，不是候選規範、正式核准、派工或平台runtime驗收。沒有修改任何Repository、PR、Issue、Commit、分支、Bot、排程或外部設定；只寫本任務reports/evidence。

固定來源 `xk2022/personal-chief-of-staff` main **`61a9c99f279882eee8c10d3a359fbd47a526294d`**，Git Tree **`b89247206b8c23e87aefd57405dd43531865f42a`**，public/default main。遠端GET與指定snapshot一致；tree未見AGENTS.md，不套用另一公司庫的AGENTS／公司B級門檻當作本庫規則。

## 結論

- 必須優先釐清 **F02**：Verified抽查失敗的合法轉換與現行轉換表衝突。
- **F01**確認daily四詞投影未完整定義；**F06/F07**只有部分靜態疑義，不能膨脹為已發生的錯派、失職或AI越權。
- **F09未確認**核心受Grok功能性綁死；**F15未確認**現行規則把歷史草案當Active；**F14文件層原全量日常Gate問題已解決**。跨平台與低負擔運作是否落實，仍NOT_VERIFIED。
- PR24確實已合併；不能再寫「仍是未合併Draft」。PR body舊文字、獨立核准來源與runtime驗證則分開判讀。

## 規範權威與版本

- **目前使用者指示**：READ_ONLY／PLAN_ONLY，本次不執行任何repo／平台寫入。本次任務範圍，優先於舊文件的commit／dispatch指令。
- **README:27–31**：基準優先序與規則／歷史分離。未標semantic version；以固定SHA為版本。
- **protocols/permission-matrix.md:3、35、38–61**：誰能做什麼；核准與操作權分開；技術隔離未驗。未標semantic version；不因共用連線推定授權。
- **protocols/task-lifecycle.md:3、9–48、80–112**：九態、轉換、驗收及ID唯一權威。未標semantic version；含2026-12-14驗收核定文字。
- **ROUTING.md:3–11、64–68**：依交付物選主責、按需載入、草案不作日常Gate。未標semantic version；只定責任路由不另授權。
- **chief-of-staff.md:30–34、57–97**：首席職責、授權內治理與工具邊界。未標semantic version；不能凌駕全局協定。
- **internal-angel/governance/task-lifecycle.md:4、11–12、361**：SEREN v2.0執行細則。明示從屬全局；不是第二套狀態權威。
- **templates/agent-handoff.md:3、9–17、35**：交接結構與核准界線。範本不是操作授權；殘留Task ID舊例需最小同步。
- **logs/decision-log.md:5、18–39**：append-only決策歷史及來源入口。歷史狀態不可當前規範；不覆寫舊紀錄。
- **external-angel/README.md:16–18與audits/的Draft標記**：保留的APEX v2設計／稽核參考。Draft不因在main即成Active；只作相關設計／事件查閱。

全體引用均固定上述SHA；沒有semantic version的文件，不能自行補版本號。全局檔明示SSOT時，其職責內優先於角色卡；不同治理域的權限狀態、任務狀態及Campaign健康度，不因名稱相近而互相取代。本次更嚴的只讀指示使既有logs/state可commit、交接與派工文字都不構成本次寫入授權。

## PR21–24的真實發布事實

| PR | GitHub merged_at UTC | actual Merge SHA | actual Tree | actual parents |
| --- | --- | --- | --- | --- |
| [#21](https://github.com/xk2022/personal-chief-of-staff/pull/21) | 2026-12-14T03:06:56Z | `9a6b5743309a7e9ea6c6810939ef7893a1f6ec97` | `aa12d816c71e96f08c677dc3b28fb920aa7cdc8d` | `97cc6cbf346fea1ee880ae6ab3ee320e7fc832f6`＋`c084881ebf18befa887e612ffbe3ac994d58e0b8` |
| [#22](https://github.com/xk2022/personal-chief-of-staff/pull/22) | 2026-12-14T03:07:25Z | `4124569bb37ee625f7276e1904e9d8660fcc42f9` | `6badc0e6d7fb8e49fe40832cddf295083470aa1d` | `9a6b5743309a7e9ea6c6810939ef7893a1f6ec97`＋`368e03d5901b214f03778c41e5ad60ef26b995d5` |
| [#23](https://github.com/xk2022/personal-chief-of-staff/pull/23) | 2026-12-14T10:42:49Z | `fb026a467596cf5d642887d6bd199b234a60b1a2` | `5c91dfe7485223412bd157f69bc26dafaabcf1ed` | `8d94be49bdc9ca8ce0db09d1992bad5a278619bd`＋`98a66ed2e9b40d0f3649caa94b5937fd90b5f427` |
| [#24](https://github.com/xk2022/personal-chief-of-staff/pull/24) | 2026-12-14T11:36:22Z | `61a9c99f279882eee8c10d3a359fbd47a526294d` | `b89247206b8c23e87aefd57405dd43531865f42a` | `fb026a467596cf5d642887d6bd199b234a60b1a2`＋`6e98b79b4f26869477a8230bfa8d0fbe269e7812` |

1. PR24 `merged=true`、`merged_at=2026-12-14T11:36:22Z`，即台北19:36:22；main目前正是該雙親Merge Commit，**本固定快照沒有PR24之後的新commit**。Committer時間11:36:21不應冒充merged_at。
2. PR23已於10:42:49Z合併，PR21/22依序於03:06:56Z及03:07:25Z合併。PR22的疊加先後由真實parents／時間支持；不只採PR正文說法。
3. 四PR comments與reviews均為空。平台合併者讀回為`xk2022`；可以證明帳號動作，**不能由此推定實際操作者身分、另有董事長當下授權全文、正式外部驗收或Bot runtime已通過**。本庫未規定公司式`CHAIRMAN-APPROVED <SHA>`留言，本報告不新增此強制門檻。
4. PR23/24 body仍含當時草稿／不合併敘述，與平台已合併狀態不一致，屬歷史送審文字未同步。正文列明的文件模擬及runtime待驗限制仍應保留；真實合併不把未驗項目自動升為PASS。
5. PR22以後到main共13筆可達commit，包含狀態紀錄、治理文件調整與兩個實際Merge；其中5筆治理變更commit（`3d0d4a2…`、`a52ffd1…`、`02a1992…`、`b9afbb8…`、`8d94be4…`）在main第一父系，GET associated pulls均空。**只能記公開核准追溯未驗，不據此斷言未授權**；可能存在本次未取得的當下指示。

去敏化機讀證據：[governance-pr-readback.json](../evidence/governance-pr-readback.json)。不把合併、文件生效條件、Board核准來源、隔離技術控制與實際運作混成一個PASS。

## 指定F項逐條重驗

| ID | 本輪狀態 | 判讀與限制 | 固定證據 |
| --- | --- | --- | --- |
| F01 | CONFIRMED | 全局九態與四個執行標籤已有明確映射；每日表格卻另限四個中文詞，未定義其與Received/Executed/Verified/Closed/Cancelled等的完整投影。PR24已要求區分交付與驗收，故不判定現行所有狀態無效，只確認daily投影歧義。 | [protocols/task-lifecycle.md:9](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/protocols/task-lifecycle.md#L9)；[protocols/task-lifecycle.md:71](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/protocols/task-lifecycle.md#L71)；[protocols/communication.md:79](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/protocols/communication.md#L79) |
| F02 | CONFIRMED | 轉換表只允許Verified→Closed；每週抽查已Verified任務若不符又被規定視同驗收失敗，第一次退In Progress、第二次Blocked。兩套現行條文未給Verified的合法退回edge。Closed終態另有SEREN新任務/保留歷史規則，不能拿來填補Verified缺口。 | [protocols/task-lifecycle.md:33](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/protocols/task-lifecycle.md#L33)；[internal-angel/governance/task-lifecycle.md:166](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/internal-angel/governance/task-lifecycle.md#L166)；[internal-angel/governance/task-lifecycle.md:224](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/internal-angel/governance/task-lifecycle.md#L224) |
| F06 | PARTIALLY_CONFIRMED | 路由表與職涯角色卡確實列INFRA-001；但上級主責規則要求按交付物/責任矩陣，關鍵字只是候選。PCS沒有在這兩處限定INFRA-001所屬repo/責任域，不能僅憑同名宣稱實際公司任務被錯派。 | [ROUTING.md:7](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/ROUTING.md#L7)；[ROUTING.md:21](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/ROUTING.md#L21)；[external-angel/career-manager.md:13](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/external-angel/career-manager.md#L13)；[ROUTING.md:79](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/ROUTING.md#L79) |
| F07 | PARTIALLY_CONFIRMED | 首席角色卡寫未定量化標準前只查格式；全局生命週期另要求實質Expected Output核對與Alfred每週抽查。單一權威及覆核依據已明確，不是自驗被禁止；角色卡用語仍可能使抽查被誤限於格式。 | [chief-of-staff.md:18](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/chief-of-staff.md#L18)；[chief-of-staff.md:30](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/chief-of-staff.md#L30)；[protocols/task-lifecycle.md:3](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/protocols/task-lifecycle.md#L3)；[protocols/task-lifecycle.md:40](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/protocols/task-lifecycle.md#L40) |
| F09 | NOT_CONFIRMED | 核心仍保留Grok/relay路徑與命令等實作附註，但明文規定角色先於工具、換平台依其設定且不另立權限。未證實替換平台會破壞核心或實際載入硬依賴；可提出adapter分離設計，不把設計偏好當已驗證缺陷。 | [chief-of-staff.md:30](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/chief-of-staff.md#L30)；[ROUTING.md:81](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/ROUTING.md#L81)；[protocols/communication.md:35](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/protocols/communication.md#L35) |
| F14 | RESOLVED | PR23/24現行入口已允直接找主責、可視指揮鏈不等於逐級接單；不把APEX v2 Gate當日常前置，日常小步驟不重複回寫。同時全局有正式任務的ID/證據要求。原全量日常Gate問題已在文件層排除，實際Token/回應耗時與形式任務分界尚未量測。 | [README.md:3](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/README.md#L3)；[ROUTING.md:3](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/ROUTING.md#L3)；[ROUTING.md:64](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/ROUTING.md#L64)；[protocols/communication.md:79](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/protocols/communication.md#L79) |
| F15 | NOT_CONFIRMED | 現行main入口、路由與APEX v2入口已明確標出保留草案、非日常Gate，audit本身有Draft/Pending。歷史decision-log與舊PR送審文字不是現行正式規則，保留它們不構成缺陷。本輪無AI實際把草案當Active的證據；PR合併/核准追溯限制另列GOV-N02，不重複算作F15。 | [README.md:27](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/README.md#L27)；[README.md:104](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/README.md#L104)；[external-angel/README.md:16](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/external-angel/README.md#L16)；[external-angel/audits/apex-v2-cross-review.md:6](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/external-angel/audits/apex-v2-cross-review.md#L6) |
| GOV-N01 | CONFIRMED | 全局已核定中文單字縮寫及適用表，交接範本範例仍說角色縮寫尚未定義。這是同一固定main的範本未同步，格式定義連結仍正確；不代表要重新配號。 | [templates/agent-handoff.md:9](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/templates/agent-handoff.md#L9)；[protocols/task-lifecycle.md:88](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/protocols/task-lifecycle.md#L88) |
| GOV-N02 | NOT_VERIFIED | PR21/22/23/24合併平台事實可證；其comments/reviews皆空，PR23/24 body仍舊草稿敘述。PR22後若干治理commit在main第一父系且無關聯PR，未見於抽樣決策紀錄的獨立核准證據。這不證明未授權，因可能有當下指示；也不新增公司式精確SHA核准留言要求。 | [protocols/permission-matrix.md:3](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/protocols/permission-matrix.md#L3)；[protocols/permission-matrix.md:35](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/protocols/permission-matrix.md#L35)；[logs/decision-log.md:5](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/logs/decision-log.md#L5) |

`RESOLVED`僅限所列文件層舊問題；不是平台runtime通過。`NOT_CONFIRMED`不是證明永遠不存在；是本輪證據未支持原主張。`NOT_VERIFIED`保留缺少的執行／核准來源，不用猜測補齊。

## 最小後續決策與修訂候選（本輪不執行）

1. 核定 **Verified抽查失敗**的單一轉換語意及歷史保留方式；Closed是否仍終態須獨立明確，不能偷偷重開已結案任務。
2. 文件最小同步：daily投影、首席「只查格式」適用範圍、交接Task ID舊例；生命週期仍只在全局維護，不再複製一套狀態機。
3. 補必要的現行規則／歷史決議／Draft檢索標籤及合併來源索引；只追加關聯，不覆寫舊核准／稽核結論，不批次宣告APEX v2 Active。
4. 若將INFRA線索進一步分域，先取得原任務repo／資料域證據；若做平台adapter分離，先作靜態載入與成本規劃。兩項都不構成即刻改名、搬檔或平台設定令。

不得以本報告新建工單、發訊、dispatch、排程、變更連線、PR／merge或採購。必要runtime驗證只列後續驗收設計，由另案明確授權後執行。

## 範圍及隱私

只讀指定治理文件、decision-log與架構相關日誌線索、公開GitHub GET。未讀三份私人Campaign明細，未接觸私人Drive／郵件／實際Bot平台；報告不複製私人健康／家庭精確值或本業機密。來源引用以file:line、固定版本與最短無敏感片語為準。

完整欄位及每檔SHA256：[governance-findings.json](../evidence/governance-findings.json)。

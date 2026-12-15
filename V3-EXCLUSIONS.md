# V3.0 005A 草稿排除說明

只列文件路徑與用途分類，不含原文、私人值或設定實例。本次13 SECURITY_HOLD＋15 PENDING檔案不新增、不修改、不納入測試清單；原005A與main原件不動。本說明不是被排除規則的替代品，不授予讀取或操作權。

分支仍繼承main既有檔與reviews封存，包括先前歷史包；本PR沒有清除或重新發布它們。鎖定commit SHA不能單獨構成資料隔離。Grok只讀[V3-FILES](V3-FILES.json)允許的路徑，不遍歷整庫、讀reviews ZIP、追原件或外部provenance；工具若無法按此範圍操作，先回報BLOCKED_ACCESS／NOT_VERIFIED，不繞過限制。

| 排除ID | 原005A候選路徑 | 分類 | 此草稿處理 |
|---|---|---|---|
| <a id="X01"></a>X01 | `TODO_LIST.md` | PENDING | 未交付原檔；不跟隨main／歷史來源讀取 |
| <a id="X02"></a>X02 | `internal-angel/campaigns/seren-2027-001-baby-welcome.md` | SECURITY_HOLD | 未交付原檔；不跟隨main／歷史來源讀取 |
| <a id="X03"></a>X03 | `internal-angel/campaigns/seren-2027-002-home-relocation.md` | SECURITY_HOLD | 未交付原檔；不跟隨main／歷史來源讀取 |
| <a id="X04"></a>X04 | `internal-angel/campaigns/seren-2027-003-wedding.md` | SECURITY_HOLD | 未交付原檔；不跟隨main／歷史來源讀取 |
| <a id="X05"></a>X05 | `logs/briefing-runs.md` | PENDING | 未交付原檔；不跟隨main／歷史來源讀取 |
| <a id="X06"></a>X06 | `logs/daily/2026-12-12.md` | SECURITY_HOLD | 未交付原檔；不跟隨main／歷史來源讀取 |
| <a id="X07"></a>X07 | `logs/daily/2026-12-14.md` | SECURITY_HOLD | 未交付原檔；不跟隨main／歷史來源讀取 |
| <a id="X08"></a>X08 | `logs/gpt-migration.md` | SECURITY_HOLD | 未交付原檔；不跟隨main／歷史來源讀取 |
| <a id="X09"></a>X09 | `logs/pending-items.md` | SECURITY_HOLD | 未交付原檔；不跟隨main／歷史來源讀取 |
| <a id="X10"></a>X10 | `protocols/models/office-exit-plan.json` | PENDING | 未交付原檔；不跟隨main／歷史來源讀取 |
| <a id="X11"></a>X11 | `protocols/office-retirement.md` | PENDING | 未交付原檔；不跟隨main／歷史來源讀取 |
| <a id="X12"></a>X12 | `state/bots/chief-of-staff.json` | SECURITY_HOLD | 未交付原檔；不跟隨main／歷史來源讀取 |
| <a id="X13"></a>X13 | `state/bots/dr-eggbot-v2.json` | PENDING | 未交付原檔；不跟隨main／歷史來源讀取 |
| <a id="X14"></a>X14 | `state/bots/external-angel.json` | SECURITY_HOLD | 未交付原檔；不跟隨main／歷史來源讀取 |
| <a id="X15"></a>X15 | `state/bots/grok-bot.json` | SECURITY_HOLD | 未交付原檔；不跟隨main／歷史來源讀取 |
| <a id="X16"></a>X16 | `state/bots/headhunter.json` | PENDING | 未交付原檔；不跟隨main／歷史來源讀取 |
| <a id="X17"></a>X17 | `state/bots/health-coach.json` | PENDING | 未交付原檔；不跟隨main／歷史來源讀取 |
| <a id="X18"></a>X18 | `state/bots/internal-angel.json` | SECURITY_HOLD | 未交付原檔；不跟隨main／歷史來源讀取 |
| <a id="X19"></a>X19 | `state/bots/life-steward.json` | SECURITY_HOLD | 未交付原檔；不跟隨main／歷史來源讀取 |
| <a id="X20"></a>X20 | `state/bots/publishing-producer.json` | PENDING | 未交付原檔；不跟隨main／歷史來源讀取 |
| <a id="X21"></a>X21 | `state/bots/rotaract-secretary.json` | PENDING | 未交付原檔；不跟隨main／歷史來源讀取 |
| <a id="X22"></a>X22 | `state/bots/xk-architect.json` | PENDING | 未交付原檔；不跟隨main／歷史來源讀取 |
| <a id="X23"></a>X23 | `state/bots/xk-design.json` | PENDING | 未交付原檔；不跟隨main／歷史來源讀取 |
| <a id="X24"></a>X24 | `state/bots/xk-dev.json` | PENDING | 未交付原檔；不跟隨main／歷史來源讀取 |
| <a id="X25"></a>X25 | `state/bots/xk-gm.json` | SECURITY_HOLD | 未交付原檔；不跟隨main／歷史來源讀取 |
| <a id="X26"></a>X26 | `state/bots/xk-ops.json` | PENDING | 未交付原檔；不跟隨main／歷史來源讀取 |
| <a id="X27"></a>X27 | `state/bots/xk-qa-security.json` | PENDING | 未交付原檔；不跟隨main／歷史來源讀取 |
| <a id="X28"></a>X28 | `state/bots/xk-sales.json` | PENDING | 未交付原檔；不跟隨main／歷史來源讀取 |

Office O01／O02的規則ID及來源去向保留，但正文未交付，只有46條規則正文可讀；本頁不冒充Office權威。README CON06保留已核准「Office退出目標架構、完整WorkMode及真服務保護」方向，不能因缺正文進行停服／移除。

衍生排程目錄另外省略13筆Grok snapshot instance明細，其中有1筆精確單次提醒時間不適合納入；9筆先前ChatGPT服務配置也僅保留統計。保留通用契約、17S／13routine與原9enabled／4paused等歷史計數，不能當live驗收證據。這不是刪除或修改實際排程。原149檔完整ZIP／Patch不放此PR，避免夾帶排除資料。

所有33份A/B/C、11角色、五核心、Task九態31邊與完整WorkMode規格仍在草稿；安裝／能力均未驗。ARCHIVE原文只作明確授權的歷史追溯，16份archive／相容導航不在預設測試範圍。資料Owner安全處置、F08、PCS2-SEC-01與平台待驗保留，未宣告已修復或已技術隔離。

# 005新舊規則差異與完整檔案遷移對照

來源固定main61a9c99/treeb892；原73paths全部存在候選樹，原Repo未動。004分類46保留/19簡化/4重構/4原位歷史封存是基準；005把覆層物化為完整樹，因此必要分類調整逐檔列出，沒有用KEEP假稱字節未變。

## 規則整合差異

- L1 README六項Constitution scope引用既有董事長決策；L2五核心分別落現有/必要protocol路徑，L3保11角色與公司六介面，L4保未安裝Prompt/配置/WorkMode。四層不構成四組必建目錄或日常接單Gate。
- 原004的42項操作規則語義保留、各映射一owner；加CON01–06最高原則共48。舊重複governance/Task入口只留相容引用，角色移除共用重複suffix。九態31邊/Closed eligibility/epoch與原窗口不變，僅加日常可讀呈現。
- 11Prompt精簡為A自足/B條件清單/C無外載退路，保必要安全與角色責任；不假設autoload，不估Token。公司/外部Bot不由私人產生替代Prompt，4未映射角色不新增Bot。
- 個人化/歷史資料只留必要通用治理、ID/流程及明示投影；原始資料仍在固定原庫，不宣稱main/歷史/外部副本已清除。精確私人單次schedule label不作live匯入來源。
- Patch採forward-only Git binary literal，只含新候選內容與舊hash，不帶removed私值或反向payload；直接檢視candidate-tree與本對照審閱內容。不可用-R假設能回滾，需具權受控前像與drift檢查。

005分類：{'REFACTOR': 4, 'SIMPLIFY': 43, 'ARCHIVE': 4, 'KEEP': 22}；調整25檔，新增66個必要檔案。完整機器欄位與byte/hash證據見[current-to-target-map](../evidence/current-to-target-map.json)。

| 原路徑 | 004→005分類 | 字節相同 | 實作/理由 |
|---|---|---|---|
| README.md | REFACTOR→REFACTOR | 否 | Materialized canonical rule owner or compatibility entry; keeps path/responsibility but not byte-identical old text. |
| ROUTING.md | SIMPLIFY→SIMPLIFY | 否 | Materialized canonical rule owner or compatibility entry; keeps path/responsibility but not byte-identical old text. |
| TODO_LIST.md | KEEP→SIMPLIFY | 否 | 005完整物化的必要分類調整：保原六工作列與角色／流程；不刊原私人日期、時間估計與非必要敘述。 |
| chief-of-staff.md | SIMPLIFY→SIMPLIFY | 否 | 保持既有路徑與責任/必要記錄，移除共用重複或個人化值，使用明示候選投影/單一規則入口 |
| external-angel/README.md | SIMPLIFY→SIMPLIFY | 否 | 保持既有路徑與責任/必要記錄，移除共用重複或個人化值，使用明示候選投影/單一規則入口 |
| external-angel/audits/apex-v2-consistency-audit.md | ARCHIVE→ARCHIVE | 否 | 004 ARCHIVE原位保留；原正文byte保留於歷史非權威包絡後。 |
| external-angel/audits/apex-v2-correction-plan.md | ARCHIVE→ARCHIVE | 否 | 004 ARCHIVE原位保留；原正文byte保留於歷史非權威包絡後。 |
| external-angel/audits/apex-v2-cross-review.md | ARCHIVE→ARCHIVE | 否 | 004 ARCHIVE原位保留；原正文byte保留於歷史非權威包絡後。 |
| external-angel/audits/apex-v2-gate1-acceptance.md | ARCHIVE→ARCHIVE | 否 | 004 ARCHIVE原位保留；原正文byte保留於歷史非權威包絡後。 |
| external-angel/business-interface.md | SIMPLIFY→SIMPLIFY | 否 | 保持既有路徑與責任/必要記錄，移除共用重複或個人化值，使用明示候選投影/單一規則入口 |
| external-angel/career-manager.md | SIMPLIFY→SIMPLIFY | 否 | 保持既有路徑與責任/必要記錄，移除共用重複或個人化值，使用明示候選投影/單一規則入口 |
| external-angel/governance/cross-system-protocol.md | SIMPLIFY→SIMPLIFY | 否 | 移除重複共同治理定義；原路徑只解析唯一權威。 |
| external-angel/governance/responsibility-matrix.md | SIMPLIFY→SIMPLIFY | 否 | 移除重複共同治理定義；原路徑只解析唯一權威。 |
| external-angel/governance/security-and-privacy.md | SIMPLIFY→SIMPLIFY | 否 | 移除重複共同治理定義；原路徑只解析唯一權威。 |
| external-angel/protocols/access-control.md | SIMPLIFY→SIMPLIFY | 否 | 移除重複共同治理定義；原路徑只解析唯一權威。 |
| external-angel/protocols/incident-response.md | SIMPLIFY→SIMPLIFY | 否 | 移除重複共同治理定義；原路徑只解析唯一權威。 |
| external-angel/publishing-producer.md | SIMPLIFY→SIMPLIFY | 否 | 保持既有路徑與責任/必要記錄，移除共用重複或個人化值，使用明示候選投影/單一規則入口 |
| external-angel/rotaract-secretary.md | SIMPLIFY→SIMPLIFY | 否 | 保持既有路徑與責任/必要記錄，移除共用重複或個人化值，使用明示候選投影/單一規則入口 |
| internal-angel/README.md | SIMPLIFY→SIMPLIFY | 否 | 保持既有路徑與責任/必要記錄，移除共用重複或個人化值，使用明示候選投影/單一規則入口 |
| internal-angel/campaigns/README.md | KEEP→SIMPLIFY | 否 | 005完整物化的必要分類調整：保三Campaign看板、Owner與狀態／結案入口；移除具體家庭私值與重複規則。 |
| internal-angel/campaigns/campaign-template.md | KEEP→SIMPLIFY | 否 | 005完整物化的必要分類調整：保全部必要Campaign欄位／清單／驗收結構，共用規則改引用且不預填私值。 |
| internal-angel/campaigns/seren-2027-001-baby-welcome.md | KEEP→SIMPLIFY | 否 | 005完整物化的必要分類調整：原路徑保留Campaign及所有結構化清單；非必要私人內容不重刊。 |
| internal-angel/campaigns/seren-2027-002-home-relocation.md | KEEP→SIMPLIFY | 否 | 005完整物化的必要分類調整：原路徑保留Campaign及所有結構化清單；非必要私人內容不重刊。 |
| internal-angel/campaigns/seren-2027-003-wedding.md | KEEP→SIMPLIFY | 否 | 005完整物化的必要分類調整：原路徑保留Campaign及所有結構化清單；非必要私人內容不重刊。 |
| internal-angel/departments/family-steward.md | SIMPLIFY→SIMPLIFY | 否 | 保持既有路徑與責任/必要記錄，移除共用重複或個人化值，使用明示候選投影/單一規則入口 |
| internal-angel/departments/health-coach.md | SIMPLIFY→SIMPLIFY | 否 | 保持既有路徑與責任/必要記錄，移除共用重複或個人化值，使用明示候選投影/單一規則入口 |
| internal-angel/departments/leisure-planner.md | SIMPLIFY→SIMPLIFY | 否 | 保持既有路徑與責任/必要記錄，移除共用重複或個人化值，使用明示候選投影/單一規則入口 |
| internal-angel/departments/life-steward.md | SIMPLIFY→SIMPLIFY | 否 | 保持既有路徑與責任/必要記錄，移除共用重複或個人化值，使用明示候選投影/單一規則入口 |
| internal-angel/governance/campaign-protocol.md | KEEP→SIMPLIFY | 否 | 005完整物化的必要分類調整：保留Campaign專屬機制；去除家庭具體值並把共用規則移至唯一owner。 |
| internal-angel/governance/responsibility-matrix.md | SIMPLIFY→SIMPLIFY | 否 | 移除重複共同治理定義；原路徑只解析唯一權威。 |
| internal-angel/governance/task-lifecycle.md | SIMPLIFY→SIMPLIFY | 否 | 移除重複共同治理定義；原路徑只解析唯一權威。 |
| internal-angel/state/campaign-schema.json | KEEP→KEEP | 否 | required、enum、pattern與資料型別保持；澄清主控板是衍生呈現。 |
| internal-angel/state/dashboard-schema.json | KEEP→KEEP | 否 | required、enum、pattern與資料型別保持；澄清主控板是衍生呈現。 |
| internal-angel/templates/campaign-review.md | KEEP→KEEP | 否 | 保留可用填寫結構；移除嵌入私值及重複／過時共同規則。 |
| internal-angel/templates/weekly-ops-report.md | KEEP→SIMPLIFY | 否 | 005完整物化的必要分類調整：保留可用填寫結構；移除嵌入私值及重複／過時共同規則。 |
| logs/briefing-runs.md | KEEP→KEEP | 否 | 安全歷史原正文保留，增加非現行權威與固定來源聲明。 |
| logs/daily/2026-12-11.md | KEEP→SIMPLIFY | 否 | 005完整物化的必要分類調整：保原位歷史索引及行列位置；不重刊私日期、家庭或財務敘述。 |
| logs/daily/2026-12-12.md | KEEP→KEEP | 否 | 安全歷史原正文保留，增加非現行權威與固定來源聲明。 |
| logs/daily/2026-12-13.md | KEEP→KEEP | 否 | 安全歷史原正文保留，增加非現行權威與固定來源聲明。 |
| logs/daily/2026-12-14.md | KEEP→KEEP | 否 | 安全歷史原正文保留，增加非現行權威與固定來源聲明。 |
| logs/decision-log.md | KEEP→SIMPLIFY | 否 | 005完整物化的必要分類調整：保原位歷史索引及行列位置；不重刊私日期、家庭或財務敘述。 |
| logs/gpt-migration.md | KEEP→KEEP | 否 | 安全歷史原正文保留，增加非現行權威與固定來源聲明。 |
| logs/pending-items.md | KEEP→KEEP | 否 | 安全歷史原正文保留，增加非現行權威與固定來源聲明。 |
| logs/weekly/.gitkeep | KEEP→KEEP | 是 | 保每週歷史目錄佔位。 |
| protocols/communication.md | REFACTOR→REFACTOR | 否 | Materialized canonical rule owner or compatibility entry; keeps path/responsibility but not byte-identical old text. |
| protocols/escalation.md | KEEP→SIMPLIFY | 否 | 005完整物化的必要分類調整：Materialized canonical rule owner or compatibility entry; keeps path/responsibility but not byte-identical old text. |
| protocols/identity.md | KEEP→SIMPLIFY | 否 | 005完整物化的必要分類調整：Materialized canonical rule owner or compatibility entry; keeps path/responsibility but not byte-identical old text. |
| protocols/incident-response.md | KEEP→SIMPLIFY | 否 | 005完整物化的必要分類調整：Materialized canonical rule owner or compatibility entry; keeps path/responsibility but not byte-identical old text. |
| protocols/permission-matrix.md | KEEP→REFACTOR | 否 | 005完整物化的必要分類調整：Materialized canonical rule owner or compatibility entry; keeps path/responsibility but not byte-identical old text. |
| protocols/privacy-and-security.md | KEEP→SIMPLIFY | 否 | 005完整物化的必要分類調整：Materialized canonical rule owner or compatibility entry; keeps path/responsibility but not byte-identical old text. |
| protocols/task-lifecycle.md | REFACTOR→REFACTOR | 否 | Materialized canonical rule owner or compatibility entry; keeps path/responsibility but not byte-identical old text. |
| state/bots/README.md | REFACTOR→SIMPLIFY | 否 | 005完整物化的必要分類調整：保17原路徑與消費形狀，明確S/P邊界及不可由投影重建scheduler。 |
| state/bots/chief-of-staff.json | KEEP→SIMPLIFY | 否 | 005完整物化的必要分類調整：保top-level、status、6task refs與13routine IDs/state/trigger；非必要敘述／單次日期投影。 |
| state/bots/dr-eggbot-v2.json | KEEP→KEEP | 是 | 安全既有固定快照byte保留；不是live或已安裝配置。 |
| state/bots/external-angel.json | KEEP→SIMPLIFY | 否 | 005完整物化的必要分類調整：保top-level、status、6task refs與13routine IDs/state/trigger；非必要敘述／單次日期投影。 |
| state/bots/grok-bot.json | KEEP→SIMPLIFY | 否 | 005完整物化的必要分類調整：保top-level、status、6task refs與13routine IDs/state/trigger；非必要敘述／單次日期投影。 |
| state/bots/headhunter.json | KEEP→KEEP | 是 | 安全既有固定快照byte保留；不是live或已安裝配置。 |
| state/bots/health-coach.json | KEEP→KEEP | 是 | 安全既有固定快照byte保留；不是live或已安裝配置。 |
| state/bots/internal-angel.json | KEEP→SIMPLIFY | 否 | 005完整物化的必要分類調整：保top-level、status、6task refs與13routine IDs/state/trigger；非必要敘述／單次日期投影。 |
| state/bots/life-steward.json | KEEP→SIMPLIFY | 否 | 005完整物化的必要分類調整：保top-level、status、6task refs與13routine IDs/state/trigger；非必要敘述／單次日期投影。 |
| state/bots/publishing-producer.json | KEEP→KEEP | 是 | 安全既有固定快照byte保留；不是live或已安裝配置。 |
| state/bots/rotaract-secretary.json | KEEP→KEEP | 是 | 安全既有固定快照byte保留；不是live或已安裝配置。 |
| state/bots/xk-architect.json | KEEP→KEEP | 是 | 安全既有固定快照byte保留；不是live或已安裝配置。 |
| state/bots/xk-design.json | KEEP→KEEP | 是 | 安全既有固定快照byte保留；不是live或已安裝配置。 |
| state/bots/xk-dev.json | KEEP→KEEP | 是 | 安全既有固定快照byte保留；不是live或已安裝配置。 |
| state/bots/xk-gm.json | KEEP→SIMPLIFY | 否 | 005完整物化的必要分類調整：保top-level、status、6task refs與13routine IDs/state/trigger；非必要敘述／單次日期投影。 |
| state/bots/xk-ops.json | KEEP→KEEP | 是 | 安全既有固定快照byte保留；不是live或已安裝配置。 |
| state/bots/xk-qa-security.json | KEEP→KEEP | 是 | 安全既有固定快照byte保留；不是live或已安裝配置。 |
| state/bots/xk-sales.json | KEEP→KEEP | 是 | 安全既有固定快照byte保留；不是live或已安裝配置。 |
| templates/agent-handoff.md | KEEP→SIMPLIFY | 否 | 005完整物化的必要分類調整：保留可用填寫結構；移除嵌入私值及重複／過時共同規則。 |
| templates/briefing-run-record.md | KEEP→KEEP | 否 | 保留可用填寫結構；移除嵌入私值及重複／過時共同規則。 |
| templates/weekly-review.md | KEEP→SIMPLIFY | 否 | 005完整物化的必要分類調整：保留可用填寫結構；移除嵌入私值及重複／過時共同規則。 |
| vision/group-vision.md | KEEP→SIMPLIFY | 否 | 005完整物化的必要分類調整：保目標、組織與運作需求；不重新公開私人關係／地點／財務與個人時程。 |

保留/相容不保證未知外部reader、scheduler或Grok引用已可用；實際遷移前需runtime/003-G與適用受控測試、當次授權、前像、source drift與consumer相容核對。回復也不自動重新公開敏感內容、重啟paused或覆蓋合法新事件。

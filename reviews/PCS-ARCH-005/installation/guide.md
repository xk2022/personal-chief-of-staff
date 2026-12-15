# 安裝審閱指南｜候選，未安裝

狀態：**RUNTIME_VALIDATION_DEFERRED／IMPLEMENTATION_NOT_AUTHORIZED**。003-G未執行，CT01–08未執行，安裝數0。本檔是未來安裝與能力驗收計畫，本輪只建立本機可審閱文件，NT0，不發外部工具呼叫、不改Repo/Bot/Prompt/Memory/Profile/排程/權限/服務。

17筆S快照不是17個已核live Bot。11個logical role只定義責任/技能，7個私人文件對應尚未驗runtime binding；另外4個角色僅prepared，不新增Bot。公司8筆及外部2筆只保留原Owner既有配置，私人架構不生成或重寫它們的Prompt。公司原工程、部署、核准、客戶與獨立QA權責保留。

完整逐項記錄在[bot-plans.json](bot-plans.json)。每個snapshot的`fields`固定11欄：現行角色、候選角色contract、Prompt candidate、tools/permission、Memory保護、routine保護、WorkMode、待驗能力、安裝前、安裝後驗收、rollback。`physical_bot_id=null`和`NOT_VERIFIED`不可作派工地址或安裝完成證據。

## 17筆待核範圍

| S快照 | 體系 | 候選處置 | 逐項11欄 |
|---|---|---|---|
| chief-of-staff | 私人 | ALFRED候選，保原配置待核 | [第1筆](bot-plans.json#/snapshot_plans/0/fields) |
| dr-eggbot-v2 | 外部 | 原Owner配置保留；不產私人Prompt | [第2筆](bot-plans.json#/snapshot_plans/1/fields) |
| external-angel | 私人 | APEX候選，保原配置待核 | [第3筆](bot-plans.json#/snapshot_plans/2/fields) |
| grok-bot | 外部 | 原Owner配置保留；不產私人Prompt | [第4筆](bot-plans.json#/snapshot_plans/3/fields) |
| headhunter | 公司 | 原Owner配置保留；不產私人Prompt | [第5筆](bot-plans.json#/snapshot_plans/4/fields) |
| health-coach | 私人 | HEALTH_COACH候選，保原配置待核 | [第6筆](bot-plans.json#/snapshot_plans/5/fields) |
| internal-angel | 私人 | SEREN候選，保原配置待核 | [第7筆](bot-plans.json#/snapshot_plans/6/fields) |
| life-steward | 私人 | LIFE_STEWARD候選，保原配置待核 | [第8筆](bot-plans.json#/snapshot_plans/7/fields) |
| publishing-producer | 私人 | PUBLISHING_PRODUCER候選，保原配置待核 | [第9筆](bot-plans.json#/snapshot_plans/8/fields) |
| rotaract-secretary | 私人 | ROTARACT_SECRETARY候選，保原配置待核 | [第10筆](bot-plans.json#/snapshot_plans/9/fields) |
| xk-architect | 公司 | 原Owner配置保留；不產私人Prompt | [第11筆](bot-plans.json#/snapshot_plans/10/fields) |
| xk-design | 公司 | 原Owner配置保留；不產私人Prompt | [第12筆](bot-plans.json#/snapshot_plans/11/fields) |
| xk-dev | 公司 | 原Owner配置保留；不產私人Prompt | [第13筆](bot-plans.json#/snapshot_plans/12/fields) |
| xk-gm | 公司 | 原Owner配置保留；不產私人Prompt | [第14筆](bot-plans.json#/snapshot_plans/13/fields) |
| xk-ops | 公司 | 原Owner配置保留；不產私人Prompt | [第15筆](bot-plans.json#/snapshot_plans/14/fields) |
| xk-qa-security | 公司 | 原Owner配置保留；不產私人Prompt | [第16筆](bot-plans.json#/snapshot_plans/15/fields) |
| xk-sales | 公司 | 原Owner配置保留；不產私人Prompt | [第17筆](bot-plans.json#/snapshot_plans/16/fields) |

## 未對應的4個logical role

FAMILY_STEWARD、LEISURE_PLANNER、CAREER_MANAGER、BUSINESS_INTERFACE的role/skill與Prompt A/B/C已prepared，詳[unmapped_role_plans](bot-plans.json#/unmapped_role_plans)。它們不是建立新Bot的指令。APEX既有職涯代理文字不構成live binding、公司帳號權限或資料grant。私人BUSINESS_INTERFACE候選也不是替8個公司Bot換Prompt。

## 每次未來操作前

按[安裝前置與38項對照](../evidence/install-prerequisites.json)的PRE01–08逐操作核quota/runtime identity/有效scope/原具權Owner安全前像/docs一致/具體操作授權/無副作用及回復drift guard。安裝批准要指定physical目標、操作者、原窗口、方法與欄位、來源版本、資料範圍、呼叫上限、驗收及清理回復；003-G或CT批准不涵蓋Prompt安裝。資料域或自動Memory/通知副作用不明就停受影響項，不改設定繞過、不換帳號試讀。

原Prompt與敏感設定由原Owner受控保存。公開包中的redacted state快照、routine label和Prompt候選不能匯入作live設定。需要精確日期、原Prompt、原值、到期時間或真正前像時，只從Owner live或受控原證查核；不從去敏化placeholder重建。

## 能力與安裝分開驗

[38項dependency map](../evidence/install-prerequisites.json#/dependency_validation_map)完整保留IDs，逐項列003-G原生安全唯讀的有限涵蓋、適用CT、額外待核和限制。這不是每Bot全做38項，也不是日常接單Gate。003-G只先核可見schema/現有安全設定；兩個公司來源樣本每案最多8次read、0重試仍需既有授權/安全scope/quota。其他私人/Memory/routine查詢未被擴張授權。

CT01–06只驗指定隔離協作樣本；CT07最多2個私人Bot，公司的樣本與操作者獨立授權；CT08僅fixture模擬部分失敗與新舊命令。完整Task/CAS/epoch、Memory持久性、Routine自然執行與cutover、Office handler/deploy/readers和真正Prompt安裝各有額外待核，不能以CT成功代全部通過。C設定、F正式文件、S快照、H歷史與Codex本機檢查都不代Grok R。

私人7角色可審A最小自足/B按需清單/C無外載退路，來源在[candidate Grok runtime](../candidate-tree/runtime/grok/bot-definition.md)。先核宿主與外載能力，再決定實際選項；無外載不假稱完整模式已載入。公司/外部Bot的A/B/C欄為null，指原Owner既有Prompt保留。

## 不變項、停止與回復

[WorkMode](../candidate-tree/protocols/work-mode.md#W01)以Alfred統一入口；私人與公司各由原具權者執行，外部亦須原Owner獨立授權。只允許將來精確核准的`presentation.avatar_color`；WORK gray，OFF_WORK取原核准專色及版本，固定shape不改。保留task owner/狀態/能力、paused與in-flight、Memory、帳號/資料scope、通知和原來源窗口，無讀回證據不聲稱已驗未變。新命令優先於舊重試，UNKNOWN先reconcile。

[Routine](../candidate-tree/protocols/routine-core.md#R01)保留13S的ID/state/trigger與原Task ref意義，9個前輪ChatGPT C分平台保留，不當live清單。健康08/09衝突未裁定。無快照routine不代表live沒有；paused、過期或缺時刻不補建/重送/重啟。`id=3d`是routine，不是Bot；未知handler/deploy/readers或混WorkMode時，停止受影響退出階段，不能聲稱可安全停服務。

按[遷移順序與回復](../migration/order-and-rollback.md)逐路徑/欄位核實原版本與受控前像，防drift，不整庫覆蓋，不重啟paused、不重放in-flight、不再公開敏感值。RootPatch為forward-only Git binary literal，只有新內容與舊SHA，不含removed原值/reverse payload；只准本輪在`/tmp`獨立source副本作check/apply的QA，絕不套target或commit，不能用`git apply -R`當rollback。[root本機Patch紀錄](../evidence/patch-validation.json)的drift拒絕與source重建rehearsal只驗文件可重建，不是Bot/Memory/通知/排程回滾實測。

[三層保存方案](../evidence/security-storage-plan.json)區分公開generic治理、受控個人化設定與Owner敏感原資料；F08與PCS2-SEC-01各自保留。本候選不變visibility/history/權限或服務，也不證已清除原公開資料。完成文件後維持 **WAITING_FOR_RUNTIME_VALIDATION_AND_MIGRATION_APPROVAL**。

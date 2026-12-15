# PCS-ARCH-001｜證據索引與完整文件查核清冊

固定 Repository：`xk2022/personal-chief-of-staff`，public，預設分支 `main`。Commit `61a9c99f279882eee8c10d3a359fbd47a526294d`；Tree `b89247206b8c23e87aefd57405dd43531865f42a`。

完整 Tree 共 **73 檔**；內容查核 **66 檔（47 Markdown、19 JSON）**，其餘 **7 檔只核對 Tree metadata**。不讀取三份家庭 Campaign 明細、三份較舊 daily 及一份 weekly placeholder，遵守資料最少化；排除不代表檔案有缺陷。版本均以固定 Commit＋各檔 blob 為準，不憑頁面標題推認生效。66/66 內容以 Git blob hash 驗證；未把檔案存在等同平台實作。

## 證據檔

| 檔案 | 可證事項 | 不能證明 |
|---|---|---|
| [manifest.json](manifest.json) | 完整 Tree 路徑、blob、選讀範圍 | 整庫私人資料內容完整審核 |
| [source-integrity.json](source-integrity.json) | 66/66 原始位元組與遠端 blob 相同、SHA-256 | Bot運作、資料同步 |
| [baseline-pr-index.json](baseline-pr-index.json) | 預設分支、PR1–24清單、無開啟PR | 所有董事長口頭／對話核准來源 |
| [governance-pr-readback.json](governance-pr-readback.json) | PR21–24 merged_at、Head、Merge Tree、parents | 已執行平台驗收 |
| [case-d-readonly.json](case-d-readonly.json) | 企業索引與單一產品ref差異 | 已部署、客戶UAT、Alfred權限 |
| [document-inventory.csv](document-inventory.csv) | 機讀文件分類與查核狀態 | 草案已轉正式 |

## 結案核對

[final-baseline-readback.json](final-baseline-readback.json)記錄2026-12-14 15:49:49 UTC重新GET，main Commit／Tree與起始基準一致。這是外部來源讀回，不是以寫入測試權限。

[local-validation.json](local-validation.json)記錄本機產物檢查；只驗引用、結構、算式及hash，不是PCS runtime驗收。獨立文件QA見[qa-review.md](qa-review.md)。

## 全部檔案

分類是本次檢索用途；正式效力必須搭配04的逐節權威與PR證據。APEX混合檔尤其不能把整檔都當Active或全檔無效。

| ID | 路徑 | 內容／metadata | 類別 | Blob |
|---|---|---|---|---|
| S001 | [README.md](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/README.md) | 內容已讀 | CURRENT_RULE_OR_ROLE_SEE_EFFECTIVITY_04 | `d2e8a1e1c67e923aa7d792682f7d2739293f2394` |
| S002 | [ROUTING.md](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/ROUTING.md) | 內容已讀 | CURRENT_RULE_OR_ROLE_SEE_EFFECTIVITY_04 | `b9319148aba8d8b11a2c5208f4cdf2cf61b16914` |
| S003 | [TODO_LIST.md](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/TODO_LIST.md) | 內容已讀 | BACKLOG_NOT_AUTHORIZATION | `2b49e5f593daf39149ce84d4a3a72e1b25edfde2` |
| S004 | [chief-of-staff.md](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/chief-of-staff.md) | 內容已讀 | CURRENT_RULE_OR_ROLE_SEE_EFFECTIVITY_04 | `03c3dd623a095cff65176201bf97b5cc7ebd99c4` |
| S005 | [external-angel/README.md](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/external-angel/README.md) | 內容已讀 | MIXED_ACTIVE_BASELINE_AND_DRAFT_V2_REFER_BY_SECTION | `b3e6ebf2f0f9918c07180fcb739b21ed415ac7a1` |
| S006 | [external-angel/audits/apex-v2-consistency-audit.md](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/external-angel/audits/apex-v2-consistency-audit.md) | 內容已讀 | DRAFT_HISTORICAL_AUDIT | `399591a9e4ecc31299383888fd59ade1670d1217` |
| S007 | [external-angel/audits/apex-v2-correction-plan.md](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/external-angel/audits/apex-v2-correction-plan.md) | 內容已讀 | DRAFT_HISTORICAL_AUDIT | `34d3e41ef20dfb2e2f4be65f0cebe62e9b2f454f` |
| S008 | [external-angel/audits/apex-v2-cross-review.md](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/external-angel/audits/apex-v2-cross-review.md) | 內容已讀 | DRAFT_HISTORICAL_AUDIT | `4ac607b208353affca03f3e7f1e59e5d7e6fef85` |
| S009 | [external-angel/audits/apex-v2-gate1-acceptance.md](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/external-angel/audits/apex-v2-gate1-acceptance.md) | 內容已讀 | DRAFT_HISTORICAL_AUDIT | `f796978dc07cf98f6eaf8d9248abba80766721df` |
| S010 | [external-angel/business-interface.md](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/external-angel/business-interface.md) | 內容已讀 | CURRENT_RULE_OR_ROLE_SEE_EFFECTIVITY_04 | `4e2fc58aba678a7995e3321ea2e5a416038438ec` |
| S011 | [external-angel/career-manager.md](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/external-angel/career-manager.md) | 內容已讀 | CURRENT_RULE_OR_ROLE_SEE_EFFECTIVITY_04 | `b590bca971b3478d5cafbfc73c8059236f63bb3c` |
| S012 | [external-angel/governance/cross-system-protocol.md](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/external-angel/governance/cross-system-protocol.md) | 內容已讀 | MIXED_ACTIVE_BASELINE_AND_DRAFT_V2_REFER_BY_SECTION | `928f02206cfdad51cbdf8741233369c5197b7d45` |
| S013 | [external-angel/governance/responsibility-matrix.md](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/external-angel/governance/responsibility-matrix.md) | 內容已讀 | MIXED_ACTIVE_BASELINE_AND_DRAFT_V2_REFER_BY_SECTION | `2b403280ae8115342693699e556936149af59d9d` |
| S014 | [external-angel/governance/security-and-privacy.md](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/external-angel/governance/security-and-privacy.md) | 內容已讀 | MIXED_ACTIVE_BASELINE_AND_DRAFT_V2_REFER_BY_SECTION | `d1ea17108eb589a7d2c110453905c1a083a70de6` |
| S015 | [external-angel/protocols/access-control.md](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/external-angel/protocols/access-control.md) | 內容已讀 | MIXED_ACTIVE_BASELINE_AND_DRAFT_V2_REFER_BY_SECTION | `e03f5d48a625eb378a7b2f733dfe7ceeb3518850` |
| S016 | [external-angel/protocols/incident-response.md](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/external-angel/protocols/incident-response.md) | 內容已讀 | MIXED_ACTIVE_BASELINE_AND_DRAFT_V2_REFER_BY_SECTION | `e91f5f0db90b452ca6912bea178d501b18bbe1a6` |
| S017 | [external-angel/publishing-producer.md](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/external-angel/publishing-producer.md) | 內容已讀 | CURRENT_RULE_OR_ROLE_SEE_EFFECTIVITY_04 | `630b579839a6c224603387923cda94ff76619a5d` |
| S018 | [external-angel/rotaract-secretary.md](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/external-angel/rotaract-secretary.md) | 內容已讀 | CURRENT_RULE_OR_ROLE_SEE_EFFECTIVITY_04 | `fe8f0f74e70c58562c1686cb7f4ca7827f92d5d4` |
| S019 | [internal-angel/README.md](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/internal-angel/README.md) | 內容已讀 | CURRENT_RULE_OR_ROLE_SEE_EFFECTIVITY_04 | `2d49a39c1bb8f364de919cd483da6fa6fb73733c` |
| S020 | [internal-angel/campaigns/README.md](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/internal-angel/campaigns/README.md) | 內容已讀 | CAMPAIGN_GOVERNANCE_TEMPLATE | `02a4cf809f1ca9387ab7461dc2d32648511cf0a3` |
| S021 | [internal-angel/campaigns/campaign-template.md](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/internal-angel/campaigns/campaign-template.md) | 內容已讀 | CAMPAIGN_GOVERNANCE_TEMPLATE | `e03218d0fec0324211b073f3a23254c23ee962fb` |
| S022 | [internal-angel/campaigns/seren-2027-001-baby-welcome.md](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/internal-angel/campaigns/seren-2027-001-baby-welcome.md) | METADATA_ONLY | PRIVATE_CAMPAIGN_CONTENT_EXCLUDED | `d531a108f8fe78c716bfd05e080abf14475e75a2` |
| S023 | [internal-angel/campaigns/seren-2027-002-home-relocation.md](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/internal-angel/campaigns/seren-2027-002-home-relocation.md) | METADATA_ONLY | PRIVATE_CAMPAIGN_CONTENT_EXCLUDED | `434b0efde74aeb6747f471f5b4ec7e0156f4f43c` |
| S024 | [internal-angel/campaigns/seren-2027-003-wedding.md](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/internal-angel/campaigns/seren-2027-003-wedding.md) | METADATA_ONLY | PRIVATE_CAMPAIGN_CONTENT_EXCLUDED | `f6e8816e071ff1786206e3d0e91474817ed81ad0` |
| S025 | [internal-angel/departments/family-steward.md](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/internal-angel/departments/family-steward.md) | 內容已讀 | CURRENT_RULE_OR_ROLE_SEE_EFFECTIVITY_04 | `5f290be4af2faa65602ab0115c3fadd3c962e696` |
| S026 | [internal-angel/departments/health-coach.md](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/internal-angel/departments/health-coach.md) | 內容已讀 | CURRENT_RULE_OR_ROLE_SEE_EFFECTIVITY_04 | `f653fb90e7fab4589b5ccc278ad7e6d1e625f253` |
| S027 | [internal-angel/departments/leisure-planner.md](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/internal-angel/departments/leisure-planner.md) | 內容已讀 | CURRENT_RULE_OR_ROLE_SEE_EFFECTIVITY_04 | `7344526a51807da47ffa79eccf50353728a88f39` |
| S028 | [internal-angel/departments/life-steward.md](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/internal-angel/departments/life-steward.md) | 內容已讀 | CURRENT_RULE_OR_ROLE_SEE_EFFECTIVITY_04 | `48be2ee1c67a95519790fa290ffac9db76495b1a` |
| S029 | [internal-angel/governance/campaign-protocol.md](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/internal-angel/governance/campaign-protocol.md) | 內容已讀 | CURRENT_RULE_OR_ROLE_SEE_EFFECTIVITY_04 | `5ede63308af5a9ab292f77bb40f1af64eb058478` |
| S030 | [internal-angel/governance/responsibility-matrix.md](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/internal-angel/governance/responsibility-matrix.md) | 內容已讀 | CURRENT_RULE_OR_ROLE_SEE_EFFECTIVITY_04 | `7d56a1e493842957bc755393ce9d5ca48ae96f62` |
| S031 | [internal-angel/governance/task-lifecycle.md](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/internal-angel/governance/task-lifecycle.md) | 內容已讀 | CURRENT_RULE_OR_ROLE_SEE_EFFECTIVITY_04 | `2b2b2c00229adca195382fd84872060bb31602f2` |
| S032 | [internal-angel/state/campaign-schema.json](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/internal-angel/state/campaign-schema.json) | 內容已讀 | SCHEMA_NOT_PLATFORM_IMPLEMENTATION_PROOF | `57bfbeb83633edca007b2bb2e85e52b649455d72` |
| S033 | [internal-angel/state/dashboard-schema.json](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/internal-angel/state/dashboard-schema.json) | 內容已讀 | SCHEMA_NOT_PLATFORM_IMPLEMENTATION_PROOF | `ffefebad6e0280a19251c0bb3527aee5ce761409` |
| S034 | [internal-angel/templates/campaign-review.md](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/internal-angel/templates/campaign-review.md) | 內容已讀 | TEMPLATE_SUBORDINATE_TO_RULES | `65dd9715129ce0feebf9760c90e4cafdf57944e4` |
| S035 | [internal-angel/templates/weekly-ops-report.md](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/internal-angel/templates/weekly-ops-report.md) | 內容已讀 | TEMPLATE_SUBORDINATE_TO_RULES | `de9a6732d51c625b44f25f57521691c623ebe654` |
| S036 | [logs/briefing-runs.md](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/logs/briefing-runs.md) | 內容已讀 | HISTORICAL_EVENT_OR_RUN_RECORD_NOT_CURRENT_AUTHORITY | `a4e2503c6320249ea2d71eb5689686db1f4c18dd` |
| S037 | [logs/daily/2026-12-11.md](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/logs/daily/2026-12-11.md) | METADATA_ONLY | HISTORICAL_EVENT_OR_RUN_RECORD_NOT_CURRENT_AUTHORITY | `70d395953b1abace93a1c880cfe700c186b71df9` |
| S038 | [logs/daily/2026-12-12.md](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/logs/daily/2026-12-12.md) | METADATA_ONLY | HISTORICAL_EVENT_OR_RUN_RECORD_NOT_CURRENT_AUTHORITY | `5d911dfde3be37b3a7b4ef485359d86be44189b1` |
| S039 | [logs/daily/2026-12-13.md](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/logs/daily/2026-12-13.md) | METADATA_ONLY | HISTORICAL_EVENT_OR_RUN_RECORD_NOT_CURRENT_AUTHORITY | `421260e59f34a48ede980195141bd523b62a891c` |
| S040 | [logs/daily/2026-12-14.md](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/logs/daily/2026-12-14.md) | 內容已讀 | HISTORICAL_EVENT_OR_RUN_RECORD_NOT_CURRENT_AUTHORITY | `de035bd8ef45fdff239215d616097166a07c656a` |
| S041 | [logs/decision-log.md](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/logs/decision-log.md) | 內容已讀 | HISTORICAL_EVENT_OR_RUN_RECORD_NOT_CURRENT_AUTHORITY | `1518a6303d4e36c3789c394512abb6d6db0bd7b3` |
| S042 | [logs/gpt-migration.md](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/logs/gpt-migration.md) | 內容已讀 | HISTORICAL_EVENT_OR_RUN_RECORD_NOT_CURRENT_AUTHORITY | `2487888cb43ff189ef69bedbcc6b15fa7a2aff0d` |
| S043 | [logs/pending-items.md](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/logs/pending-items.md) | 內容已讀 | HISTORICAL_EVENT_OR_RUN_RECORD_NOT_CURRENT_AUTHORITY | `1085c424afa567214861e425a0da5d05b782cf51` |
| S044 | [logs/weekly/.gitkeep](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/logs/weekly/.gitkeep) | METADATA_ONLY | HISTORICAL_EVENT_OR_RUN_RECORD_NOT_CURRENT_AUTHORITY | `c094c5ec40f1a69229bfe6cc0c8f26589bbb2c3c` |
| S045 | [protocols/communication.md](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/protocols/communication.md) | 內容已讀 | CURRENT_RULE_OR_ROLE_SEE_EFFECTIVITY_04 | `a042e7fe61354b5984ce56f090ce537ea8eb7e09` |
| S046 | [protocols/escalation.md](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/protocols/escalation.md) | 內容已讀 | CURRENT_RULE_OR_ROLE_SEE_EFFECTIVITY_04 | `c42ea4dce8387e7441d6d8294f753e31b9be739d` |
| S047 | [protocols/identity.md](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/protocols/identity.md) | 內容已讀 | CURRENT_RULE_OR_ROLE_SEE_EFFECTIVITY_04 | `5bde47e14ce88f491a3af3d1d8ec055a70646b9c` |
| S048 | [protocols/incident-response.md](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/protocols/incident-response.md) | 內容已讀 | CURRENT_RULE_OR_ROLE_SEE_EFFECTIVITY_04 | `977476213104a5c3260b12bbc3a98e13c093997e` |
| S049 | [protocols/permission-matrix.md](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/protocols/permission-matrix.md) | 內容已讀 | CURRENT_RULE_OR_ROLE_SEE_EFFECTIVITY_04 | `5cec101e146f830b0eebd41e49a2e66c7bc70b22` |
| S050 | [protocols/privacy-and-security.md](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/protocols/privacy-and-security.md) | 內容已讀 | CURRENT_RULE_OR_ROLE_SEE_EFFECTIVITY_04 | `e607c160d0a0b8cffed21bef7b260f4a6ce1fbb1` |
| S051 | [protocols/task-lifecycle.md](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/protocols/task-lifecycle.md) | 內容已讀 | CURRENT_RULE_OR_ROLE_SEE_EFFECTIVITY_04 | `a99b2304dff7d2b7b7f2901f45fffecdb603ea8b` |
| S052 | [state/bots/README.md](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/state/bots/README.md) | 內容已讀 | STATE_SNAPSHOT_OR_REGISTRY_NOT_RUNTIME_PROOF | `5d7426b19f09c19e0fb8540cf49124970bc18ee3` |
| S053 | [state/bots/chief-of-staff.json](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/state/bots/chief-of-staff.json) | 內容已讀 | STATE_SNAPSHOT_OR_REGISTRY_NOT_RUNTIME_PROOF | `04b835e79c7dcc5cdeba28202dd31c3ce9573a10` |
| S054 | [state/bots/dr-eggbot-v2.json](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/state/bots/dr-eggbot-v2.json) | 內容已讀 | STATE_SNAPSHOT_OR_REGISTRY_NOT_RUNTIME_PROOF | `78ec012a5207f7527d5d946ec8775b1cfbe01ade` |
| S055 | [state/bots/external-angel.json](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/state/bots/external-angel.json) | 內容已讀 | STATE_SNAPSHOT_OR_REGISTRY_NOT_RUNTIME_PROOF | `72b8b7538c0005cc9ec3d7e8830131577c04bd6c` |
| S056 | [state/bots/grok-bot.json](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/state/bots/grok-bot.json) | 內容已讀 | STATE_SNAPSHOT_OR_REGISTRY_NOT_RUNTIME_PROOF | `42b3893bf3b9ceb275c0225348f52893d076c0c5` |
| S057 | [state/bots/headhunter.json](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/state/bots/headhunter.json) | 內容已讀 | STATE_SNAPSHOT_OR_REGISTRY_NOT_RUNTIME_PROOF | `39449949d593cdf4d446eb5e155a383879b3b8ee` |
| S058 | [state/bots/health-coach.json](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/state/bots/health-coach.json) | 內容已讀 | STATE_SNAPSHOT_OR_REGISTRY_NOT_RUNTIME_PROOF | `29cef6a9d30713942ef81712e7b880e6409e5f08` |
| S059 | [state/bots/internal-angel.json](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/state/bots/internal-angel.json) | 內容已讀 | STATE_SNAPSHOT_OR_REGISTRY_NOT_RUNTIME_PROOF | `8b4ad0000f496f55d7b8063173064895b0fddcfc` |
| S060 | [state/bots/life-steward.json](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/state/bots/life-steward.json) | 內容已讀 | STATE_SNAPSHOT_OR_REGISTRY_NOT_RUNTIME_PROOF | `be6b77cce22b3c374db825d466c3d43261e6b8cc` |
| S061 | [state/bots/publishing-producer.json](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/state/bots/publishing-producer.json) | 內容已讀 | STATE_SNAPSHOT_OR_REGISTRY_NOT_RUNTIME_PROOF | `8fd7f095a1c11f33a8ff2524d3d8f66960c86c2f` |
| S062 | [state/bots/rotaract-secretary.json](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/state/bots/rotaract-secretary.json) | 內容已讀 | STATE_SNAPSHOT_OR_REGISTRY_NOT_RUNTIME_PROOF | `bee5e841aad09b4ae781f5cd9833161a58c99b41` |
| S063 | [state/bots/xk-architect.json](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/state/bots/xk-architect.json) | 內容已讀 | STATE_SNAPSHOT_OR_REGISTRY_NOT_RUNTIME_PROOF | `aa12f264dc6ecf40f808bb27d791013228af9d93` |
| S064 | [state/bots/xk-design.json](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/state/bots/xk-design.json) | 內容已讀 | STATE_SNAPSHOT_OR_REGISTRY_NOT_RUNTIME_PROOF | `29e8b837dfc523cab49e20eb2946c0ce192ae1c4` |
| S065 | [state/bots/xk-dev.json](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/state/bots/xk-dev.json) | 內容已讀 | STATE_SNAPSHOT_OR_REGISTRY_NOT_RUNTIME_PROOF | `56fe5ea6b1117e75b4747433459351e0ea99706a` |
| S066 | [state/bots/xk-gm.json](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/state/bots/xk-gm.json) | 內容已讀 | STATE_SNAPSHOT_OR_REGISTRY_NOT_RUNTIME_PROOF | `088b12919edcb3c666a2c8fc751edc6ba3415217` |
| S067 | [state/bots/xk-ops.json](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/state/bots/xk-ops.json) | 內容已讀 | STATE_SNAPSHOT_OR_REGISTRY_NOT_RUNTIME_PROOF | `bf8a8bb07f4af16ed10cdfdc4dbe2a11754b213d` |
| S068 | [state/bots/xk-qa-security.json](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/state/bots/xk-qa-security.json) | 內容已讀 | STATE_SNAPSHOT_OR_REGISTRY_NOT_RUNTIME_PROOF | `97f6574538da62692e3066eb1fe1cd79d7f32954` |
| S069 | [state/bots/xk-sales.json](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/state/bots/xk-sales.json) | 內容已讀 | STATE_SNAPSHOT_OR_REGISTRY_NOT_RUNTIME_PROOF | `0cbd26f834f479a31e1d38b7b7b4d0e1a359e616` |
| S070 | [templates/agent-handoff.md](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/templates/agent-handoff.md) | 內容已讀 | TEMPLATE_SUBORDINATE_TO_RULES | `18418cbe3a01af5d26d382a3aa898b561093ee18` |
| S071 | [templates/briefing-run-record.md](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/templates/briefing-run-record.md) | 內容已讀 | TEMPLATE_SUBORDINATE_TO_RULES | `94593396afe00a5bbbff61ea6e2fa8233ac53c7d` |
| S072 | [templates/weekly-review.md](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/templates/weekly-review.md) | 內容已讀 | TEMPLATE_SUBORDINATE_TO_RULES | `8d1146889eea5961eb349f5f3567ce8043e4583a` |
| S073 | [vision/group-vision.md](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/vision/group-vision.md) | 內容已讀 | STRATEGIC_INTENT_NOT_OPERATIONAL_AUTHORIZATION | `f9a049cdde98972da3b37befcb15b50b4d4f09e1` |

## 完整目錄結構

以下是固定Tree的全部檔案；不增加假設路徑。未見AGENTS.md、程式套件、CI workflow或可部署服務程式；這只描述本庫，不否認外部Bot平台另有設定。

```text
README.md
ROUTING.md
TODO_LIST.md
chief-of-staff.md
external-angel/README.md
external-angel/audits/apex-v2-consistency-audit.md
external-angel/audits/apex-v2-correction-plan.md
external-angel/audits/apex-v2-cross-review.md
external-angel/audits/apex-v2-gate1-acceptance.md
external-angel/business-interface.md
external-angel/career-manager.md
external-angel/governance/cross-system-protocol.md
external-angel/governance/responsibility-matrix.md
external-angel/governance/security-and-privacy.md
external-angel/protocols/access-control.md
external-angel/protocols/incident-response.md
external-angel/publishing-producer.md
external-angel/rotaract-secretary.md
internal-angel/README.md
internal-angel/campaigns/README.md
internal-angel/campaigns/campaign-template.md
internal-angel/campaigns/seren-2027-001-baby-welcome.md
internal-angel/campaigns/seren-2027-002-home-relocation.md
internal-angel/campaigns/seren-2027-003-wedding.md
internal-angel/departments/family-steward.md
internal-angel/departments/health-coach.md
internal-angel/departments/leisure-planner.md
internal-angel/departments/life-steward.md
internal-angel/governance/campaign-protocol.md
internal-angel/governance/responsibility-matrix.md
internal-angel/governance/task-lifecycle.md
internal-angel/state/campaign-schema.json
internal-angel/state/dashboard-schema.json
internal-angel/templates/campaign-review.md
internal-angel/templates/weekly-ops-report.md
logs/briefing-runs.md
logs/daily/2026-12-11.md
logs/daily/2026-12-12.md
logs/daily/2026-12-13.md
logs/daily/2026-12-14.md
logs/decision-log.md
logs/gpt-migration.md
logs/pending-items.md
logs/weekly/.gitkeep
protocols/communication.md
protocols/escalation.md
protocols/identity.md
protocols/incident-response.md
protocols/permission-matrix.md
protocols/privacy-and-security.md
protocols/task-lifecycle.md
state/bots/README.md
state/bots/chief-of-staff.json
state/bots/dr-eggbot-v2.json
state/bots/external-angel.json
state/bots/grok-bot.json
state/bots/headhunter.json
state/bots/health-coach.json
state/bots/internal-angel.json
state/bots/life-steward.json
state/bots/publishing-producer.json
state/bots/rotaract-secretary.json
state/bots/xk-architect.json
state/bots/xk-design.json
state/bots/xk-dev.json
state/bots/xk-gm.json
state/bots/xk-ops.json
state/bots/xk-qa-security.json
state/bots/xk-sales.json
templates/agent-handoff.md
templates/briefing-run-record.md
templates/weekly-review.md
vision/group-vision.md
```

## 敏感資料與可分享範圍

報告只記資料類別、行號與雜湊，不重印個人敏感值。獨立evidence/snapshot內的原始來源副本只供本機核對，不放入可分享報告壓縮包。公開庫內既有資訊的移除／歷史處置是待決策事項，本輪未執行。

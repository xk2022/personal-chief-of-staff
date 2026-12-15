# 證據索引

本輪證據是版本查核、候選資料、文件QA與隔離Patch驗證；不產生Grok R證據。F／C／S／H／U／D／P／R分類沿既有契約，D與P不能證明平台能力。

- 基準：[fixed-baseline](fixed-baseline.json)、[resumed-main-recheck](resumed-main-recheck.json)、[repository-before](repository-before.json)、[prior-assets](prior-assets.json)。
- 管理方向：[需求索引](task-requirements.md)、[決策追溯](decision-traceability.json)、[唯一權威](layer-and-authority-map.json)。
- 逐檔來源與候選hash：[core](core-materialization.json)、[roles](role-materialization.json)、[legacy](legacy-materialization.json)、[history](history-retention.json)、[完整mapping](current-to-target-map.json)。
- Prompt及安裝：[prompt-plan](prompt-plan.json)、[prompt-metrics](prompt-metrics.json)、[38依賴／前置](install-prerequisites.json)、[保存方案](security-storage-plan.json)。
- 本輪驗證：[design-validation](design-validation.json)、[patch-validation](patch-validation.json)、[patch-file-list](patch-file-list.json)、[候選全樹manifest](candidate-file-manifest.json)、[封包前最終查核](final-integrity.json)。

固定來源URI及原004 provenance只定位前輪版本，並非要求安裝者依賴原工作區路徑；本包必要守則與模型均在candidate-tree內。機器雜湊不是秘密值或實際授權證據；查到source不代表可轉交、可寫或可跨域。原件缺失、平台未驗及安全問題留在QA external gaps，不因文字修正而關閉。

# 候選Patch審閱方式

此Patch沒有正式套用授權。固定來源為main Commit `61a9c99f279882eee8c10d3a359fbd47a526294d`、Tree `b89247206b8c23e87aefd57405dd43531865f42a`。

[candidate.patch](candidate.patch)採Git相容的forward-only binary literal：每個變更只攜帶新候選內容與舊blob SHA，**不含刪除的原私人值或reverse payload**。可讀變更請看[規則差異](rule-diff-and-mapping.md)與[完整候選樹](target-tree.txt)；逐檔舊／新SHA及新增理由在[映射](../evidence/current-to-target-map.json)，不是用二進位編碼取代人工審閱。

本輪已在隔離`/tmp`副本執行`git apply --check`、實際套用及全樹139檔SHA核對，未作用目標Repo。另驗重複套用拒絕、候選README合成漂移拒絕，及固定原73檔在隔離副本的重建；含原值暫存副本於檢查後刪除，未納包。完整結果見[Patch證據](../evidence/patch-validation.json)。這是本機文件QA，不是正式遷移或Grok Runtime驗收。

未來即使取得正式變更授權，也先核不可變來源、原Owner、逐路徑版本及安全處置；main有新變更時重新產候選，不覆蓋別人修改。此Patch刻意不提供原私值，不能用`git apply -R`作回復。真正回復需原Owner受控前像或核准固定來源，逐路徑確認無合法新事件及隱私風險，不能重新公開removed私值。Bot、Memory、排程、通知及已消耗Token的回復不在本輪scratch證明範圍，詳見[回復計畫](order-and-rollback.md)。

# PCS-ARCH-005｜V3.0 守則與遷移候選交付

本包提供完整可審閱候選，**未生效、未安裝、未遷移**。最終文件覆核與封裝狀態見 [manifest](manifest.json)；保留 `RUNTIME_VALIDATION_DEFERRED`、`IMPLEMENTATION_NOT_AUTHORIZED`。完成後停止於 `WAITING_FOR_RUNTIME_VALIDATION_AND_MIGRATION_APPROVAL`。

固定 main 為 `61a9c99f279882eee8c10d3a359fbd47a526294d`，Tree 為 `b89247206b8c23e87aefd57405dd43531865f42a`；恢復工作區後再次唯讀查核，與參考基準一致。原本機 HEAD 與遠端 main 的 Commit 不同，但 73 個檔案內容一致，保留原 checkout，未 fetch、checkout、commit 或覆寫。詳見 [基準](evidence/fixed-baseline.json)、[重新查核](evidence/resumed-main-recheck.json)、[原本機狀態](evidence/repository-before.json)。002／003／004 ZIP、manifest 與原件雜湊核對見 [前輪資產](evidence/prior-assets.json)。原001／16份報告及F08原件仍未取得；不補造、不重跑整套健檢。

## 從這裡覆核

| 要覆核的成果 | 入口 |
|---|---|
| 精簡最高原則、五核心與日常入口 | [候選 README](candidate-tree/README.md)、[路由](candidate-tree/ROUTING.md) |
| 完整候選檔案樹 | [139檔樹](migration/target-tree.txt)、[逐檔雜湊](evidence/candidate-file-manifest.json) |
| 唯一規則權威與四層邏輯分工 | [48規則登錄](candidate-tree/protocols/rule-authority.json)、[核准決策追溯](evidence/decision-traceability.json) |
| 11角色契約與A/B/C Prompt | [角色入口](candidate-tree/ROUTING.md#roles)、[配置契約](candidate-tree/runtime/grok/bot-definition.md)、[字元與上下文量測](installation/prompt-context-metrics.md) |
| 新舊差異、73路徑處置與理由 | [可讀差異](migration/rule-diff-and-mapping.md)、[逐檔映射](evidence/current-to-target-map.json) |
| 可檢查、尚未套用的候選Patch | [candidate.patch](migration/candidate.patch)、[格式與驗證邊界](migration/patch-review.md) |
| 逐Bot安裝準備及回復 | [安裝手冊](installation/guide.md)、[17×11計畫](installation/bot-plans.json)、[遷移順序與回復](migration/order-and-rollback.md) |
| 平台、安全與歷史保留限制 | [38依賴及實測對照](evidence/install-prerequisites.json)、[三層保存](evidence/security-storage-plan.json)、[歷史保留](evidence/history-retention.json) |
| 本輪必要驗證及非作者覆核 | [驗證摘要](migration/validation-summary.md)、[本機驗證](evidence/design-validation.json)、[QA報告](qa/independent-qa.md) |

## 本輪收斂結果

完整樹包含 **73個原路徑＋66個必要新增檔案，沒有刪除原路徑**。005不強迫四組實體目錄，角色卡沿原路徑，舊治理入口改引用單一權威。48個Rule ID由6個Constitution範圍與004既有42個操作規則組成；模型、配置與Prompt是有版本的投影，不能另授權。

004處置基準保留原數字：46 KEEP／19 SIMPLIFY／4 REFACTOR／4 ARCHIVE。005實際候選為22 KEEP／43 SIMPLIFY／4 REFACTOR／4 ARCHIVE，25筆必要改類逐檔說明理由與影響。KEEP、原位歷史、完整原正文保留與byte完全相同分欄記錄；去敏化歷史投影不冒充原件，原歷史仍在固定來源。本候選不修改原庫、歷史或可見性，正式安全處置另授權。

11組Prompt均有A最小自足、B條件載入、C無外載退路。A為804–914字元，C為812–920字元；只計可複製正文的Unicode code points，UTF-8 bytes及B片段去重另列。T0／T1沒有額外必讀政策文件，事實仍依需要查獲准來源。未取得Grok tokenizer，不估Token、費用或節省率，不把字數縮短視為服務驗收。

九態、31條合法轉換、81格矩陣及004再開guard保留；使用者日常只需知道「到哪、缺什麼、誰接」。不為一般詢問建單、不為公司另建私人平行工單、不要求無效收到回覆、不新增狀態同步喚醒。

17份S快照分7私人、8公司、2外部，不等於17個live Bot；4個未映射私人邏輯角色只準備契約／技能，不自動建Bot。公司與外部Bot不由私人重寫Prompt。Work Mode完整保留、Alfred統一受理且分域具權執行；純Office退出仍待外部handler、部署與讀取者定位，真任務、排程、家庭主控板、Campaign、Home Assistant與歷史保留。

## 停在候選審閱

Grok原生003-G、CT01–08、38項平台依賴、live bindings、技術資料隔離、08:00／09:00提醒差異、公司切色操作者及Office外部相依仍待核。F08原件與PCS2-SEC-01是不同議題；受限掃描不保證secret-free，也不證明原公開歷史已清除。003維持GROK_RUNTIME_ACCESS_BLOCKED，本輪沒有Grok Runtime PASS。

所有正式Repository、Bot、Prompt、Memory、Schedule、Permission、Profile、Remote、Deployment變更均為NO；只在目標Repo外寫候選及隔離暫存QA。新增支出NT$0。封包排除作者helper、原始私值副本及倒退Patch payload；政策禁止納入秘密，受限檢查不保證secret-free。具體封裝範圍與逐檔SHA-256由manifest固定。

# PCS-ARCH-005 文件與隔離副本驗證

只針對005新增／修改內容進行必要驗證；未重跑先前全部28／24項情境，未做Grok平台實測。機器可讀結果在[design-validation.json](../evidence/design-validation.json)，非作者覆核另見[QA](../qa/independent-qa.md)。

| 範圍 | 本輪核對 |
|---|---|
| 完整候選 | 73原路徑＋66新增，無原路徑刪除；139檔、48唯一Rule owner |
| 文件可攜 | 候選樹397個Markdown本機連結、561個結構化JSON引用及fragment可解析；56份JSON可讀。外部正式來源是版本定位，未重新全面查詢 |
| 狀態契約 | 九態31邊／81格與004一致，包括Closed同ID具權再開、歷史epoch與失敗退回；不從快照推定已驗收 |
| Schema／Prompt | 3份Schema、2份合成契約範例、11個Bot配置結構通過；33份A/B/C完整、無自動安裝／grant／tool binding；字元與來源hash一致 |
| 安裝前置 | 17S×11欄、7／8／2分域、4未映射不建Bot、38依賴完整映射；003-G／CT／安裝執行數皆0 |
| 歷史與真服務 | 53舊路徑投影hash、10份原歷史正文、12 byte-preserved檔；17S／6 task refs／13 routines（9 enabled、4 paused）保留；敏感label投影不可用於匯入live |
| 安全 | 候選文本4類憑證模式未命中；只是受限檢查，不保證無秘密或已解決公開歷史。F08／PCS2-SEC-01維持獨立待核 |
| Patch及回復 | 127筆變更（61修改＋66新增）只含新literal；隔離套用139檔hash一致、重套拒絕、漂移拒絕、原73檔重建一致；未套目標Repo |
| 零變更 | 原73檔hash／本機HEAD／clean狀態、002–004 ZIP hash未變；Grok實測0，正式外部寫入0 |

本輪9個小型桌面推演：T0/T1直接服務、多成果並行及原窗口、待簽核／正式驗收分證、動態來源／缺件、額度與原Bot恢復、受控再開、無外載Prompt降級、Work Mode與純Office分離、17S安裝與去敏化前像。逐案輸入意圖、預期文件行為及Rule引用在機器證據V12；均為DESIGN_SIMULATION，不是Runtime PASS。

原Campaign schema與既有實例差異照留並揭露，未把去敏化投影當可部署實例，也未靠改schema宣稱已修平台。真正來源權限、承接回執、原對話可達、scheduler/Profile、長期記憶及隔離能力仍屬未驗。

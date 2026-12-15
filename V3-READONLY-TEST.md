# Grok 唯讀鎖版測試入口｜PCS V3.0 005A 草稿

此草稿未正式生效、未安裝；RUNTIME_VALIDATION_DEFERRED／IMPLEMENTATION_NOT_AUTHORIZED。現在只建立工作分支與draft PR，沒有執行任何Grok測試，也不合併。

## 鎖定版本及範圍

從本PR描述／使用者提供的**完整40字元head commit SHA**取得檔案，所有讀取固定同SHA，不用移動中的main、branch HEAD、PR合成merge SHA或舊記憶冒充最新版。清冊[V3-FILES.json](V3-FILES.json)由Git commit保護，manifest不記自己的SHA以避免自引用；各其他發布檔有獨立SHA-256與Git blob hash。先確認repo是xk2022/personal-chief-of-staff。

日常文件測試限清冊`default_readable_paths`的105份非歷史候選與3份本次metadata；另16份歷史／相容導航僅有明確歷史追溯需要且已有授權時才讀。不得掃整棵main樹、讀舊reviews／ZIP、被排除28檔或跟外部來源連結取資料。來源URL與S引用不是本輪讀取許可或live binding。若使用者另有公司專案等既有授權，仍需另行明確指定該測試範圍，不由本PR自動延伸。

## 本次可準備的唯讀核對

1. 回報實際宿主／模型／可見工具、查詢時間與所用SHA；Codex連接器能力不能記為Grok能力。讀取會寫Memory、通知或觸發外部副作用時停止受影響操作。
2. 固定SHA讀README、ROUTING及清冊，辨識候選／正式規範、已交付46條規則正文與O01/O02未交付；版本或來源取得失敗就說限制，不靠記憶猜。
3. 按一筆非敏感文件模擬需求，說明主責、交付物、停手線及引用；只讀必要角色／核心段落，不真的派工、發訊、建單、驗收、外發、付款或改公司紀錄。
4. 核對A或C一份內建候選、B按需、原窗口一次、完整WorkMode與排除區的理解；不安裝Prompt、不跨Bot傳訊、不切色、不改Profile／排程／權限、不部署。

每個實際讀取記來源路徑／固定SHA／時間／範圍／結果。只有真正Grok執行與trace才可對該項標Runtime結果；文件QA、設定、歷史與成功讀單一檔不能證整體能力或可靠性。此入口是本次架構唯讀測試的scope說明，不新增日常接單Gate，也不要求故意耗盡額度或新增付費資源。

# 純 Virtual Office 最小退出候選

規格版：PCS-V3-005-candidate-0.1。O規則在本檔為唯一候選權威；模型與Prompt為投影。候選未生效、未安裝。Runtime：RUNTIME_VALIDATION_DEFERRED；Implementation：IMPLEMENTATION_NOT_AUTHORIZED。總原則與成熟度見[Constitution](../README.md#candidate-status)。

<a id="O01"></a>

## O01｜最小退出邊界

| 相依類別 | 候選處置 | 證明範圍/退出限制 |
|---|---|---|
| 純Virtual Office場景/房間/攝影機/走動/UI renderer/專用靜態資產 | RETIRE_CANDIDATE | 只在定位實際元件並證明純呈現後列精確清單；目前不能杜撰服務名稱/路徑或宣稱已停 |
| 3D webhook、`id=3d` routine與外部handler | UNDECIDED | [chief-of-staff S:25–32](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/state/bots/chief-of-staff.json#L25-L32)的3d是routine ID，非Bot ID；只記頁面觸發，無endpoint/handler/deploy證明。可能混WorkMode，不整筆停用 |
| WorkMode命令/shape/color及結果讀回 | KEEP | 依[獨立W規格](work-mode.md)保留，與Office場景解耦；未驗替代入口前不切斷舊混合依賴 |
| 真Task、Owner、進度與state快照 | KEEP | 原紀錄/快照有管理價值，不能整批刪`state/bots/`、重置state或搬/重開工單 |
| 真Routine、通知與排程管理 | KEEP | 13S與9前輪ChatGPT C不能當live清單或刪改依據；enabled/paused、時區、到期與受眾保留 |
| 家庭主控板 | KEEP | 是家庭營運/單點狀態入口，不是3D場景；不因Office退出刪schema或主控規則 |
| Campaign | KEEP | 長期工作與歷史責任容器保留，不重開/重派現有家庭案 |
| Home Assistant | OUT_OF_SCOPE/KEEP | 真居家自動化非Virtual Office；不探測設備、不改居家排程、採購或部署 |
| 歷史日誌、稽核及已核決策 | KEEP_IN_PLACE | 保留原位與固定版本來源，不刪舊記錄或改寫歷史來假造退出完成 |
| 外部deployment、snapshot readers與其他consumer | UNLOCATED | 未取得service owner/版本/位置；不宣稱無consumer或退出不影響它們 |

來源還包括[正式通信v0.8/v0.7](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/protocols/communication.md#L100-L136)、[家庭治理](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/internal-angel/README.md)、[Campaign規範](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/internal-angel/governance/campaign-protocol.md)與[休閒/居家職責](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/internal-angel/departments/leisure-planner.md)。本輪不複製家庭明細，只保留功能邊界及必要metadata。

Personal Office與Enterprise Office是保留的兩個業務治理體系，不是要裁撤的Virtual Office UI。公司Bot/工單/排程/QA治理照公司正式來源；不能因私人Office退出變更公司配置。

<a id="O02"></a>

## O02｜依賴保護、退出與回復候選

最小候選順序只針對將來精確變更，不另建日常Gate：

1. 由實際服務owner提供既有handler/revision、deployment metadata、webhook binding及state readers；先取安全的獲准唯讀證據，不探測未知endpoint。
2. 分類純呈現、混合WorkMode、Task/Routine/通知/身份權限依賴。純UI才列退場；混合或未知保持UNDECIDED。
3. 以獨立WorkMode contract設替代入口候選，保留兩命令/shape/原專色/各域授權/序列/原窗口及保護項。W1主候選、W4候選退路；本輪不建服務、不改binding。
4. 未來另核隔離驗收與實際受控scope，先證WorkMode與真服務保護，不靠桌面推演聲稱平台通過。
5. 只有精確asset/service清單、相依解除證據、原owner核准與回復方案齊備，才可另案決定純Office退出操作。本輪不停止/刪除/暫停/部署。
6. 退出後仍需用實際證據核對真Task、Routine、主控板、Campaign、Home Assistant與歷史持續性；未觀測未來執行不能預先說PASS。

回復限原具權操作者、原核准component/binding/版本；先核在途事件與新舊觸發，不用整庫舊快照覆蓋合法新事件，不重建Bot/排程「補洞」，不自動重新啟用已暫停高頻服務。若新WorkMode或真服務有部分失敗，停止受影響退出步驟，保持原紀錄並交原Owner，不擴權/換對話/換帳號補救。

對外部handler、deploy、readers任一未定位，結論維持**不能宣稱可安全停止全部相關服務**。Office本體已退出目標架構，是D決策；部署是否已移除是另一個尚無證據的事實。

## 相容與文件處置

優先保留現有有效路徑及73檔映射。與Office相關舊文字僅可在後續獲准文件變更中簡化純呈現用途、保留真狀態讀取/WorkMode；稽核日誌原位歷史保留，不回寫成「當年不存在」。本規格不要求全部候選目錄或新增長期分支。



## 按需平台能力

必要能力、既有證據、未驗事項、主候選、降級與驗收集中在[38項平台待驗清冊](../runtime/grok/platform-dependencies.json)。這是遷移與能力驗收前置，不是日常接單Gate；沒有Grok Runtime PASS。具體操作仍需原具權角色與該筆有效授權。

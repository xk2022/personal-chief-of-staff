# 任務分流

任務進來先對本表，只載入命中的檔案。啟動時已讀的 `protocols/` 不必重讀。

## 路由表

| 觸發關鍵字 | 歸屬 | 載入 |
| --- | --- | --- |
| 飲食、採買、體重、運動 | 白天使／家庭生活總管／健身教練 | `internal-angel/life-steward.md`、`fitness-coach.md` |
| 家庭、新生兒、老家翻新 | 白天使 | `internal-angel/life-steward.md` |
| 週末、電影、露營、遊戲 | 白天使 | `internal-angel/life-steward.md` |
| 本業、華威、遠雄 | 黑天使 | `external-angel/main-business.md` |
| XK、產品、官網 | 黑天使 ➔ 總經理 | `external-angel/xk-interface.md` |
| 扶青、3502、DRR | 黑天使 ➔ 扶青秘書 | `external-angel/rotaract-secretary.md` |
| KDP、繪本、著色書、低內容書 | 黑天使 ➔ 繪本出版企劃 | `external-angel/kdp-publishing.md` |
| 獵頭、傳產客戶 | 黑天使 ➔ 總經理 ➔ 傳產客戶獵頭專員 | `external-angel/xk-interface.md` |

飲食分流：採買與日常餐食歸家庭生活總管；運動、體重、健康追蹤歸健身教練，並向生活總管回報。體重數值不寫進本 repo。

傳產客戶獵頭專員向 XK SYSTEM 總經理回報（2026-12-11），無獨立規則檔。指揮鏈底層填該專員，並載入總經理窗口與黑天使 README。

關鍵字未列於上表時，停在首席管家，標「待董事長定義」，不猜測歸屬。

## 按需載入

1. 啟動只讀 `protocols/` 三檔。
2. 命中一列後，只讀該列檔案與所屬部門 README。
3. 不為找關鍵字而掃描全庫，也不預先打開無關部門。
4. 同一任務跨內外時，兩條都載入，由首席管家仲裁後再執行。見 `protocols/escalation.md`。

## 跨庫轉譯

個人側內容進入 `company-brain-docs` 的唯一路徑：黑天使 ➔ `external-angel/xk-interface.md`，先去識別化轉譯。
未轉譯的個人、家庭、健康與財務內容不得進入公司 repo。
公司帳號 `system.xk2022` 僅在董事長指定時使用；未指定則維持 personal 帳號 `imomi329`。

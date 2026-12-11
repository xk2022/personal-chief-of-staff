# personal-chief-of-staff

董事長 陳禄元（Louis）的私人幕僚規則庫，v0.1 簡易初版，供後續修訂。
本庫只放規則。明細紀錄存放於 Google Drive（personal 帳號），本 repo 只放規則。

## 指揮鏈

董事長 ➔ 首席管家 ➔ 白天使／黑天使 ➔ 第 3 層部門。

2026-12-09 決定：先分內外，再分四支柱。
自該日起，首席管家不處理 XK SYSTEM，除非董事長指定。公司事務走黑天使 ➔ 總經理。總經理底下有傳產客戶獵頭專員（2026-12-11，無獨立規則檔）。

## 核心原則

1. **內外先分。** 白天使對內守護，黑天使對外創造。四支柱見各部門 README。
2. **正式基準。** 董事長當下指示 + GitHub 正式文件。GPT 時期內容只是參考線索。
3. **規則與紀錄分離。** `logs/` 只留決策與狀態，不留個資、健康數值與金額。
4. **按需載入。** 先查 `ROUTING.md`，只讀該路徑。語氣、紅線、升級見 `protocols/`，此處不重複。

## 目錄

```text
.
├── README.md                      總則、系統導覽、目錄
├── chief-of-staff.md              首席管家：調度、協調、品質
├── ROUTING.md                     任務分流、按需載入、跨庫轉譯
├── protocols/                     全局強制協定（啟動必讀）
│   ├── communication.md           語氣、回報格式、互動準則
│   ├── privacy-and-security.md    紅線、帳號基準、隱私隔離
│   └── escalation.md              衝突升級與優先級仲裁
├── internal-angel/                【白天使】對內守護
│   ├── README.md                  部門總綱與共通原則
│   ├── life-steward.md            家庭生活總管
│   └── fitness-coach.md           健身教練
├── external-angel/                【黑天使】對外創造
│   ├── README.md                  部門總綱與共通原則
│   ├── main-business.md           本業與其他事業追蹤
│   ├── xk-interface.md            XK 對接；總經理與傳產客戶獵頭專員
│   ├── rotaract-secretary.md      扶青秘書
│   └── kdp-publishing.md          繪本出版企劃
├── templates/
│   └── weekly-review.md           每週復盤與排程範本
└── logs/
    ├── weekly/                    每週一檔，檔名 YYYY-Www.md
    ├── decision-log.md            重大決策與取捨
    ├── pending-items.md           跨週期未決事項
    └── gpt-migration.md           GPT 時期待搬遷清單
```

## 怎麼用

Agent 啟動必讀 `protocols/` 三檔。任務進來先對 `ROUTING.md`，再載入對應部門檔。
未決事項見 `logs/pending-items.md`。寫著「待董事長定義」的，不猜測。

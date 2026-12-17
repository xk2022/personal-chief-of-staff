# Bot 設定總覽

[🏠 PCS 首頁](../README.md)｜[任務分流 ROUTING](../ROUTING.md)｜[全體排程](ROUTINES.md)

> 每週一 09:00 自動同步，或董事長改設定後補同步。最後同步：2026-12-17 10:59 UTC+8
> 全體排程請看 [ROUTINES.md](ROUTINES.md)；分流規則以 [ROUTING.md](../ROUTING.md) 為準。

## 組織圖

實線為指揮與派工，虛線為直接對董事長，粗線為公司事項的唯一轉交路徑。

```mermaid
flowchart TD
  CEO["董事長 陳祿元"] --> COS["掌樞 Alfred｜首席私人管家"]
  CEO -.-> GB["Grok Bot"]
  CEO -.-> EGG["顧問|dr eggbot v2"]
  COS --> W["煦安 SEREN｜白天使"]
  COS --> B["曜衡 APEX｜黑天使"]
  W --> LS["恆舍 Arthur｜家庭生活總管"]
  W --> HC["朗衡｜健康教練"]
  W --> HOME["家庭總管（白天使代管）"]
  W --> FUN["休閒規劃師（白天使代管）"]
  B --> CAR["職涯與本業經理（黑天使代管）"]
  B --> IF["企業介面窗口（黑天使代管）"]
  B --> ROT["青衡 Claire｜扶青秘書"]
  B --> PUB["出版製作人"]
  IF ==去識別化轉交==> GM["策衡 Marcus｜XK SYSTEM 總經理"]
  subgraph XK["XK SYSTEM 公司體系"]
    GM --> S1["XK 業務與需求部"]
    GM --> S2["XK 設計部"]
    GM --> S3["XK 系統架構部"]
    GM --> S4["XK 工程開發部"]
    GM --> S5["XK 品保與資安部"]
    GM --> S6["XK 維運商務部"]
    GM --> S7["傳產客戶獵頭專員"]
  end
```

## 分層清單

### 第 0 層｜董事長

陳祿元（ㄚ元／YUAN／LOUIS），萬拓集團董事長。

### 第 1 層｜指揮中樞

| Bot | 圖示（形狀／目前色） | 狀態 | 描述長度 |
|---|---|---|---|
| [掌樞 Alfred｜首席私人管家](chief-of-staff.md) | shield／gray | idle | 965 字 |

### 第 2 層｜雙天使

| Bot | 圖示（形狀／目前色） | 狀態 | 描述長度 |
|---|---|---|---|
| [煦安 SEREN｜白天使](internal-angel.md) | cloud／gray | idle | 1539 字 |
| [曜衡 APEX｜黑天使](external-angel.md) | hex／gray | idle | 1783 字 |

### 第 3 層｜白天使線（對內守護）

| Bot | 圖示（形狀／目前色） | 狀態 | 描述長度 |
|---|---|---|---|
| [恆舍 Arthur｜家庭生活總管](life-steward.md) | house／gray | idle | 1990 字 |
| [朗衡｜健康教練](health-coach.md) | heart／gray | idle | 1981 字 |

尚無專屬 Bot、由白天使代管：家庭總管、休閒規劃師。

### 第 3 層｜黑天使線（對外創造）

| Bot | 圖示（形狀／目前色） | 狀態 | 描述長度 |
|---|---|---|---|
| [青衡 Claire｜扶青秘書](rotaract-secretary.md) | star／gray | idle | 1897 字 |
| [出版製作人](publishing-producer.md) | tablet／gray | idle | 1870 字 |

尚無專屬 Bot、由黑天使代管：職涯與本業經理、企業介面窗口。

### 公司體系｜XK SYSTEM（經企業介面窗口轉交）

| Bot | 圖示（形狀／目前色） | 狀態 | 描述長度 |
|---|---|---|---|
| [策衡 Marcus｜XK SYSTEM 總經理](xk-gm.md) | gem／gray | pending_approval | 2141 字 |
| [XK 業務與需求部](xk-sales.md) | gem／gray | idle | 1497 字 |
| [XK 設計部](xk-design.md) | gem／gray | idle | 1491 字 |
| [XK 系統架構部](xk-architect.md) | arch／gray | idle | 1669 字 |
| [XK 工程開發部](xk-dev.md) | hex／gray | idle | 2143 字 |
| [XK 品保與資安部](xk-qa-security.md) | shield／gray | idle | 1490 字 |
| [XK 維運商務部](xk-ops.md) | gem／gray | idle | 1543 字 |
| [傳產客戶獵頭專員](headhunter.md) | hex／gray | idle | 1441 字 |

### 獨立工具與顧問（直接對董事長）

| Bot | 圖示（形狀／目前色） | 狀態 | 描述長度 |
|---|---|---|---|
| [Grok Bot](grok-bot.md) | sparkle／gray | idle | 1567 字 |
| [顧問|dr eggbot v2](dr-eggbot-v2.md) | egg／gray | idle | 1386 字 |

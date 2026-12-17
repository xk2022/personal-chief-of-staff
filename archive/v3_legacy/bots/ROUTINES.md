# 全體 Bot 排程總表

[⬅ 返回 Bot 設定總覽](README.md)｜[🏠 PCS 首頁](../README.md)｜[排程協定](../protocols/routine-core.md)

> 彙整自各 Bot 的 `state/bots/*.json` routines 欄位（各 Bot 排程 CRUD 當輪自行更新）。最後彙整：2026-12-17 10:59 UTC+8

| Bot | 排程 | 狀態 | 時間／觸發 | 更新 |
|---|---|---|---|---|
| 掌樞 Alfred｜首席私人管家 | 平日早晨信箱重點簡報 | enabled | 週一至五 08:00（CRON_TZ=Asia/Taipei 0 8 * * 1-5） | 2026-12-16T14:19:16+08:00 |
| 掌樞 Alfred｜首席私人管家 | 每週一 Bot 設定同步到 GitHub | enabled | 每週一 09:00（CRON_TZ=Asia/Taipei 0 9 * * 1） | 2026-12-16 11:49 UTC+8 |
| 掌樞 Alfred｜首席私人管家 | 用量每 15% 提醒 | enabled | 每日 12/16/19 檢查，跨 15% 門檻才提醒 | 2026-12-16T12:39:44+08:00 |
| 顧問|dr eggbot v2 | transcript-healthcheck | paused | 週一至五 08:44（已暫停） | 2026-12-16 14:40 UTC+8 |
| 顧問|dr eggbot v2 | routine-healthcheck | paused | 每週一 08:49（已暫停） | 2026-12-16 14:40 UTC+8 |
| 曜衡 APEX｜黑天使 | 每日對外摘要寫入行事曆 | enabled | 每日 21:30（CRON_TZ=Asia/Taipei 30 21 * * *） | 2026-12-16 11:48 UTC+8 |
| Grok Bot | Codex 開發指定到期確認 | enabled | 2027/01/05 09:00 單次 | 2026-12-16 11:50 UTC+8 |
| 朗衡｜健康教練（Ethan） | 週六健康節奏確認 | enabled | 每週六 08:00（CRON_TZ=Asia/Taipei 0 8 * * 6） | 2026-12-16 13:58 UTC+8 |
| 煦安 SEREN｜白天使 | 待產包最終確認提醒 | enabled | 2027/01/12 20:00 單次 | 2026-12-16T13:54:34+08:00 |
| 恆舍 Arthur｜家庭生活總管 | 補齊家庭基本資料詢問（12/11 13:10） | paused | 2026/12/11 13:10（已執行並暫停） | 2026-12-16 13:56 UTC+8 |
| 青衡 Claire｜扶青秘書 | 12/17 10:00 提醒定扶青秘書英文日常名 | paused | 2026-12-17 10:00 UTC+8（一次性，已提醒並暫停，待董事長刪除） | 2026-12-17 10:02 UTC+8 |
| XK 工程開發部 | 追蹤 Little Me Render Dockerfile（Codex Cloud → PR） | paused | @every 15m（高頻，已暫停） | 2026-12-16 11:52 UTC+8 |
| XK 工程開發部 | 追蹤三張 Codex Cloud PR（RMP 骨架／御品園 D-08／隆通貨運 MEDIUM-01） | paused | @every 15m（高頻，已暫停） | 2026-12-16 11:52 UTC+8 |
| XK 工程開發部 | codex-cloud-pr-rmp-s4-01-and-logistics-s4p2-01 | paused | @every 15m（高頻，已暫停） | 2026-12-16 11:52 UTC+8 |
| XK 工程開發部 | codex-cloud-pr-littleme-uat-neon-wildcard-san | paused | @every 10m（高頻，已暫停） | 2026-12-16 11:52 UTC+8 |
| XK 工程開發部 | codex-cloud-pr-rmp-s4-02-and-logistics-s4p2-02 | paused | @every 15m（高頻，已暫停） | 2026-12-16 11:52 UTC+8 |
| XK 工程開發部 | codex-cloud-pr-rmp-s4-03 | paused | @every 15m（高頻，已暫停） | 2026-12-16 11:52 UTC+8 |
| XK 工程開發部 | codex-cloud-pr-logistics-s4p2-02-rate-limit-default | paused | @every 10m（高頻，已暫停） | 2026-12-16 11:52 UTC+8 |
| XK 工程開發部 | codex-cloud-pr-littleme-neon-pg-stat-ssl-proxy | paused | @every 10m（高頻，已暫停） | 2026-12-16 11:52 UTC+8 |
| XK 工程開發部 | Little Me PR 開啟追蹤 | enabled | xk2022/xk-app-littleme pr-opened（事件觸發，非輪詢） | 2026-12-16T21:55:39+08:00 |
| XK 工程開發部 | 隆通限流修補 PR 開啟追蹤 | paused | xk2022/xk-app-logistics pr-opened（事件觸發，已暫停） | 2026-12-16 11:52 UTC+8 |
| XK 工程開發部 | company-brain-pr | enabled | pr-opened xk2022/xk-company-brain-board（第2張卡 feat/company-brain-real-snapshot，一次性） | 2026-12-16T13:00:40+08:00 |
| XK 工程開發部 | xk-adm 頁尾簽名 PR 開啟追蹤 | enabled | xk2022/xk-adm pr-opened | 2026-12-16T21:56:53+08:00 |
| XK 工程開發部 | xk-foundation-identity PR 開啟追蹤 | enabled | xk2022/xk-foundation-identity PR 開啟時 | 2026-12-17T08:55:07+08:00 |
| XK 工程開發部 | identity PR #6 I2 推送複驗 | active | PR #6 pr-pushed／merged／closed（結案自動刪除） | 2026-12-17T10:57:07+08:00 |
| 策衡 Marcus｜XK SYSTEM 總經理 | 隆通補償控制到期提醒 | enabled | 2026/12/28 09:00 單次 | 2026-12-16T14:20:00+08:00 |
| 策衡 Marcus｜XK SYSTEM 總經理 | 提醒刪除 Cloudflare UAT 權杖 | enabled | 2026/12/31 09:00 單次 | 2026-12-16T14:20:00+08:00 |

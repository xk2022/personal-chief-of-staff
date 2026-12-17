# state/bots｜既有助理狀態與排程基準

[🏠 PCS 首頁](../../README.md)｜[Bot 設定總覽](../../bots/README.md)｜[全體排程](../../bots/ROUTINES.md)

> **S 固定基準快照・P 相容文件候選；PCS-ARCH-005／READ_ONLY・PLAN_ONLY。** 同一路徑供審核；不是原執行證據、live 狀態或已安裝配置。原始歷史未改；本投影不表示公開歷史已清除。
> 原始固定來源：[source](https://github.com/xk2022/personal-chief-of-staff/blob/61a9c99f279882eee8c10d3a359fbd47a526294d/state/bots/README.md)；SHA-256 `8b7154bf2f69aa6528770ceafc9102bc32de23fcc9a0c08645756184ba1fbb3f`。非必要私值只由 Owner 在 live 或受控前像核對，不要求重新公開。

保留 17 個原 slug／JSON 路徑與原 top-level 欄位：`slug`、`name`、`zone`、`status`、`status_note`、`tasks`、`routines`、`updated_at`。這是固定來源的 17S，不能稱 17 live；11 logical 角色不代表 11 獨立 Bot，四個未映射項目不自動建立。公司 Bot 由公司具權者管理，不由私人候選覆寫。

## 快照相容性

- status 保留 working／pending_approval／idle 既有含義與來源值，不當成新 Task 狀態。
- tasks 保留原 6 筆及全部 ref 值；只摘要非必要私人 title／status_note。
- routines 保留 13 個原 ID、state、trigger_type：基準 9 enabled／4 paused。`3d` 是 routine ID，不是 Bot。
- 保留必要公開週期標記。健康 08 是 S 基準；與 09 差異待核。未取 live，不稱目前時間或排程已驗。
- 私人單次 schedule_label 的精確日期不重刊；P label 不可用來安裝／重建 scheduler。復原需既有授權 Owner 對 live 或受控前像核對 source/hash/pointer，不要求把私值重新公開。
- 外部 readers、handlers、webhook、deploy 仍 UNLOCATED；不得因此停用主控板、HomeAssistant、真任務或例行服務。

## 原 slug 清單

- [chief-of-staff](../../V3-EXCLUSIONS.md#X12)
- [dr-eggbot-v2](../../V3-EXCLUSIONS.md#X13)
- [external-angel](../../V3-EXCLUSIONS.md#X14)
- [grok-bot](../../V3-EXCLUSIONS.md#X15)
- [headhunter](../../V3-EXCLUSIONS.md#X16)
- [health-coach](../../V3-EXCLUSIONS.md#X17)
- [internal-angel](../../V3-EXCLUSIONS.md#X18)
- [life-steward](../../V3-EXCLUSIONS.md#X19)
- [publishing-producer](../../V3-EXCLUSIONS.md#X20)
- [rotaract-secretary](../../V3-EXCLUSIONS.md#X21)
- [xk-architect](../../V3-EXCLUSIONS.md#X22)
- [xk-design](../../V3-EXCLUSIONS.md#X23)
- [xk-dev](../../V3-EXCLUSIONS.md#X24)
- [xk-gm](../../V3-EXCLUSIONS.md#X25)
- [xk-ops](../../V3-EXCLUSIONS.md#X26)
- [xk-qa-security](../../V3-EXCLUSIONS.md#X27)
- [xk-sales](../../V3-EXCLUSIONS.md#X28)

## 唯一規則來源

- [R01 routine保護](../../protocols/routine-core.md#R01)
- [R02 執行／送達](../../protocols/routine-core.md#R02)
- [T02 Task狀態](../../protocols/task-lifecycle.md#T02)
- [Bot候選契約](../../runtime/grok/bot-definition.md)

---

[🏠 PCS 首頁](../../README.md)｜[Bot 設定總覽](../../bots/README.md)｜[全體排程](../../bots/ROUTINES.md)

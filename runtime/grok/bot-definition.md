# Bot Definition 詳細候選契約

Contract version：PCS-V3-005-candidate-0.1。本契約定義配置的**意義、來源及更新方式**，不代表已安裝的Prompt、API或Grok能力。角色卡只補個別責任與例外；共同規則不複製到每卡。十欄全部必填，但候選可明確null/空集合/NOT_VERIFIED，不能拿未設定作默許。

## 十欄治理與驗證

| 規則ID | 配置 | 層 | 權威來源／可修改者 | 內容及驗證 | 缺失或不支持時 |
|---|---|---|---|---|---|
| <a id="BOT01"></a>BOT01 | Identity | 角色 | D-Q3、固定F角色卡與本輪角色契約；角色維護者按原授權 | role_id/system_id/name；logical/physical/runtime分開，當前physical null | 缺身分停止有副作用工作；不造Bot ID |
| <a id="BOT02"></a>BOT02 | Mission | 角色 | 已核准使命與角色契約；原角色權責人 | statement/authority_refs，使命不能被工具功能改寫 | 不明先釐清，具權低風險整理可做 |
| <a id="BOT03"></a>BOT03 | Responsibility | 角色 | 責任矩陣＋原任務；所屬角色權責人 | deliverables/unique_owner_rule/collaboration_conditions/role_contract_ref | 每成果唯一Owner；不可用主管取代專業Owner |
| <a id="BOT04"></a>BOT04 | Authority | 角色 | G01–G03共用授權/隔離；原核准人 | policy/allowed/approval/prohibited/grant refs，候選grant空 | 工具可寫不授權，外部操作照既有核准 |
| <a id="BOT05"></a>BOT05 | Knowledge Sources | 角色 | K01–K04、資料Owner核准來源 | source_refs/data_boundary/retrieval_scope；不列全客戶表 | 無scope不讀/不轉，過期標待驗 |
| <a id="BOT06"></a>BOT06 | Skills | 角色 | 核准職責與具來源技能；角色維護者 | skill_refs/activation=ON_DEMAND | 名稱不是已取得技能能力；不假裝執行 |
| <a id="BOT07"></a>BOT07 | Tools | 平台 | 平台具權管理者＋實際scope/能力profile | capability_profile_ref/bindings/evidence_status/enabled/capability_refs | 本輪bindings空，未知只保留需求，降級原紀錄/人工 |
| <a id="BOT08"></a>BOT08 | Collaboration | 角色 | C01–C04；原任務Owner與原窗口 | routing/handoff/reply_policy/fallback | 無承接證據不稱派工成功，原窗口不可達不改送 |
| <a id="BOT09"></a>BOT09 | Routines | 平台 | R01–R03與既有scheduler Owner | existing_routine_refs/live_verified=false/auto_create=false | 不安裝/停啟任何schedule，08/09不選 |
| <a id="BOT10"></a>BOT10 | Presentation | 平台 | W01–W03/D-Q8/D2-Q3；各Bot/公司具權人 | work_mode_contract_ref/approved_profile_ref/shape/color/verification | shape及OFF原色讀權威且live核對；本候選null不是取消原設定 |

七個角色欄為Identity/Mission/Responsibility/Authority/Knowledge Sources/Skills/Collaboration；Tools/Routines/Presentation是平台實作需求，不要求不同平台能力對稱。metadata不是第十一個業務欄。各欄Human Owner沿原責任/資料/平台權責，新增Bot不繼承他人帳號、Memory、資料或工具權。

## 版本、更新及本輪候選驗證

metadata含contract_version/candidate_only/runtime_validation/implementation_authorized/kernel_version/installed；installed必須false且必填，不能把未安裝候選改標現行配置。Schema是本契約的機器驗證投影，不能另立授權。005 schema故意限制當前候選physical/runtime/observed refs為null、bindings/grants空、runtime未驗與auto_create=false，防止設計輸出被誤當現行設定。未來若獲准取得實際能力，必須另版schema/profile，附真實scope/來源及R證據；不能改本候選的unknown來宣稱已驗。

每角色配置只引用其[角色契約](../../ROUTING.md#roles)、共用spec及source registry，不硬編所有專案。所有`approved_shape`/`approved_after_work_color`null表示當前配置沒有live讀回；權威原色仍依W02保存，不能拿null覆蓋現有Profile。

候選變更流程：先對照G06原變更授權→修改單一規則來源及對應role exception→更新生成kernel版本與引用→重產角色Prompt快取→對照差異/相容引用/本機schema與必要情境→由原具權人於後續核准範圍操作。這是實作相依與版本維護，不是日常接單Gate；本輪不安裝、不更新任何Bot或Memory，不因版本號自動發訊/排程。

## Prompt載入與降級

Grok外部引用/自動更新尚未驗證。每Prompt保留足以直接使用的最小使命、交付、停手、資料/授權、原窗口及公司邊界；細規則按需讀取或由具權使用者人工提供去敏化小片段。未取得來源時不要求每次讀全Repo，不以缺autoload取消角色；只做內建邊界可證的低風險部分，明示缺件。每個角色提供A最小自足Prompt、B按需清單與C無外部載入降級；三者都只是衍生快取，若和spec不一致，視為生成缺陷，不能取代權威。

[Schema](bot-definition.schema.json)與[角色/Prompt索引](../../ROUTING.md#roles)供候選配置檢查；結構正確不證工具、權限或Runtime已通過。

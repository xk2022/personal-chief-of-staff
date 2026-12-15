# Prompt A／B／C與靜態上下文度量

A為最小自足候選；B是條件載入清單；C是不支援外載時的退路。全部未安裝。字元計實際copyable code的Unicode code points，bytes為UTF-8，不含Markdown包裝；004基準採相同code範圍。**沒有Grok tokenizer或線上用量，不估Token、費用或節省率。**

| 角色 | 004字元 | A字元／bytes | C字元／bytes | B條件項／去重文件 | 基本額外政策文件 |
|---|---:|---:|---:|---:|---:|
| ALFRED | 1301 | 914／2380 | 920／2414 | 14／8 | 0 |
| SEREN | 1308 | 835／2211 | 843／2251 | 13／7 | 0 |
| APEX | 1281 | 826／2194 | 834／2234 | 14／8 | 0 |
| LIFE_STEWARD | 1258 | 804／2154 | 812／2194 | 13／7 | 0 |
| HEALTH_COACH | 1263 | 821／2205 | 829／2245 | 13／7 | 0 |
| FAMILY_STEWARD | 1247 | 821／2177 | 829／2217 | 13／7 | 0 |
| LEISURE_PLANNER | 1254 | 817／2193 | 825／2233 | 13／7 | 0 |
| CAREER_MANAGER | 1283 | 832／2222 | 840／2262 | 13／7 | 0 |
| BUSINESS_INTERFACE | 1303 | 869／2261 | 877／2301 | 16／7 | 0 |
| ROTARACT_SECRETARY | 1234 | 808／2166 | 816／2206 | 13／7 | 0 |
| PUBLISHING_PRODUCER | 1268 | 829／2225 | 837／2265 | 13／7 | 0 |

T0/T1基本必要政策context只有所選A或C本身；事實查詢仍需獲准來源，內容量依任務而定，不納本靜態計數。B每項按when/reason取anchor片段，不要求每次讀全Repo。各段與完整文件大小、來源hash及重疊片段去重結果見[prompt-metrics](../evidence/prompt-metrics.json)。所有條件同時成立的總和只是宣告清單靜態上限，不是每次必讀量，也不是實際模型context；後續來源、轉接封套及工具回應大小未納入。

授權/停手、資料域與公司獨立責任、工程/核准/部署/驗收分離、原窗口一次及不可達不改送、無receipt不假派工、autoload未知及Memory/外部副作用先停仍保留。Prompt為canonical rule摘錄與role-specific責任，不成為第二權威。WorkMode與家庭意願等必要角色邊界未以縮字刪除。

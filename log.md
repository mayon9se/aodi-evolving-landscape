# 知識庫操作日誌（Log）

本檔案採只增不減（Append-only）方式記錄知識庫的每次演化歷程。

---

## [2026-12-01] init | 初始化台灣沿海聚落氣候調適與景觀設計知識庫
* **動作摘要**：依據 `AGENTS.md` 建立 `wiki/` 五大分類資料夾、`index.md` 總目錄與本操作日誌。
* **影響頁面**：`wiki/index.md`, `wiki/log.md`

## [2026-12-01] ingest | 國家氣候變遷科學報告 2024（階段一：全書總覽與章節導航）
* **動作摘要**：掃描 `raw_docs/國家氣候變遷全(20260831修正版).txt` 全書目錄、編撰說明與五大章執行摘要，建立階段一總覽導航頁、原檔行號索引與執行摘要核心指標，並排定階段二優先深讀章節（4.3 海岸、3.4–3.6 臺灣未來推估、4.4.3 養殖漁業與 4.5 生態）。
* **影響頁面**：`wiki/sources/tw_climate_report_2024_overview.md`, `wiki/index.md`, `wiki/log.md`

## [2026-12-01] ingest | 英國雅培廳自然保護區（abbotts_hall.md）
* **動作摘要**：消化 `raw_docs/abbotts_hall.md`，建立 EWT 來源頁、雅培廳案例頁（保留純案例事實、暫不寫入設計推論），並抽出「管理性沿岸調整」、「再野化與 BNG」兩篇概念頁及串聯台灣報告數據的「沿岸擠壓與海平面上升」課題頁。
* **影響頁面**：`wiki/sources/ewt_abbotts_hall.md`, `wiki/cases/abbotts_hall.md`, `wiki/concepts/managed_coastal_realignment.md`, `wiki/concepts/rewilding_and_bng.md`, `wiki/hazards/coastal_squeeze_and_slr.md`, `wiki/index.md`, `wiki/log.md`

## [2026-12-01] ingest | 鹿特丹本騰廣場水廣場（Watersquare Benthemplein.md）
* **動作摘要**：消化 `raw_docs/Watersquare Benthemplein.md`，建立 DE URBANISTEN 來源頁與水廣場案例頁；依討論共識僅建置來源與案例頁（概念與課題留待後續累積再抽），並於設計推論中聚焦「顯水美學」與在地文化記憶／生活節點整合，同時串聯台灣氣候變遷科學報告強降雨與熱島調適趨勢。
* **影響頁面**：`wiki/sources/urbanisten_benthemplein.md`, `wiki/cases/watersquare_benthemplein.md`, `wiki/index.md`, `wiki/log.md`

## [2026-12-01] ingest | 國家氣候變遷科學報告 2024（階段二：4.3 海岸）
* **動作摘要**：深讀 `raw_docs/國家氣候變遷全(20260831修正版).txt` 第 4.3 節（L2741–2913），建立海岸專題來源頁（含《海岸管理法》／《國土計畫》與民眾認同待探索提問）及「美國紐澤西木橋鎮藍田收購計畫」案例頁；同步更新「沿岸擠壓與海平面上升」課題頁，並於「英國雅培廳」案例頁補入 48.6 公頃 vs. 80 公頃跨來源數據比對與台灣西南沿海魚塭／地景記憶之 `[設計推論]`。
* **影響頁面**：`wiki/sources/tw_climate_report_2024_ch04_3_coast.md`, `wiki/cases/blue_acres_woodbridge.md`, `wiki/cases/abbotts_hall.md`, `wiki/hazards/coastal_squeeze_and_slr.md`, `wiki/sources/tw_climate_report_2024_overview.md`, `wiki/index.md`, `wiki/log.md`

## [2026-12-01] ingest | 氣候變遷調適與治理文獻彙整（code_artifact.md 拆分三篇）
* **動作摘要**：依多合一檔拆分規範，將 `raw_docs/code_artifact.md` 拆分為 3 篇獨立 `sources/` 頁面（Chaffin & Gunderson 2016、Kool et al. 2020、TCCIP CT08），並新建「紐西蘭佩托尼管網 DAPP 撤退原型」案例頁及「調適性治理與泛層級理論」、「動態調適政策路徑（DAPP）與管理性撤退」2 篇概念頁（重點轉譯海平面 +0.3/+0.5 m 門檻與台灣 GWL 1.5/2.0℃ 之抽排水與魚塭管線退縮時序）；同步更新雅培廳案例頁（補入 282 vs 287 公頃、支墩牆譯名差異、經費結構與初期溝通關鍵）、管理性沿岸調整概念頁、藍田收購案例頁及沿岸擠壓課題頁。
* **影響頁面**：`wiki/sources/chaffin_gunderson_2016_adaptive_governance.md`, `wiki/sources/kool_2020_petone_dapp.md`, `wiki/sources/tccip_ct08_abbotts_hall.md`, `wiki/cases/petone_water_network_dapp.md`, `wiki/concepts/adaptive_governance_panarchy.md`, `wiki/concepts/dapp_and_managed_retreat.md`, `wiki/cases/abbotts_hall.md`, `wiki/concepts/managed_coastal_realignment.md`, `wiki/cases/blue_acres_woodbridge.md`, `wiki/hazards/coastal_squeeze_and_slr.md`, `wiki/index.md`, `wiki/log.md`

## [2026-12-01] ingest | 香港空氣流通評估（ava.md）
* **動作摘要**：消化 `raw_docs/ava.md`，建立 Ng (2009) 來源頁與「都市通風與微氣候空間介入」概念頁（暫不另建 `hazards/` 頁，留待深讀科學報告 4.7 節時建置），於設計推論中聚焦台灣沿海城鎮／漁港水岸防「屏風樓」與藍綠海風廊道串聯，並於「調適性治理與泛層級理論」補入 SARS 觸發 AVA 制度化對話。
* **影響頁面**：`wiki/sources/ng_2009_hk_ava.md`, `wiki/concepts/urban_ventilation_and_ava.md`, `wiki/concepts/adaptive_governance_panarchy.md`, `wiki/index.md`, `wiki/log.md`

## [2026-12-01] lint | 第 1 次全庫健康檢查（累積 6 次 Ingest）
* **動作摘要**：執行全庫連結、索引同步、Frontmatter、孤兒頁、跨來源矛盾與三軸平衡檢查（共檢視 18 篇內容頁與 `index.md`）。結果：0 斷鏈、0 孤兒頁、0 漏寫 Frontmatter、`index.md` 100% 同步、雅培廳三方數據差異已妥善並列；點出 `urban_ventilation_and_ava.md` 僅 1 條入站連結與 `tw_climate_report_2024_overview.md` 第 5 節預告待更新，並指出「台灣在地案例缺口」與「人文歷史哲學／社會學一手文獻偏少（10/18 頁涵蓋，且偏治理理論）」兩大待補方向。
* **影響頁面**：`wiki/log.md`

## [2026-12-01] lint | 修補跨頁連結與總覽頁預告
* **動作摘要**：依第 1 次 Lint 檢查結果，將 `tw_climate_report_2024_overview.md` 第 5 節過時預告更新為已建置 `wiki/` 頁面之雙向連結，並強化 `urban_ventilation_and_ava.md` 與 `watersquare_benthemplein.md` 之雙向關聯。
* **影響頁面**：`wiki/sources/tw_climate_report_2024_overview.md`, `wiki/cases/watersquare_benthemplein.md`, `wiki/concepts/urban_ventilation_and_ava.md`, `wiki/log.md`

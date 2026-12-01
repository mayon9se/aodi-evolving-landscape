# 香港高密度城市空氣流通評估（AVA）政策與技術指引

本文件整理自香港中文大學建築學系**吳恩融（Edward Ng）**教授於 2009 年發表在國際期刊 *Building and Environment* 的經典論文，系統性記錄了香港在 2003 年 SARS 疫情後，如何以「都市針灸（Urban Acupuncture）」的科學精神建立**空氣流通評估（Air Ventilation Assessment, AVA）**制度與都市設計指引。

## 基本書目資訊（Bibliographic Information）

* **原始標題**：Policies and technical guidelines for urban planning of high-density cities – air ventilation assessment (AVA) of Hong Kong
* **中文譯名**：高密度城市都市規劃之政策與技術指引——香港空氣流通評估（AVA）
* **作者**：Edward Ng（吳恩融，香港中文大學建築學系）
* **發表期刊**：*Building and Environment* (2009), Vol. 44, Issue 7, pp. 1478–1488
* **DOI**：`10.1016/j.buildenv.2008.06.013`
* **關鍵字**：都市通風（Urban ventilation）、高密度城市（High-density city）、都市規劃（Urban planning）、人體戶外熱舒適度（Human urban thermal comfort）

---

## 1. 摘要（Abstract）

### 英文原文
> In 2003, Hong Kong was hit by severe acute respiratory syndrome (SARS) from which many people died. The Hong Kong Government subsequently set up a Governmental Team Clean Committee to investigate possible urban design policies. Team Clean charged the task to the Planning Department, HKSAR. In 2003, it initiated a study titled: "Feasibility Study for Establishment of Air Ventilation Assessment (AVA) System." A number of focused studies were conducted. It eventually led to the technical methodology and guidelines of the air ventilation assessment (AVA) system. Unlike many countries with guidelines for dealing with gust wind problems, AVA is a guideline for weak wind conditions specifically designed to deal with congested urban conditions. The AVA system basically establishes a method for project developers to objectively assess their designs. In 2006, the government of Hong Kong officially adopted the system and required all major publicly funded development projects to undertake the assessment. The scientific and implementation processes leading to the AVA system are reported in this paper.

### 中文翻譯
2003 年，香港遭受嚴重急性呼吸道症候群（SARS）重創，造成多人死亡。香港政府隨即成立「全城清潔策劃小組（Team Clean）」，探討可行的都市設計政策，並責成香港特別行政區政府規劃署負責執行。規劃署於 2003 年啟動了一項名為「建立空氣流通評估（AVA）制度可行性研究」的計畫，並委托香港中文大學建築學系進行多項專題研究，最終發展出空氣流通評估（AVA）制度的技術方法與指引。與許多國家主要針對「強陣風（gust wind）」問題制定的規範不同，香港的 AVA 是一套專為擁擠都市環境下的「弱風條件（weak wind conditions）」而設計的指引。AVA 制度為開發商與設計團隊提供了一套客觀評估其設計方案的方法。2006 年，香港政府正式採納此制度，並規定所有大型政府資助發展項目必須進行空氣流通評估。本文完整報告了促成 AVA 制度誕生的科學研究與政策落實歷程。

---

## 2. 研究背景與核心理念

1. **高密度發展的「沉沒成本」與 SARS 警鐘**：
   * 高密度城市具備土地利用效率高、大眾運輸便捷的優勢，但其代價是自然採光與自然通風難以最佳化，街道常出現空氣停滯（stagnant air）。
   * 2003 年 SARS 疫情促使社會反思建築與都市環境衛生，研究團隊提出以科學為基礎的「**都市針灸（Urban Acupuncture）**」概念，透過精準改善都市風環境，兼顧市民的生理與心理長期熱舒適度（Thermal Comfort）與健康。
2. **「風越多越好（The More the Better）」原則**：
   * 國際風工程多關注高樓下洗強風對行人的安全威脅；但在炎熱潮濕且建築極度密集的香港，核心問題是「無風與空氣停滯」。因此，AVA 的核心精神在於**不阻擋盛行風進入、減少行人高度的無風停滯區**。
3. **熱舒適度與微風需求**：
   * 結合 Baruch Givoni 的戶外熱舒適度研究與香港氣象數據，在夏季均溫 $28^\circ\text{C}$ 的陰涼處，行人需要約 $1.0\text{–}1.5\text{ m/s}$ 的微風才能維持熱舒適；然而目前香港街道行人層（離地 $2\text{ m}$）風速與高空邊界層（$500\text{ m}$）風速之比值僅約 $0.05\text{–}0.1$，亟需透過規劃介入提升通風率。

---

## 3. AVA 技術評估指標與方法（Technical Guide）

AVA 採用風洞試驗（主要工具）或計算流體力學（CFD）進行量化評估，並以**風速比（Wind Velocity Ratio, $VR_w$）**作為客觀評估指標：

$$VR_w = \sum_{i=1}^{16} F_i \times VR_i = \sum_{i=1}^{16} F_i \times \left(\frac{V_{pi}}{V_{\infty i}}\right)$$

* **$V_{\infty}$**：不受地面粗糙度與建築物影響的風邊界層頂部風速（代表基地的自然風潛力）。
* **$V_p$**：考慮周圍建築物影響後，離地 $2\text{ m}$ 高（行人高度）的實際風速。
* **$VR_i$ 與 $F_i$**：綜合考量 16 個風向的風速比，並乘以各風向出現的氣象機率（$F_i$）加權計算。$VR_w$ 數值越高，代表建築設計對自然風的阻礙越小。
* **兩大空間評估指標**：
  1. **地盤空間平均風速比（$SVR_w$）**：沿基地邊界（間隔 $10\text{–}50\text{ m}$）及主要路口、出入口設置測點，評估開發案對「緊鄰周邊」風環境的影響。
  2. **局部空間平均風速比（$LVR_w$）**：在基地外圍半徑 $H$（基地內最高建築物高度）的評估區內，每 $200\text{–}300\text{ m}^2$ 均勻設置行人測點（模型需涵蓋半徑 $2H$ 的周邊環境），評估開發案對「整體街區」通風的衝擊。

---

## 4. 四階段政策推行藍圖（Policy Implementation）

為兼顧執行效率與科學嚴謹度，研究建議分四階段循序推進：

| 階段 | 名稱 | 核心內容與推動方式 |
| :--- | :--- | :--- |
| **Stage A** | **初期性能導向評估**（Initial performance-based evaluation） | 採「建議性」機制並由政府大型工程率先示範（2006 年正式實施）。透過比較不同設計方案的 $VR_w$，選出「較佳方案（towards a better future）」，並修訂《香港規劃標準與準則》（HKPSG）第 11 章。 |
| **Stage B** | **都市氣候圖**（Urban climatic map） | 借鏡德國卡塞爾（Kassel）與日本東京經驗，整合氣象、地形與都市肌理資料，繪製香港都市氣候圖，標示急需改善的弱風熱島區與必須保留的關鍵通風廊道。 |
| **Stage C** | **標準化性能評估**（Performance-based evaluation with standards） | 建立香港整體風環境的基準標準（Benchmark），使開發案不僅是內部方案比較，更能直接與法定標準進行檢核。 |
| **Stage D** | **量化設計指引**（Quantitative guidelines） | 透過反覆實證測試，歸納出建築高度變化、街谷高寬比、立面通透度等明確參數指標；符合量化指引的設計可豁免繁瑣的風洞測試，降低開發成本。 |

---

## 5. 十大定性都市設計指引（Qualitative Urban Design Guidelines）

論文第 10 節針對高密度城市提出十項具體的通風設計準則，供規劃師與建築師在設計初期依循：

1. **通風廊道／風道（Breezeway / Air path）**：利用道路、休憩用地與低矮建築走廊建構風道，將盛行風引入市區內陸，並避免在風道上方設置突出阻礙物。
2. **街道網格座向（Orientation of street grids）**：主要幹道與通風廊道應與盛行風向**平行，或夾角不超過 $30^\circ$**，以最大化風力穿透。
3. **休憩空間串聯（Linkage of open spaces）**：將公園、廣場與線性綠帶沿盛行風向串聯成連續的通風走廊，廊道兩側維持低矮建築。
4. **海濱用地（Waterfront sites）**：海濱是海陸風進入城市的門戶，臨海建築應避免形成連綿不絕的「屏風樓」，以免阻擋海風吹入內陸。
5. **非建築用地（Non-building area）**：大型開發基地應避免過度緊湊的建築量體，透過規劃非建築用地（NBA）、建築退縮及將建築長邊平行於風向配置，保留通風間隙。
6. **建築物高度（Building heights）**：採「階梯式高度（Stepped height）」配置，**迎風面建築較低、背風面逐漸升高**，有助於將高空風氣流向下導引至街道層。
7. **平台／基座規模（Scale of podium）**：香港常見覆蓋率達 $100\%$、高約 $15\text{ m}$ 的大型商場平台（Podium）嚴重阻礙行人層通風並縮小空氣容積。建議在平台底層開設通風廊道、增加退縮，或採用**階梯退縮式平台（Terraced podium）**引導下洗氣流「沖刷（wash out）」街道污染物。
8. **建築物布局（Building disposition）**：建築物之間應保留足夠間距（gap），並採交錯排列（staggered arrangement）；塔樓宜緊貼面向主要街道的平台邊緣，使高樓下洗氣流能直接抵達行人層。
9. **遮蔭、綠化與涼爽建材（Shading, greenery and cool materials）**：種植高大且樹冠寬闊的喬木提供遮蔭，同時避免低矮灌木阻礙行人層空氣流動；鋪面與立面採用高太陽反射率的涼爽建材（如含白色骨材的鋪面）並善用大型水體降溫。
10. **突出阻礙物（Projecting obstructions）**：減少橫跨街道的巨型架空行人天橋；街道招牌應優先採用**直立式（vertical type）**而非橫跨街道的懸掛式，以減少對街道風道的阻擋。
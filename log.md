# 動物資料庫 LLM Wiki - 活動日誌 (Activity Log)

> 本文件為不可修改舊記錄的追加日誌（Append-only log）。每次執行 Ingest、Query 沉澱或 Lint 健檢維護時，LLM 均需以固定前綴 `## [YYYY-MM-DD] <操作類型> | <主旨說明>` 記錄操作摘要。

---

## [2026-11-16] init | 初始化動物資料庫 LLM Wiki 架構與核心規範
- **執行動作**：
  - 根據 Andrej Karpathy LLM Wiki 模式建立繁體中文版 `AGENTS.md` 維護準則。
  - 建立三層目錄結構：`raw/assets/`、`wiki/entities/`、`wiki/concepts/`、`wiki/habitats/`、`wiki/syntheses/`、`wiki/sources/`。
  - 初始化全庫導航文件 `index.md` 與時間軸日誌 `log.md`。

## [2026-11-16] ingest | 攝入原始文獻 RAW-2024-TBB-01 (台灣黑熊生態研究)
- **來源文檔**：`raw/2024-taiwan-black-bear-ecology.md`
- **新建與更新頁面**：
  - 新建文獻摘要：`wiki/sources/source-2024-taiwan-black-bear-ecology.md`
  - 新建物種實體：`wiki/entities/台灣黑熊.md`
  - 新建生態概念：`wiki/concepts/庇護種.md`
  - 新建生態概念：`wiki/concepts/冬季適應與非真正冬眠.md`
  - 新建棲息環境：`wiki/habitats/台灣中低海拔闊葉林.md`
- **交叉關聯**：建立台灣黑熊之種子傳播角色、殼斗科堅果依賴與山豬吊套索威脅的雙向連結。

## [2026-11-16] ingest | 攝入原始文獻 RAW-2023-LC-01 (淺山石虎現況評估)
- **來源文檔**：`raw/2023-leopard-cat-conservation.md`
- **新建與更新頁面**：
  - 新建文獻摘要：`wiki/sources/source-2023-leopard-cat-conservation.md`
  - 新建物種實體：`wiki/entities/石虎.md`
  - 新建生態概念：`wiki/concepts/路殺威脅.md`
  - 新建棲息環境：`wiki/habitats/台灣淺山農林生態系.md`
  - 擴散更新概念：在 `wiki/concepts/庇護種.md` 中補充石虎在淺山之次級庇護種案例。
  - 擴散更新棲地：在 `wiki/habitats/台灣中低海拔闊葉林.md` 中補充中低海拔與淺山交界帶之生態重疊關係。

## [2026-11-16] query & synthesis | 沉澱跨物種專題比較
- **產出篇章**：`wiki/syntheses/台灣大型與中型食肉目物種保育比較.md`
- **整合維度**：對比台灣黑熊與石虎之體型、食性策略（雜食傳播者 vs 純肉食防害天敵）、活動空間梯度（高山深林 vs 人口密集淺山）與非自然致死因子（山豬吊套索 vs 路殺與毒餌）。
- **更新索引**：登錄各頁面至 `index.md`，維持全庫零孤島（Zero-orphan）的高連結度。


## [2026-11-16] ingest | 攝入原始文獻維基百科條目 (台灣雲豹)
- **來源文檔**：`raw/wiki-taiwan-clouded-leopard.md`（取自維基百科版本 95424609）
- **新建與更新頁面**：
  - 新建文獻摘要：`wiki/sources/source-wiki-taiwan-clouded-leopard.md`
  - 新建物種實體：`wiki/entities/台灣雲豹.md`（收錄分類爭議、樹棲伏擊生態、13年滅絕調查、原民神話與再引入討論）
  - 新建生態概念：`wiki/concepts/物種滅絕與再引入.md`（探討滅絕標準、IUCN再引入原則與在地文化認同衝擊）
  - 擴散更新實體：`wiki/entities/台灣黑熊.md`（補充排灣/魯凱/布農族黑熊與雲豹互畫花紋神話，以及陸域體型之最生態位對稱）
  - 擴散更新實體：`wiki/entities/石虎.md`（建立雲豹滅絕後唯一原生貓科動物之雙向關聯）
  - 擴散更新概念：`wiki/concepts/庇護種.md`（新增台灣雲豹作為歷史頂級庇護種案例）
  - 擴散更新棲地：`wiki/habitats/台灣中低海拔闊葉林.md`（補充雲豹作為歷史頂級掠食者之生態角色）
  - 擴散更新專題：`wiki/syntheses/台灣大型與中型食肉目物種保育比較.md`（加入雲豹滅絕後的食肉目生態位變遷）
- **標註學術與法規爭議**：
  - 標註 1862 史溫侯依短尾命名亞種 vs 2017 IUCN 貓科分類群組（Kitchener et al.）以分子證據判定亞種不成立之分歧。
  - 標註 2014 IUCN 判定絕滅（EX）vs 台灣官方名錄考量原民傳統信仰未除名之法規分歧。
  - 標註引進亞洲雲豹進行再野化生態復育 vs 原住民族「非原生神獸」之文化爭議。
- **維護狀態**：完成雙向交叉引用，更新 `index.md`。


## [2026-11-16] ingest | 攝入原始文獻維基百科條目 (黑嘴端鳳頭燕鷗)
- **來源文檔**：`raw/wiki-chinese-crested-tern.md`（取自維基百科版本 93767202）
- **新建與更新頁面**：
  - 新建文獻摘要：`wiki/sources/source-wiki-chinese-crested-tern.md`
  - 新建物種實體：`wiki/entities/黑嘴端鳳頭燕鷗.md`（收錄三色喙辨識、混群營巢生態、2000年馬祖世紀重現、無人島繁殖地與連江縣縣鳥象徵）
  - 新建生態概念：`wiki/concepts/拉撒路物種.md`（闡述長年被判定滅絕後奇蹟重現的生態機制，對照黑嘴端鳳頭燕鷗與台灣雲豹）
  - 新建棲息環境：`wiki/habitats/無人島礁與海岸濕地生態系.md`（涵蓋馬祖燕鷗保護區、澎湖雞善嶼玄武岩與西南沿海河口濕地）
  - 擴散更新概念：`wiki/concepts/物種滅絕與再引入.md`（補充黑嘴端鳳頭燕鷗作為滅絕判定之反例與拉撒路希望）
  - 擴散更新概念：`wiki/concepts/庇護種.md`（補充黑嘴端鳳頭燕鷗作為海洋島礁與燕鷗群體的頂級旗艦庇護種）
  - 擴散更新實體：`wiki/entities/台灣雲豹.md`（在滅絕判定與野外重現希望中補充與黑嘴端鳳頭燕鷗之拉撒路對照）
- **標註重要生態與歷史洞見**：
  - 闡明前線軍事禁區歷史對無人島礁燕鷗族群客觀形成的「意外保護傘效應」。
  - 記錄極度依賴大鳳頭燕鷗進行混群營巢的集體防衛策略。
- **維護狀態**：完成雙向交叉引用，更新 `index.md`。


## [2026-11-16] research & presentation | 台灣雲豹歷史與保育物種對比專題發表
- **執行動作**：
  - 依據 `wiki/` 既有知識編撰研究筆記：`notes/20261116-台灣雲豹歷史與保育物種對比研究.md`（完全基於 Wiki 原創知識編譯，並於末尾隔離外部延伸論文推薦）。
  - 建立 12 頁簡報逐頁內容大綱與講者講稿：`slides/20261116-台灣雲豹歷史與保育物種對比/outline.md`。
  - 開發現代簡約科技風 HTML 互動式簡報：`slides/20261116-台灣雲豹歷史與保育物種對比/presentation.html`（含 `index.html`），具備幾何線條裝飾、全螢幕播放、鍵盤控制、講者備忘抽屜（N鍵）與全覽網格（ESC鍵）。
  - 於 `AGENTS.md` 規範增訂「5.4 研究筆記與簡報發表流程 (Research & Presentation SOP)」。

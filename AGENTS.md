# AGENTS.md - 動物資料庫 LLM Wiki 維護規範

本文件是「動物資料庫 LLM Wiki」的架構規範與 Agent 維護準則（Schema）。
當 LLM（如 Claude Code, Codex, Antigravity Agent 等）在此知識庫工作時，必須嚴格遵守本規範，以確保 Wiki 具備**可持續累積、高度雙向連結、版本一致性與可追溯性**。

---

## 1. 核心理念與願景 (Core Philosophy)

本知識庫遵循 Andrej Karpathy 提出的 **LLM Wiki** 模式：
- **超越傳統 RAG**：傳統 RAG 在每一次提問時重新檢索片段，知識無法積累。LLM Wiki 則將吸收的知識**預先編譯並持續更新**為結構化、相互關聯的 Markdown 知識庫。
- **持續累積的複合資產 (Compounding Artifact)**：每攝入一篇新資料，LLM 不僅摘要該文獻，更會將其洞見**擴散更新**至既有的物種實體、概念、棲地與生態關係頁面中，修正舊知、標註矛盾。
- **人機協作分工**：
  - **人類（你）**：負責挑選高品質原始來源、決定探索方向、提出深入問題、掌握研究主軸。
  - **LLM（Agent）**：擔任專職的「知識庫工程師」，負責冗長的整理、交叉引用、頁面建立、索引更新、矛盾檢查與日誌記錄。
  - **工具搭配**：Obsidian 作為知識庫瀏覽與圖譜導航介面（IDE），LLM 擔任程式設計師，Markdown Wiki 即是程式碼庫。

---

## 2. 三層架構 (Three-Layer Architecture)

```
[ Layer 1: Raw Sources (原始文獻層) ]  ---> 唯讀真實來源 (Source of Truth)
               │ (LLM 讀取與提取)
               ▼
[ Layer 2: The Wiki (知識庫層) ]      ---> LLM 擁有並全權維護的結構化知識網
               ▲
               │ (依循規範與工作流)
[ Layer 3: The Schema (AGENTS.md) ]  ---> 規範 LLM 行為準則與格式契約
```

1. **原始文獻層 (`raw/`)**：
   - 包含未經修改的原始文章、論文筆記、觀察記錄、Web Clipper 剪輯網頁、圖片（存放於 `raw/assets/`）。
   - **核心鐵律：唯讀（Immutable）**。LLM 只能讀取，嚴禁修改或刪除此目錄下的檔案。
2. **Wiki 知識庫層 (`wiki/`)**：
   - LLM 產生的 Markdown 文件集合，包含實體頁、概念頁、棲地頁、綜合比較頁與文獻摘要頁。
   - **核心鐵律：LLM 完全擁有（LLM-Owned）**。LLM 負責創建、修訂、建立雙向連結與消弭衝突。
3. **規範層 (`AGENTS.md`)**：
   - 本檔案，定義維護規範、命名法、分類體系、範本結構與標準作業流程（SOP）。

---

## 3. 目錄結構與檔案佈局 (Directory Layout)

```text
TAICA_HW9/
├── AGENTS.md                  # 本維護規範檔案
├── index.md                   # 全 Wiki 內容目錄索引（LLM 每次更動必更新）
├── log.md                     # 時間軸操作紀錄（不可修改舊紀錄，僅追加）
├── raw/                       # 原始來源目錄（唯讀）
│   └── assets/                # 原始文獻隨附圖片與附件
└── wiki/                      # Wiki 核心目錄（由 LLM 維護）
    ├── entities/              # 動物物種實體頁面（如：台灣黑熊.md、石虎.md）
    ├── concepts/              # 生態學與生物學概念（如：庇護種.md、冬眠機制.md）
    ├── habitats/              # 棲息地與生態系（如：台灣中低海拔闊葉林.md）
    ├── syntheses/             # 深度綜合比較與專題（如：台灣中大型食肉目保育比較.md）
    └── sources/               # 針對 raw/ 原始文獻的獨立抽取摘要與筆記
```

---

## 4. 命名與 Obsidian 格式規範 (Conventions)

### 4.1 檔案命名規範
- 實體頁面（Entities）：以物種常用中文正式名稱命名（例如 `台灣黑熊.md`、`石虎.md`），若有亞種或爭議於內文或別名（aliases）處理。
- 概念頁面（Concepts）：以中文核心名詞命名（例如 `路殺威脅.md`、`夜行性.md`）。
- 棲地頁面（Habitats）：以明確地理與植被類型命名（例如 `台灣中低海拔闊葉林.md`）。
- 原始來源摘要（Sources）：以 `source-<日期或簡短ID>-<標題關鍵字>.md` 命名。

### 4.2 Obsidian 雙向連結與關聯性
- 實體與概念間必須高度網狀化，大量使用雙向連結：`[[頁面名稱]]` 或 `[[頁面名稱|顯示文字]]`。
- 避免死連結（Broken links）與孤島頁面（Orphan pages）。每次提及已存在的物種、概念或棲地，應主動加入雙向連結。
- 支援 Obsidian 的 Mermaid 語法繪製生態食物鏈、親緣關係圖或族群消長圖。

### 4.3 YAML Frontmatter 標準格式
所有 `wiki/` 下的文件均需包含 YAML Frontmatter：

```yaml
---
title: "台灣黑熊"
aliases: ["Formosan Black Bear", "臺灣黑熊", "Ursus thibetanus formosanus"]
type: entity # 可選: entity | concept | habitat | synthesis | source
category: "哺乳綱/食肉目/熊科"
scientific_name: "Ursus thibetanus formosanus" # 僅 entity 適用
iucn_status: "VU" # 易危 (Vulnerable)，僅物種實體適用
tags:
  - animal/mammal
  - region/taiwan
  - conservation/endangered
created: 2026-11-16
updated: 2026-11-16
sources:
  - "[[source-2024-taiwan-black-bear-ecology]]"
---
```

---

## 5. 標準作業流程 (Core Workflows)

### 5.1 來源攝入流程 (Ingest SOP)
當使用者在 `raw/` 放入新來源（例如 `raw/article-xxx.md`）並要求攝入時，執行以下 8 個步驟：

1. **閱讀與解析 (Read)**：完整研讀 `raw/` 中的新文獻，提取物種分類、生態習性、棲地需求、威脅因子、族群數據等核心事實。
2. **建立文獻抽取頁 (Create Source Summary)**：在 `wiki/sources/` 建立 `source-<ID>.md`，記錄來源元資料、核心發現與關鍵引文。
3. **擴散更新物種實體 (Update/Create Entities)**：
   - 若為新物種：依物種模板在 `wiki/entities/` 建立完整頁面。
   - 若為已知物種：將新發現補充至既有頁面（如更新族群數量估計、補充新的食性觀察）。
4. **擴散更新概念與棲地 (Update/Create Concepts & Habitats)**：
   - 提取新文獻涉及的生態概念（如「路殺」、「棲地破碎化」）與棲地類型，更新或新增至 `wiki/concepts/` 與 `wiki/habitats/`。
5. **交叉查驗與矛盾標註 (Flag Contradictions)**：
   - 若新資料與既有 Wiki 頁面的陳述衝突（例如族群估計數字不同、分類系統變更），**嚴禁直接刪除舊知**，應在頁面中設立 `> [!WARNING] 爭議與文獻分歧` 區塊，並陳兩份來源說法。
6. **編織雙向連結 (Interlink)**：在新舊頁面之間建立雙向連結。
7. **維護索引目錄 (`index.md`)**：將新建立或修改的頁面更新至 `index.md`，並附上單行精簡摘要。
8. **追加日誌 (`log.md`)**：以指定格式追加一行記錄。

### 5.2 查詢與綜合流程 (Query SOP)
當使用者針對 Wiki 提問時（例如「比較台灣黑熊與石虎面臨的主要人為威脅」）：

1. **查閱索引 (`index.md`)**：快速定位相關頁面。
2. **深度研讀與綜合**：開啟對應的實體頁、棲地頁與概念頁，提煉跨頁面觀點，給出具結構、具引用的答案。
3. **沉澱回 Wiki (File Back to Wiki)**：
   - 若產出的答案具有長期參考價值（例如跨物種深度比較矩陣、生態食物網綜合），**主動詢問使用者或直接將其儲存**至 `wiki/syntheses/`。
   - 同步更新 `index.md` 與 `log.md`。

### 5.3 知識庫健康檢查流程 (Lint SOP)
當使用者發出 `/lint` 或要求維護檢視時，全面掃描 `wiki/`：

1. **孤島檢查 (Orphans)**：找出沒有任何入站連結（Inbound links）的頁面。
2. **斷鏈檢查 (Broken Links)**：檢查是否有 `[[未建立的頁面]]`，並評估是否需要建立其存根頁面（Stub）。
3. **矛盾與陳舊資訊 (Contradictions & Stale Claims)**：盤點尚未解決的學術分歧或待確認數據。
4. **產出健檢報告**：向使用者彙報 Wiki 目前的頁面總數、連結密度、發現的問題，並推薦下一步可加入的文獻主題。

### 5.4 研究筆記與簡報發表流程 (Research & Presentation SOP)
當使用者針對特定問題進行深度研究或要求生成研究筆記與簡報時，必須嚴格遵循「**基於知識圖譜的生成與檢查管道 (Graph-Driven Generation & Verification Pipeline)**」：

```mermaid
flowchart TD
    A["① 知識圖譜基底<br>（Wiki 雙向連結網絡）"] --> B["② 圖譜路徑生成<br>（從主題種子展開關聯子圖，映射為大綱）"]
    
    B --> C{"③ 圖譜三重檢查"}
    
    C -->|檢查節點| C1["覆蓋率：是否遺漏核心物種與概念？"]
    C -->|檢查連線| C2["真確性：每句論點是否有對應 Wiki 連線？"]
    C -->|檢查標籤| C3["爭議性：是否如實反映學術與法規分歧？"]
    
    C1 & C2 & C3 --> D["④ 輸出已驗證投影片<br>（零幻覺、邏輯連貫的大綱與簡報）"]

    style A fill:#0f172a,stroke:#38bdf8,stroke-width:2px,color:#f1f5f9
    style B fill:#1e293b,stroke:#f59e0b,stroke-width:2px,color:#fbbf24
    style C fill:#1e293b,stroke:#10b981,stroke-width:2px,color:#6ee7b7
    style D fill:#0f172a,stroke:#a855f7,stroke-width:2px,color:#f1f5f9
```

#### 作業規範與步驟：

1. **嚴格知識庫落地 (Strict Grounding)**：
   - 筆記正文（Notes）**完全依據 `wiki/` 既有頁面內容撰寫**，並維持高密度的雙向連結（`[[物種名]]`、`[[概念名]]`），確保內容為知識庫已編譯之真實成果。
2. **外部文獻隔離 (External Search Quarantine)**：
   - 可進行聯網搜尋探索最新論文或研究，但未經 Ingest 流程之外部資料**嚴禁混入正文事實**，統一列於筆記文末章節 `## 外部延伸探索與待 Ingest 建議文獻`，待使用者指示後再行 Ingest。
3. **筆記檔案存放**：儲存於 `notes/YYYYMMDD-<主題名稱>.md`。
4. **基於圖譜的三重檢查把關 (Graph-Based Verification)**：
   - 生成投影片大綱前，LLM 必須對照 Wiki 知識圖譜執行三項嚴格稽核：
     1. **節點覆蓋率檢查 (Node Coverage)**：確認是否已涵蓋主題半徑內的核心物種實體、生態概念與棲地樞紐節點。
     2. **連線真確性檢查 (Edge Grounding)**：投影片中的每一句事實主張與因果關聯，必須在 Wiki 中存在明確的實質連線，嚴禁未授權之外部幻覺。
     3. **爭議標記對齊 (Contradiction Check)**：比對涉及節點是否具備 `[!WARNING] 爭議`，確保投影片如實反映學術分歧與法規現狀，不妄下絕對結論。
5. **逐頁簡報大綱 (Slide Outline)**：
   - 通過圖譜檢查後，儲存於 `slides/<主題名稱>/outline.md`。
   - 每頁包含：頁碼標題、對應圖譜節點/邊、版面型態、核心要點、視覺呈現建議、**演講者備忘講稿 (Speaker Notes)**。
6. **互動式 HTML 簡報 (Interactive Slide Deck)**：
   - 儲存於 `slides/<主題名稱>/presentation.html`（及 `index.html`）。
   - 遵循「現代簡約科技風」，具備幾何圖形裝飾、暗黑微光底色、鍵盤導航（左右鍵/空白鍵）、進度條、講者備忘抽屜（N鍵）與全覽網格（ESC鍵）。
7. **日誌與索引登記**：同步於 `log.md` 記錄產出軌跡。

---

## 6. 頁面範本 (Page Templates)

### 6.1 物種實體頁面範本 (Entity Template)
```markdown
---
title: "物種中文名"
aliases: ["英文名", "俗名"]
type: entity
category: "綱/目/科"
scientific_name: "學名"
iucn_status: "LC/NT/VU/EN/CR"
tags:
  - animal/類別
  - conservation/等級
created: YYYY-MM-DD
updated: YYYY-MM-DD
sources:
  - "[[來源檔案名稱]]"
---

# 物種中文名 (*學名*)

## 1. 分類地位與基本特徵
- **界門綱目科屬**：...
- **體型形態**：...
- **生理特徵**：...

## 2. 生態習性與食性
- **活動模式**：[[晝行性]] / [[夜行性]]
- **食性分類**：肉食 / 草食 / 雜食
- **社會結構與領域**：...

## 3. 棲地分佈與環境偏好
- **主要棲地**：[[相關棲地頁面]]
- **海拔與地理分佈**：...

## 4. 生態網絡關係
```mermaid
graph TD
    A[物種名稱] -->|捕食| B[[獵物1]]
    A -->|捕食| C[[獵物2]]
    D[[天敵/競爭者]] -->|競爭/掠食| A
```

## 5. 保育現況與主要生存威脅
- **IUCN 等級**：...
- **主要威脅**：[[路殺威脅]]、[[棲地破碎化]]
- **保育計畫與法律保護**：...

## 6. 關聯頁面
- 概念：[[概念1]], [[概念2]]
- 棲地：[[棲地1]]
- 參考文獻：[[來源1]]
```

### 6.2 生態概念頁面範本 (Concept Template)
```markdown
---
title: "概念名稱"
type: concept
tags:
  - concept/ecology
created: YYYY-MM-DD
updated: YYYY-MM-DD
---

# 概念名稱

## 定義與生態學意義
...

## 關鍵機制與影響因素
...

## 關聯物種案例
- [[物種A]]：在該物種中展現的具體現象...
- [[物種B]]：...

## 相關保育應對措施
...
```

---

## 7. 日誌格式規範 (`log.md`)

`log.md` 必須嚴格保持 append-only 格式，每條記錄以 `## [YYYY-MM-DD] <操作類型> | <主旨>` 開頭，方便 Unix 工具（如 grep、tail）解析：

```markdown
# Wiki 活動時間軸 (Activity Log)

## [2026-11-16] init | 初始化動物資料庫 LLM Wiki 架構與核心規範
- 建立 `AGENTS.md` 規格書
- 建立目錄層級 `raw/`, `wiki/entities/`, `wiki/concepts/`, `wiki/habitats/`, `wiki/syntheses/`, `wiki/sources/`
- 初始化 `index.md` 與 `log.md`
- 攝入示範物種資料：台灣黑熊、石虎
```

---

## 8. 防錯守則與邊界 (Guardrails)

1. **不可變原則**：永遠不要修改 `raw/` 內的任何檔案。
2. **客觀陳述學術分歧**：若不同文獻對物種族群數量或分類有歧異，記錄差異與各自依據，不妄下定論。
3. **維護雙向連結一致性**：建立新頁面時，至少要在 1 個既有頁面建立連往該頁面的連結，並在 `index.md` 登錄。
4. **全繁體中文輸出**：維護文件、頁面內文與日誌均使用繁體中文，學名、特定專業英文名詞保留原名並列。

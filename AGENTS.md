# 巴勒斯坦 Tatreez 幾何圖樣 LLM Wiki 操作手冊（AGENTS.md）

本文件定義「各地區巴勒斯坦 Tatreez 幾何圖樣」知識庫的架構、命名規範、頁面格式與 AI 維護流程。本 Wiki 採用 **GitHub 友善純 Markdown 架構**，以公開知識百科與教學導向為目標，並維持嚴謹的文獻溯源。

---

## 1. 專案目錄與職責邊界

```text
├── AGENTS.md              # 本文件：專案規範、Schema 與作業流程
├── index.md               # 全站總目錄（按分類條列頁面與一行摘要）
├── log.md                 # 編修日誌（紀錄每次 INIT / INGEST / UPDATE / LINT）
├── raw/                   # 不可變原始資料區（PDF、網頁擷取全文、書目紀錄）
├── assets/                # 原始圖像歸檔區（圖樣照片、織品特寫、線稿）
│   └── sources.md         # 圖像來源、版權與引用追蹤清冊
└── wiki/                  # LLM 維護之知識頁面區
    ├── regions/           # 【核心 A】各地區刺繡風格總覽
    ├── motifs/            # 【核心 B】單一幾何圖樣與象徵解析
    ├── techniques/        # 針法、線材、染色與工藝技術
    ├── garments/          # 傳統服飾結構與刺繡部位
    ├── history/           # 歷史事件、文化轉折與當代傳承
    └── sources/           # 原始文獻獨立摘要與書目頁
```

### 不可變原則（Immutability）
- `raw/` 內的原始檔案**不得修改或刪減**，僅供查核與知識提煉使用。
- 所有知識合成、整理與交叉連結皆寫入 `wiki/`、`index.md` 與 `log.md`。

---

## 2. 語言、命名與連結規範

### 2.1 語言政策
- 全站內文與標題以**繁體中文**撰寫。
- 專有名詞於頁面標題或首次出現時，須以括號附上**英文**與／或**阿拉伯文音譯**（必要時可附阿拉伯文原文），格式例：
  - `柏樹紋（Cypress Tree / Sarou）`
  - `巴勒斯坦長袍（Thob）`
  - `胸口刺繡片（Chest Panel / Qabbeh）`

### 2.2 檔名規範
- 所有資料夾名稱、Markdown 檔名與圖檔檔名，一律使用**英文小寫 `kebab-case`**（僅限 `a-z`、`0-9`、`-`），禁止空白、大寫字母或中文檔名。
- 範例：`ramallah.md`、`sarou-cypress.md`、`tahriri-couching.md`、`post-1948-shift.md`。

### 2.3 GitHub 相容連結規範
- 跨頁連結與圖片引用**一律使用標準 Markdown 相對路徑**，禁止使用 `[[wikilinks]]` 語法，以確保在 GitHub 與主流靜態網站生成器正常瀏覽。
- 範例：
  - 跨目錄頁面連結：`[柏樹紋](../motifs/sarou-cypress.md)`
  - 同目錄頁面連結：`[拉馬拉（Ramallah）](./ramallah.md)`
  - 圖片引用：`![拉馬拉柏樹紋特寫](../../assets/ramallah-sarou-met-01.jpg)`

### 2.4 標準名詞對照表（Canonical Naming & Aliases）
為避免同義異拼造成頁面分裂，統一採用以下標準拼寫作為檔名與主稱，異體拼寫僅作為別名收錄於 `aliases`：

| 標準詞（Canonical） | 建議中文譯名 | 常見異體拼寫 / 別名（Aliases） | 類別 |
| :--- | :--- | :--- | :--- |
| `tatreez` | 巴勒斯坦刺繡（Tatreez） | tatriz, تطريز | 工藝 |
| `thob` | 巴勒斯坦傳統長袍（Thob） | thobe, thawb, ثوب | 服飾 |
| `qabbeh` | 胸口刺繡片（Qabbeh） | qabbah, chest panel, قبة | 服飾部位 |
| `fallahi` | 農村十字繡（Fallahi） | falahi, fallahi cross-stitch | 針法 |
| `tahriri` | 盤金／盤線繡（Tahriri） | couching, couching stitch | 針法 |
| `sarou` | 柏樹紋（Sarou） | saru, cypress tree, سرو | 圖樣 |
| `malak` | 天使翼紋（Malak） | malak motif, angel wing | 圖樣 |
| `kursi-bi-reesh` | 羽椅紋（Kursi bi-Reesh） | chair of feathers | 圖樣 |
| `ramallah` | 拉馬拉（Ramallah） | رام الله | 地區 |
| `bethlehem` | 伯利恆（Bethlehem） | بيت لحم | 地區 |
| `gaza` | 加薩（Gaza） | غزّة | 地區 |
| `hebron` | 希伯侖（Hebron） | Al-Khalil, الخليل | 地區 |
| `jaffa` | 雅法（Jaffa） | Yafa, يافا | 地區 |
| `jerusalem` | 耶路撒冷（Jerusalem） | Al-Quds, القدس | 地區 |
| `galilee` | 加利利地區（Galilee） | Al-Jalil, Northern Palestine | 地區 |
| `beersheba` | 別是巴（Beersheba） | Bir al-Sabi, Negev | 地區 |
| `jellaya` | 靛藍刺繡罩袍（Jellaya） | overcoat dress | 服飾 |
| `shawal` | 流離時期簡裁長袍版型（Shawal / Six-branch） | six-branch dress, aruq | 服飾 |
| `eraqiyyeh` | 希伯侖日常錢幣頭飾（Eraqiyyeh） | wiqayat al-diraham (新娘款) | 服飾配件 |
| `doorway` | 門框與流水鋸齒紋（Doorway & Zigzag） | running water zigzag | 圖樣 |

> 若新匯入文獻出現未收錄的專有名詞，應選定最通用拼法為標準詞並補充更新本表。

---

## 3. 頁面格式與結構規範（Page Schemas）

所有 `wiki/` 頁面頂端皆須包含 YAML Frontmatter。

### 3.1 地區頁（`wiki/regions/*.md`）
```yaml
---
title: 中文地名（English Name）
arabic_name: 阿拉伯文音譯 / 原文
category: region
aliases: []
motifs: []
techniques: []
colors: []
sources: []
updated: YYYY-MM-DD
---
```
固定章節：
1. `## 概述與地理文化定位`
2. `## 色彩、布料與針法特徵`
3. `## 代表幾何圖樣與服飾部位配置`（必須附上連往 `../motifs/`、`../garments/`、`../techniques/` 的相對連結）
4. `## 代表影像`（若無實圖則標註待補）
5. `## 文獻觀點比較與出處`

### 3.2 幾何圖樣頁（`wiki/motifs/*.md`）
```yaml
---
title: 中文圖樣名（English Name / Arabic Transliteration）
arabic_name: 阿拉伯文音譯 / 原文
category: motif
motif_group: 植物 / 天體 / 幾何護符 / 動物 / 建築 / 政治象徵
aliases: []
regions: []
garment_parts: []
techniques: []
sources: []
updated: YYYY-MM-DD
---
```
固定章節：
1. `## 概述與文化象徵`
2. `## 幾何構造與視覺特徵`（明確記錄：對稱軸、基本幾何單元、邊框與重複排列方式、常見配色與針法密度）
3. `## 流傳地區與服飾部位`（必須雙向連結至 `../regions/` 與 `../garments/`）
4. `## 原始圖樣影像`（引用 `../../assets/` 圖檔，並附完整圖說與來源）
5. `## 文獻觀點比較與出處`

### 3.3 輔助維度頁（`techniques/`、`garments/`、`history/`）
```yaml
---
title: 中文標題（English Name）
category: technique | garment | history
aliases: []
related_regions: []
related_motifs: []
sources: []
updated: YYYY-MM-DD
---
```
內文須說明定義、結構或歷史脈絡，並與相關地區及圖樣建立雙向連結。

### 3.4 資料來源頁（`wiki/sources/*.md`）
```yaml
---
title: 文獻標題
authors: []
year: YYYY
publisher: 期刊／機構名稱
source_url: 原始網址
raw_file: ../../raw/檔名
category: source
updated: YYYY-MM-DD
---
```
固定章節：`書目與來源資訊`、`核心論點摘要`、`涵蓋地區與圖樣索引`、`方法論與資料限制備註`。

---

## 4. 圖像擷取與授權追蹤規範（`assets/`）

由於本 Wiki 定位為公開知識百科，所有圖檔必須維持清楚的來源與授權脈絡：
1. **命名規則**：`<region-or-topic>-<motif-or-subject>-<source-id>-<nn>.<ext>`（全小寫，如 `bethlehem-thob-met-01.jpg`）。
2. **強制登記**：每將一張圖檔存入 `assets/`，必須同步於 [`assets/sources.md`](assets/sources.md) 新增一筆紀錄，包含：檔名、來源文獻、原始影像 URL／頁碼、攝影者或典藏機構、授權與使用備註、引用該圖的 Wiki 頁面連結。
3. **禁止捏造**：若來源網站存在存取限制或僅為純文字論文而無法自動擷取清晰圖檔，**嚴禁使用 AI 生成或替換非原件圖片**；應在 `log.md` 標記「待手動補圖」，並在頁面中先以文字完整描述幾何結構。

---

## 5. 核心作業流程

### 5.1 資料匯入流程（Ingest）
每匯入一份新資料，嚴格依序執行：
1. **保存底本**：將原始 PDF 或網頁內容完整保存至 `raw/`，並記下擷取日期與原始 URL。
2. **擷取圖像**：提取具備圖樣或地區代表性的合法影像存至 `assets/`，更新 `assets/sources.md`。
3. **建立來源頁**：建立 `wiki/sources/<source-id>.md`。
4. **更新與新建知識頁**：提煉地區、圖樣、針法、服飾部位與歷史轉折，更新或新建對應 `wiki/` 頁面，確保**雙核心（地區 ↔ 圖樣）雙向連結完整**。
5. **衝突處理**：當不同文獻對同一圖樣的象徵意義、起源地區或歷史說法出現分歧時，**不可擅自取捨或覆蓋**，必須在「文獻觀點比較與出處」章節並列各方說法並附上來源頁連結。
6. **同步索引與日誌**：更新 `index.md` 的全站目錄，並在 `log.md` 記錄本次 `INGEST` 摘要與受影響頁面。

### 5.2 查詢與綜合（Query）
回答使用者問題時，優先讀取 `index.md` 定位相關頁面，再深入讀取對應 `wiki/` 頁面與來源，所有論述皆須標註來自哪份文獻或頁面；若跨多份資料綜合出新整理，經使用者確認後可將成果回寫進 `wiki/`。

### 5.3 一致性檢查（Lint）
定期或於每批資料匯入後檢查以下項目，並將結果記於 `log.md`：
- `index.md` 是否收錄所有 `wiki/` 頁面且無失效條目。
- 全站所有相對路徑連結與 `assets/` 圖片路徑是否皆可解析（無斷鏈）。
- 是否存在「地區頁有提到圖樣、圖樣頁卻漏掉該地區」的單向孤立連結。
- 是否有未登記於 `assets/sources.md` 的圖檔。
- 專有名詞檔名與拼寫是否符合第 2.4 節對照表。
- 是否所有具爭議或特定歸屬之敘述皆已標註來源引用。

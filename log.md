# 編修日誌（Log）

> 本頁依時間線記錄所有知識庫初始化、資料匯入（INGEST）、更新（UPDATE）與品質檢查（LINT）紀錄。

## [2026-11-29] INIT | 初始化專案架構與規範
- 建立 [AGENTS.md](AGENTS.md)（定義雙核心結構、繁體中文與小寫英文 `kebab-case` 命名規範、GitHub 相對連結格式、標準名詞對照表與圖像授權追蹤規則）。
- 建立 [index.md](index.md)、[log.md](log.md) 與 [assets/sources.md](assets/sources.md)。
- 準備匯入 5 份指定文獻：Alavi Dehkordi (2025)、Darzah、The Met (Wafa Ghnaim, 2024)、ASHI、Jeni Allenby (2002)。

## [2026-11-29] INGEST | 匯入 3 份可公開存取原始文獻與 25 張圖像
- **成功下載並保存至 `raw/`**：
  - `raw/hsaj-alavi-2025.pdf`（Alavi Dehkordi, 2025, HSAJ Vol. 2 No. 1，CC BY 4.0）
  - `raw/darzah-tatreez-by-region.html` 與提取純文字 `raw/darzah-tatreez-by-region.txt`
  - `raw/ashi-what-is-tatreez.html` 與提取純文字 `raw/ashi-what-is-tatreez.txt`
- **圖像擷取與授權登記**：
  - 從 HSAJ PDF 提取 15 張圖（含 Mansour & Anani 1960/1962 四幅十字繡網格圖譜、國會圖書館與 Cooper Hewitt 館藏影像），從 Darzah 下載 9 張圖，從 ASHI 下載 1 張圖，共 **25 張**圖檔存於 `assets/`，並全數登記於 [assets/sources.md](assets/sources.md)。
- **建置完整雙核心知識頁面**：
  - 新建 9 篇地區頁（`wiki/regions/`）、8 篇幾何圖樣頁（`wiki/motifs/`）、3 篇工藝技術頁（`wiki/techniques/`）、2 篇服飾結構頁（`wiki/garments/`）、2 篇歷史脈絡頁（`wiki/history/`）與 3 篇文獻摘要頁（`wiki/sources/`），共 27 篇知識頁面。
  - 更新 [index.md](index.md)。
- **受防機器人閘門阻擋與連結核對紀錄**：
  - `https://www.metmuseum.org/perspectives/tatreez-in-time`：回傳 `Vercel Security Checkpoint`（HTTP 429／互動驗證）。
  - `https://digitalcommons.unl.edu/cgi/viewcontent.cgi?article=1500&context=tsaconf`：回傳 `Cloudflare` 人機驗證頁面（HTTP 403）。經使用者提供該檔案實際 PDF 後確認，`article=1500` 對應的是 **E.J.W. Barber (2002)**《*Ribbons Around the Silk Road—Before Silk*》（`tsaconf/501`，主題為塔里木盆地與愛琴海早期織帶，非巴勒斯坦 Tatreez）；巴勒斯坦服飾論文（Jeni Allenby, 2002）對應頁面應為 `https://digitalcommons.unl.edu/tsaconf/500`。
  - **後續處置**：請使用者確認是否改補 `tsaconf/500`（Allenby, 2002）及手動另存 Met Museum 專文至 `raw/`，再執行新一輪 `INGEST`。

## [2026-11-29] LINT | 全站一致性檢查通過
- **涵蓋率檢查**：`wiki/` 下共 27 篇頁面全數收錄於 [index.md](index.md)（遺漏數：0）。
- **連結有效性**：`index.md`、`log.md`、`assets/sources.md` 與 27 篇 `wiki/` 頁面內所有相對路徑與圖檔引用皆有效（斷鏈數：0），無殘留 `[[wikilinks]]`（數量：0）。
- **圖像授權追蹤**：`assets/` 下 25 張影像檔案皆已登記於 [assets/sources.md](assets/sources.md)（未登記數：0）。
- **命名檢查**：`wiki/` 與 `assets/` 所有檔名均符合小寫 `kebab-case` 規範（違規數：0）。

## [2026-11-29] INGEST | 匯入第 4 份文獻：Wafa Ghnaim / The Met (2024)
- **保存整理底本**：依據使用者上傳之 25 頁 *Tatreez in Time* 列印 PDF 提取完整文物與研究紀錄至 `raw/met-tatreez-in-time.txt`（該列印檔不含網頁實圖，故未新增圖檔至 `assets/`）。
- **新增規範與頁面**：於 [AGENTS.md](AGENTS.md) 補充 `jellaya`、`shawal`、`eraqiyyeh`、`doorway` 等標準詞；新建來源頁 [wiki/sources/ghnaim-met-2024.md](wiki/sources/ghnaim-met-2024.md) 與新圖樣頁 [wiki/motifs/doorway-zigzag.md](wiki/motifs/doorway-zigzag.md)。
- **更新既有頁面（共 10 頁）**：擴充 [ramallah.md](wiki/regions/ramallah.md)、[hebron.md](wiki/regions/hebron.md)、[gaza.md](wiki/regions/gaza.md)、[jerusalem.md](wiki/regions/jerusalem.md)、[sarou-cypress.md](wiki/motifs/sarou-cypress.md)、[pashas-tent.md](wiki/motifs/pashas-tent.md)、[qiladah-moon-lamp.md](wiki/motifs/qiladah-moon-lamp.md)、[eight-pointed-star.md](wiki/motifs/eight-pointed-star.md)、[hujub-amulet.md](wiki/motifs/hujub-amulet.md)、[dyes-and-fabrics.md](wiki/techniques/dyes-and-fabrics.md)、[thob.md](wiki/garments/thob.md)、[post-1948-shift.md](wiki/history/post-1948-shift.md)（共更新 12 頁）。
- **同步索引**：更新 [index.md](index.md)（目前累計 29 篇知識頁面）。

## [2026-11-29] LINT | 第 4 份文獻匯入後全站一致性檢查通過
- **涵蓋率與連結**：`wiki/` 下共 29 篇頁面全數收錄於 [index.md](index.md)（遺漏數：0）；所有相對路徑與圖檔引用皆有效（斷鏈數：0）；`[[wikilinks]]` 殘留數：0。
- **圖像與命名**：`assets/` 下 25 張影像皆已登記於 [assets/sources.md](assets/sources.md)（未登記數：0）；`kebab-case` 檔名違規數：0。



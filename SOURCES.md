# SOURCES.md — 資料來源清單與狀態

判斷標準與來源策略見 [PROJECT.md](PROJECT.md) 第九節。

> **2026-11-30 起，日報不再讀這些來源找比賽**：比賽清單改從公開競賽目錄的資料來（PROJECT.md〇「架構」）。
> 每日執行只在「漏收自查」時，從下方「本輪應讀清單」挑 2 個來源讀列表頁。新增或維護來源是目錄的工作，本檔不再擴充。

最後更新：2026-08-13（階段 A 體檢完成）

## 分區說明

| 區 | 意義 |
|---|---|
| **【啟用】** | 已確認可抓且為公告列表頁，每日蒐集實際使用 |
| **【候選】** | 由下鑽發現的主辦端網址，記命中次數。**不自動啟用**，由使用者挑選升級 |
| **【已體檢】** | 階段 A 完成探測，含修正後網址。精讀來源從這裡挑 |
| **【棄用】** | 體檢失敗或無法定位公告列表頁 |

狀態代碼：`SUCCESS` 成功取得列表／`NEEDS_RENDER` 需瀏覽器渲染／
`NO_LIST_PAGE` 找不到公告列表頁／`DEAD_PATH` 網域正常但該路徑 404／
`PARSE_FAILED` 取得頁面但無法解析公告／`FETCH_FAILED` 網路層無法取得

---

## 階段 A 體檢總計（2026-08-13）

執行者：Antigravity `gemini-3.6-flash` × 8 批平行，工具含 `chrome-devtools-mcp` 無頭 Chromium。

| 狀態 | 筆數 |
|---|---|
| SUCCESS | 81 |
| NEEDS_RENDER | 13 |
| DEAD_PATH（原記為 FETCH_FAILED，經複驗為路徑 404） | 4 |
| PARSE_FAILED | 3 |
| NO_LIST_PAGE | 2 |
| **合計** | **103 / 103** |

### 體檢揭露的核心事實

**1. 原始清單的網址品質極差。** 至少 30 筆原網址是 HTTP 404、302 導回首頁、
或指向錯誤層級（文件下載頁、單一文章內頁、歷屆得獎作品頁）。乙類（政府）尤其嚴重，
13 筆中有 10 筆原網址失效。

這修正了 PROJECT.md 5.2 的歸因：上一輪品質崩潰**不只是因為來源太多**，
更因為**清單本身從未被驗證過**。代理拿到 404 頁面仍要交差，只能抓頁面上任何像列表的東西，
於是產出「研發處側欄選單」這類碎片。

**2. 清單中存在憑空捏造的網址。** 擴充清單的 AI 被明確要求「每個網址都必須實際開啟確認過」，
但實際交出了：

- `ytp.tw`（宣稱為 YTP 少年圖靈計畫）→ 實為**宥通企業 Mail Server 登入頁**，SSL 憑證無效。
  真實官網為 `https://www.tw-ytp.org/`
- `/nss/s/main/p/index` 這個路徑樣板被套用在三所學校（新北高工、三重商工、羅東高工），
  **三所全部 404** — 明顯是依網址規則推測而非實際開啟

**結論：不得因為來源清單宣稱「已驗證」就跳過體檢。**

**3. 純 HTTP 不足的比例約 13%。** 13 筆需瀏覽器渲染（Wix、SPA、ischool AJAX widget、
RPage 動態模組）。若無渲染能力，這些會全部被誤記為失效來源。

**4. 可抓性與活動價值幾乎不相關。** 丙類（大學研發處）可抓性最高（批次 5 為 13/13 SUCCESS），
但最新公告是「就學貸款申請須知」「休學生團體保險」「特聘教授芳名錄」。
真正有活動價值的是甲類主辦端，以及設有**競賽專屬分類頁**的高中職。

**5. worker 會過度推論失敗原因。** 一個 worker 宣稱嘉義高工「網域無 DNS 解析記錄」，
複驗為假：網域正常、HTTP 200，只有單一路徑 404。同一 worker 還違反契約自行往下派子代理。
**教訓：worker 回報的「整站失效」一律需複驗，這正是大安高工誤判的同型錯誤。**

---

## 階段四：來源價值判定（2026-08-15，規劃期一次性）

**依據：** `activities-2026-08-15.md` 中 47 則活動的「公告來源」欄位實際歸戶。
這是規劃期的一次性評估，**交接後不再重做**，執行代理只需照【啟用】區跑。

| 來源 | 貢獻則數 | 其中 A 級 | 評等 | 說明 |
|---|---|---|---|---|
| 高雄高工 競賽公告 | **10** | 3 | ★★★ 核心 | 競賽專用頁，轉發量最大 |
| 獎金獵人 競賽平台 | **10** | 2 | ★★★ 核心 | **貢獻與高雄高工並列第一**，且產出多為學校端未轉發的獨有活動（和泰 AI 黑客松 30 萬、E稅視界、戀風草、自殺防治新詩、LINE 貼圖） |
| 彰化高中 競賽公告 | **9** | 2 | ★★★ 核心 | RPage 競賽專區，3 頁 107 則全遍歷過 |
| 臺南女中 學生競賽 | 4 | 2 | ★★ 有效 | WordPress 分類頁，有 RSS |
| 大安高工 競賽資訊 RSS | 2 | 1 | ★★ 有效 | RSS 含全文，下鑽成本最低 |
| 西松高中 校外競賽公告 | 2 | 1 | ★★ 有效 | |
| 高師大附中 校外競賽與活動 | 2 | 1 | ★★ 有效 | 有 RSS |
| 中學生網站 | 2 | 0 | ★★ 有效 | 小論文與閱讀心得，備審標配 |
| 大里高中 校外活動與競賽 | 2 | 0 | ★ 一般 | |
| 鳳新高中 營隊競賽 | 2 | 0 | ★ 一般 | 有 RSS |
| 斗六高中 營隊研習競賽 | 1 | 0 | ★ 一般 | 有 RSS |
| 全國技藝競賽資訊平臺－商業類 | 1 | 1 | ★★ 有效 | 官方平台，該則可甄審保送 |
| 臺北護理健康大學 學生專題競賽 | **0** | 0 | ☆ 待觀察 | 大學端唯一競賽專屬頁，本輪唯一一則為大專限定 |
| ewant 育網 | **0** | 0 | ★★ 有效 | ⚠ **原註「育網盃 7 月截止」是錯的**，2026 年為 **9/17** 截止。這個錯誤註記讓連續三輪輕忽此來源、漏收育網盃（2026-08-17 查出，詳見 LOG） |
| 旺宏教育基金會 | **0** | 0 | 🕐 季節性 | 報名期 3/1–5/20 |
| AI CUP | **0** | 0 | 🕐 季節性 | 春季賽～5/30；秋季賽秋季開放 |
| 聯發科 智在家鄉 | **0** | 0 | 🕐 季節性 | 報名期～6/18 |
| 教育部 氣候變遷競賽 | **0** | 0 | ❌ 不適用 | 創意實作競賽**僅限大專校院**，高中職不得報名 |
| 臺灣國際科學展覽會 TISF | **0** | 0 | 🕐 季節性 | 全國科展初賽多在上半年 |
| 木柵高工 學習檔案專區 | **0** | 0 | ❌ 移除 | 實為學習歷程行政公告區，25 則中 15 則為收訖明細與上傳時程 |
| 錦和高中 學生競賽 | **0** | 0 | ⚠ 重複 | 預篩 64% 全專案最高，但 9 則全部命中已收錄清單——**它轉發的主辦單位已被其他來源覆蓋** |

### 三條判定結論

**一、命中率低 ≠ 貢獻低。**
獎金獵人第一頁 29 則只有 1 則可用（命中率 3%），但累計貢獻 10 則、與高雄高工並列第一。
**原因是它的產出獨有——學校端不會轉發企業與地方政府主辦的競賽。**
先前僅憑命中率把它降級是錯的判斷，已修正為核心來源，但保留「先讀身分限制欄位」的低成本操作法。

**二、高職轉發端存在覆蓋重疊，邊際效益遞減。**
錦和高中預篩分數最高卻貢獻 0，因為 9 則全部已被其他來源覆蓋。
**前 3 名來源（高雄高工、獎金獵人、彰化高中）貢獻 29/47 = 62%**，
再加同類型高職轉發端只會撞到已收錄清單。

**三、九個來源貢獻 0，但只有兩個該移除。**
其餘七個分別是季節性（4 個，報名期不在當下）、待觀察（2 個）、資格不適用（1 個）。
**不要因為單次執行回報 0 就移除來源** —— 判定前必須先確認是季節、重複、還是真的無效。

### 處置

- **移除**：木柵高工學習檔案專區（性質誤判）、教育部氣候變遷競賽（僅限大專）
- **保留但標季節性**：旺宏、AI CUP、聯發科智在家鄉、TISF —— 依 SOURCES.md 季節清單在報名期前後啟用
- **保留待觀察**：北護學生專題競賽、ewant
- **錦和高中保留**：雖本輪 0 則，但它是覆蓋重疊而非無效；其他來源若失效可作替補

---

## 【啟用】

### 本輪應讀清單（21 個；2026-11-30 起只供漏收自查挑選）

這張表是唯一的應讀清單，一列一個來源。本節以下的段落是選源過程的歷史紀錄，
其中的編號有重複、校名有誤（2026-11-18 實跑查出），執行每日蒐集時不必讀。

| # | 名稱 | 網址 | 怎麼讀（2026-11-18 實測） |
|---|---|---|---|
| 1 | 大安高工 競賽資訊 | https://www.taivs.tp.edu.tw/rssfeeds?a=T0RESTk1ODgxNzE3NDMzODk1MVRDaW50ZWx5&b=T0RESTYyaW50ZWx5&c=T0RESU56UTRNekF6TnpnPTVnVE55Y1ROeElrVGludGVseQ== | curl 直讀 RSS（宣告 iso-8859-1，實為 UTF-8） |
| 2 | 高雄高工 競賽公告 | https://www.ksvs.kh.edu.tw/v4/cpsub/index-race.php | curl；每頁約 60 則，要翻頁 |
| 3 | 鳳新高中 營隊競賽 | https://www.fhsh.khc.edu.tw/aa/營隊競賽 | curl 分類頁（WordPress） |
| 4 | 高師大附中 校外競賽與活動 | https://www.nknush.kh.edu.tw/category/competitions-activities/external-competitions-activities/ | curl 分類頁或分類 feed |
| 5 | 臺南女中 學生競賽 | https://www.tngs.tn.edu.tw/category/文章分類/學生活動/學生競賽/ | 分類 feed 只有最近 10 則，要另讀 HTML 分類頁翻頁；網址含中文需編碼 |
| 6 | 斗六高中 營隊研習競賽 | https://www.tlsh.ylc.edu.tw/affairs/stu-affairs/camp/ | 讀 HTML 分類頁（分類 feed 2026-11-18 回 0 則）；寒假前會一次貼數十則營隊，要翻頁 |
| 7 | 彰化高中 競賽公告 | https://www.chsh.chc.edu.tw/p/403-1009-70.php | curl（RPage） |
| 8 | 西松高中 校外競賽公告 | https://www.hssh.tp.edu.tw/p/412-1000-540.php | curl（RPage） |
| 9 | 大里高中 校外活動與競賽 | https://dlsh.tc.edu.tw/p/403-1068-2145-1.php | curl（RPage） |
| 10 | 全國技藝競賽資訊平臺－商業類 | https://sci-me.k12ea.gov.tw/Contest/ContestAnnounList?c_class=2 | curl |
| 11 | 臺北護理健康大學 學生專題競賽 | https://icd-rnd.ntunhs.edu.tw/p/412-1038-150.php?Lang=zh-tw | curl（RPage） |
| 12 | ewant 育網自主學習競賽 | https://www.ewant.org/local/enterprise/sailpage.php?id=279 | curl；頁面並列歷屆，先確認年份 |
| 13 | 獎金獵人 競賽平台 | https://bhuntr.com/tw/competitions | 列表要渲染並往下捲（第一屏只有 25 則）；**內頁不必渲染**，curl 讀原始 HTML 的 `application/ld+json` 就有完整辦法 |
| 14 | 中學生網站 | https://www.shs.edu.tw/ | curl 首頁 |
| 15 | 旺宏教育基金會 | https://www.mxeduc.org.tw/_layouts/15/WebPages/NewsSearch.aspx | 須渲染 |
| 16 | 北一女中 最新消息（舊表誤記為復興高中） | https://www.fg.tp.edu.tw/news/ | curl；全校綜合公告，競賽比例很低 |
| 17 | 中山女高 最新消息（舊表誤記為成功高中） | https://www.csghs.tp.edu.tw/news/ | curl；全校綜合公告，競賽比例很低 |
| 18 | AI CUP | https://www.aicup.tw/news | 須渲染（Wix）；競賽本體在 aidea-web.tw 的議題頁，也須渲染 |
| 19 | 聯發科技 智在家鄉 | https://geniusforhome.mediatek.com/news | curl 會遇到憑證錯誤，改用渲染 |
| 20 | 臺灣國際科學展覽會 TISF | https://twsf.ntsec.gov.tw/News.aspx | curl |
| 21 | 錦和高中 學生競賽 | https://www.jhsh.ntpc.edu.tw/p/403-1000-51.php?Lang=zh-tw | curl（RPage） |

已停用、不列入應讀：木柵高工 學習檔案專區、教育部 氣候變遷競賽（理由見下方歷史紀錄）。
`fg.tp.edu.tw` 是北一女中、`csghs.tp.edu.tw` 是中山女高；下方舊表寫成復興高中、成功高中是錯的，為保留紀錄未改。

階段 A 體檢後選定的 12 個精讀來源。排序鍵：**競賽專屬列表頁 > 有 RSS > 可抓性**。

### ⚠ 環境分工：Gemini Spark 取不到的來源（2026-08-17）

Spark 是 Google 提供的雲端沙盒，取用網頁的方式與本機不同。以下 5 個來源
**已從 `prompts/daily-collection-standalone.md` 移除，改由本機代理負責**：

| 來源 | Spark 回報 | 判定 | 本機狀態 |
|---|---|---|---|
| 全國技藝競賽資訊平臺（sci-me） | `GOOGLE_EXTENDED_OPT_OUT` | **結構性**：站方對 Google 爬蟲的政策封鎖，重試不會變 | 正常，8/13、8/16 均成功 |
| 中學生網站（shs.edu.tw） | `GOOGLE_EXTENDED_OPT_OUT` | 同上 | 正常 |
| 大安高工 競賽資訊 RSS | RSS 端點未索引、首頁需渲染 | **能力性**：Spark 走索引而非直接 fetch | 正常，直讀 RSS 成本最低 |
| 高師大附中 校外競賽與活動 | `FETCH_ERROR` | ⚠ **可能只是暫時性**，證據不硬（見下） | 正常 |
| 大里高中 校外活動與競賽 | `FETCH_ERROR` | ⚠ 同上 | 正常 |

**這 5 個都不是失效來源，本機一律照舊使用。** 移除只是分工。

**證據強度必須說清楚：** Spark 的 8/15 與 8/17 兩份產出，跳過清單逐字相同——
但經逐行比對，8/17 是 8/15 的增量編輯而非獨立重跑，
**所以那很可能是同一次觀察被沿用，不是兩次獨立失敗。**
前兩者（OPT_OUT／索引）本身具確定性，可以定案；
後兩者（FETCH_ERROR）**標為待複驗**，若日後 Spark 端有機會重試應重新確認——
這是為了避免重蹈 2026-08-15 把機房維護誤判為永久封鎖的錯。

### Spark 證實有效、原清單沒有的來源（2026-08-17 新增）

| 名稱 | 網址 | 憑據 |
|---|---|---|
| 復興高中 最新消息 | https://www.fg.tp.edu.tw/news/ | APICTA Awards 臺灣代表隊選拔由此落地，本機 17 個來源全數漏收 |
| 成功高中 最新消息 | https://www.csghs.tp.edu.tw/news/ | 同上，與復興高中互為補充 |

**這兩個是 Spark 用搜尋落地找到的，不在任何固定清單裡。**
這證明固定清單有覆蓋缺口，而搜尋式尋源能補上——兩種環境是互補的，不是誰取代誰。

---

不採「純可抓性排序」的理由：體檢證實可抓性與活動價值幾乎不相關——
大學研發處可抓性最高但最新公告是「就學貸款須知」「休學生保險」，
而設有競賽專屬分類頁的高中職既抓得動、又全是目標內容。

| # | 名稱 | 網址 | 型態 | RSS | 最後成功抓取 | 已知問題 |
|---|---|---|---|---|---|---|
| 1 | 大安高工 競賽資訊 | https://www.taivs.tp.edu.tw/rssfeeds?a=T0RESTk1ODgxNzE3NDMzODk1MVRDaW50ZWx5&b=T0RESTYyaW50ZWx5&c=T0RESU56UTRNekF6TnpnPTVnVE55Y1ROeElrVGludGVseQ== | RSS | 本體即 RSS | 2026-08-13 | XML 宣告 `iso-8859-1` 但內容為 UTF-8，當純文字讀即可。**必須用 `www.` 主機名**。`<description>` 含公告全文 |
| 2 | 高雄高工 競賽公告 | https://www.ksvs.kh.edu.tw/v4/cpsub/index-race.php | HTML | 無 | 2026-08-13 | 競賽專用頁，項目連向獨立內頁 |
| 3 | 鳳新高中 營隊競賽 | https://www.fhsh.khc.edu.tw/aa/營隊競賽 | HTML | https://www.fhsh.khc.edu.tw/feed | 2026-08-13 | WordPress 分類頁 |
| 4 | 高師大附中 校外競賽與活動 | https://www.nknush.kh.edu.tw/category/competitions-activities/external-competitions-activities/ | HTML | https://www.nknush.kh.edu.tw/feed/ | 2026-08-13 | WordPress 分類頁 |
| 5 | 臺南女中 學生競賽 | https://www.tngs.tn.edu.tw/category/文章分類/學生活動/學生競賽/ | HTML | https://www.tngs.tn.edu.tw/feed/ | 2026-08-13 | 網址含中文，需正確 URL 編碼 |
| 6 | 斗六高中 營隊研習競賽 | https://www.tlsh.ylc.edu.tw/affairs/stu-affairs/camp/ | HTML | https://www.tlsh.ylc.edu.tw/feed/ | 2026-08-13 | WordPress 分類頁 |
| 7 | 彰化高中 競賽公告 | https://www.chsh.chc.edu.tw/p/403-1009-70.php | HTML | 無 | 2026-08-13 | RPage 系統 |
| 8 | 西松高中 校外競賽公告 | https://www.hssh.tp.edu.tw/p/412-1000-540.php | HTML | 無 | 2026-08-13 | RPage 系統 |
| 9 | 大里高中 校外活動與競賽 | https://dlsh.tc.edu.tw/p/403-1068-2145-1.php | HTML | 無 | 2026-08-13 | RPage 系統 |
| 10 | 全國高級中等學校技藝競賽資訊平臺－商業類 | https://sci-me.k12ea.gov.tw/Contest/ContestAnnounList?c_class=2 | HTML | 無 | 2026-08-13 | 2026-08-15 機房維護中斷，見下方 |

#### ⚠ 暫時性中斷紀錄：技藝競賽平臺（2026-08-15，機房維護）

**`sci-me.k12ea.gov.tw` 於 2026-08-15 無法連線 —— 經使用者確認為機房維護，非永久封鎖。**
此來源 2026-08-13 尚可正常抓取並產出「115學年度商業類技藝競賽」（A 級），
2026-08-15 全站失效。

診斷（worker 與 orchestrator 各自獨立驗證）：

| 方式 | 結果 |
|---|---|
| 無頭瀏覽器 chrome-devtools-mcp | `net::ERR_CONNECTION_RESET` |
| curl（Schannel） | TLS renegotiation 後 `Recv failure: Connection was reset` |
| Python 原生 ssl socket | TLS 握手成功，**送出 HTTP 標頭後立即收到 TCP RST** |
| Node.js HTTPS | `read ECONNRESET` |
| PowerShell（三種 User-Agent） | 全部失敗 |

⚠ **worker 原研判為「WAF 特徵過濾或 TLS renegotiation 要求」，這是過度解讀。**
使用者確認實際原因是**機房維護**。
診斷訊號（TCP RST）本身正確，但**從單次失敗推論出永久性封鎖是錯的**。

**處置：維護結束後即恢復使用。** 保留在【啟用】區，不需替代方案。

**⚠ 五大類別（工業／商業／農業／家事／海事水產）的存在性為 worker 依技職教育架構推論，
非實際讀取驗證** —— 因為所有端點都連不上。恢復存取後需重新確認。
| 11 | 臺北護理健康大學 學生專題競賽 | https://icd-rnd.ntunhs.edu.tw/p/412-1038-150.php?Lang=zh-tw | HTML | 無 | 2026-08-13 | 大學端唯一競賽專屬頁 |
| 12 | ewant 育網自主學習競賽 | https://www.ewant.org/local/enterprise/sailpage.php?id=279 | HTML | 無 | 2026-08-17 | ⚠ **這一頁把歷屆並列，極易誤讀年份。**頁面實際內容：2026育網盃 `2026/05/01 ~ 2026/09/17`、2025 屆 `~2025/07/31`、2024/2023/2022 屆亦皆 `07/31` 截止。**2026-08-17 本機一輪誤把往屆的 07/31 當成本屆截止日，判定「已過期」而跳過。認準開頭是 `2026` 的那一列。** `www.` 前綴會 403，用 `https://ewant.org/...` |

### 2026-08-13 第二批新增（+5）

依 LOG.md 的建議加入。前兩個是補完本輪未跑完的來源，後三個是命中率已驗證的主辦端。

| # | 名稱 | 網址 | 型態 | RSS | 加入理由 |
|---|---|---|---|---|---|
| 13 | 鳳新高中 營隊競賽 | https://www.fhsh.khc.edu.tw/aa/營隊競賽 | HTML | https://www.fhsh.khc.edu.tw/feed | 上一輪 worker 逾時未跑完。體檢時最新一則即為 IPSH |
| 14 | 高雄高工 競賽公告 | https://www.ksvs.kh.edu.tw/v4/cpsub/index-race.php | HTML | 無 | 上一輪僅下鑽 6/60 則。競賽專用頁，轉發量大 |
| 15 | 獎金獵人 競賽平台 | https://bhuntr.com/tw/competitions | HTML | 無 | **低優先，見下方降級說明**。SPA 必須瀏覽器渲染 |
| 16 | 中學生網站 | https://www.shs.edu.tw/ | HTML | 無 | 小論文與閱讀心得寫作比賽是備審資料標配。注意 `/news/list` 為 404，用首頁 |
| 17 | 旺宏教育基金會 | https://www.mxeduc.org.tw/_layouts/15/WebPages/NewsSearch.aspx | HTML | 無 | 旺宏科學獎與金矽獎皆為高含金量全國賽 |
| 18 | 復興高中 最新消息 | https://www.fg.tp.edu.tw/news/ | HTML | 無 | 2026-08-17 新增。北市校網，轉發全國性選拔。**APICTA 臺灣代表隊選拔由此落地，原 17 個來源全數漏收** |
| 19 | 成功高中 最新消息 | https://www.csghs.tp.edu.tw/news/ | HTML | 無 | 2026-08-17 新增。與復興高中互為補充 |

### 2026-08-15 第三批新增（+5，階段三第一輪）

依 PROJECT.md 〇節的擴充節奏，從【已體檢】區挑選，優先順序為「競賽專屬列表頁」。
**全部為甲類主辦端或設有競賽專屬分類的來源，命中率預期高於綜合公告頁。**

| # | 名稱 | 網址 | 型態 | 加入理由 |
|---|---|---|---|---|
| 18 | AI CUP 全國大專／高中職 AI 競賽 | https://www.aicup.tw/news | HTML | **主題即 AI，最契合 AI 班**。體檢為 `NEEDS_RENDER`（Wix 站，須渲染） |
| 19 | 聯發科技 智在家鄉 | https://geniusforhome.mediatek.com/news | HTML | 企業主辦大型競賽，體檢 SUCCESS |
| 20 | 教育部 氣候變遷競賽 | https://climatechange.moe.edu.tw/Climate/NewsList/0?pageId=51 | HTML | 教育部主辦，競賽專屬 |
| 21 | 臺灣國際科學展覽會 TISF | https://twsf.ntsec.gov.tw/News.aspx | HTML | 科展類對備審價值高，體檢 SUCCESS |
| 22 | 木柵高工 學習檔案專區 | http://www.mcvs.tp.edu.tw/content?a=T0RESU1EY3pOalV6TkRVPTRJak41SWpOeFExUWludGVseQ== | HTML | 競賽專屬分類且**有 RSS**，體檢 SUCCESS |

**本輪煞車條件：** 加完跑獨立審查；有效截止日比例掉到 85% 以下或審查出現 FAIL，
即停止擴充、先修品質。

#### ⚠ 本輪實測結果：5 個來源共新增 **0 則**

| 來源 | 讀到 | 收錄 | 為什麼是 0 |
|---|---|---|---|
| AI CUP | 42 則（11 頁） | 0 | 春季賽 5/30 已截止；**秋季賽只有主題預告，尚未開放報名**；其餘為得獎名單 |
| 聯發科 智在家鄉 | 4 則 | 0 | 本屆報名 **6/18 截止**；其餘 3 則為入圍／得獎名單 |
| 教育部 氣候變遷競賽 | 十餘則 | 0 | 5 則已過期（最近一則 **8/14 截止，差一天**）；其餘為大專限定、教師研習或線上課程 |
| 臺灣國際科學展覽會 TISF | 十餘則 | 0 | 全為得獎名單、開幕報導、培育計畫行政公告 |
| 木柵高工 學習檔案專區 | 25 則 | 0 | **來源性質誤判**：實為學習歷程檔案的校內行政公告區，25 則中 15 則是「收訖明細確認」「上傳時程」 |

#### 由此得到的兩條選源原則（推翻階段 A 的判斷）

**一、主辦端是「脈衝式」，學校轉發端是「連續式」。**

階段 A 我判斷「甲主辦端 > 丁高職轉發端」，理由是主辦端一則公告就含完整獎金與截止日。
**那個判斷只在「單則資訊品質」上成立，在「全年產出量」上完全相反：**

- 主辦端一年只有一小段報名期，其餘時間全是得獎名單、開幕報導、行政公告 → **多數時候產出 0**
- 高職競賽專區持續轉發來自數十個主辦單位的活動 → **全年有料**

**擴充時應優先加「高職／高中的競賽專屬分類頁」，而不是主辦端。**
主辦端留在候選區，只在其報名季節前後啟用，或以季節標記管理。

**二、體檢時只看「最新一則標題」會誤判來源性質。**

木柵高工被標為「競賽專屬」，是因為體檢當下最新一則剛好是「114學年度學習檔案競賽實施計畫」。
實際上整個專區是學習歷程的行政公告。

**改為：看列表前 10 則的組成比例，而不是第 1 則。**
競賽類佔比低於一半者，不列為競賽專屬來源。

### 2026-08-15 第四批新增（+1，階段三第二輪）

依修正後的優先順序（高職競賽專區優先）挑選，但**只找到 1 個合格來源**。

| # | 名稱 | 網址 | 型態 | 預篩競賽佔比 |
|---|---|---|---|---|
| 23 | 新北市立錦和高中 學生競賽 | https://www.jhsh.ntpc.edu.tw/p/403-1000-51.php?Lang=zh-tw | HTML | **64%** |

錦和高中前 14 則中 9 則為真競賽，含醫藥先鋒盃全國學生生醫競賽、
全國高中職信託知識競賽、銘傳金融科技盃 ETF —— 是本專案目前預篩分數最高的來源。

#### ⚠ 為什麼只有 1 個：高職競賽專區的池子已耗盡

SOURCES.md 中標記「競賽專屬」的高職共 9 個，**其中 8 個已在【啟用】區**，
第 9 個（木柵高工學習檔案專區）於第一輪證實為行政公告區。

剩餘的丁類全是綜合公告頁。以修正後的公式預篩（命中競賽關鍵字**且不含得獎字樣**）：

| 候選 | 真競賽 | 得獎誤判 | 佔比 | 判定 |
|---|---|---|---|---|
| 華南高商 | 4 | 0 | 29% | 不加——4 則全為船模、風力實作、鐵道模型等**實體製作類**，會被門檻四排除 |
| 三重商工 | 2 | 0 | 15% | 不加 |
| 臺中高工 | 1 | 2 | 7% | 不加 |
| 復興商工 / 壽山高中 | 1 | 0 | 7% | 不加 |
| 南港高工 / 鶯歌工商 | 0 | 0 | 0% | 不加 |
| 淡水商工 | 0 | **4** | **0%** | 不加——4 則全是「賀…榮獲金牌」得獎公告 |

#### ⚠ 錦和高中實跑結果：預篩 64%，實際新增 0 則

預篩分數最高的來源實跑後仍是 0，原因有二，兩者都暴露了**標題預篩的極限**：

**一、9 則直接命中已收錄清單。**
銘傳 ETF、全國高中職投資競賽、全國 AI 專題創意競賽、AI+智慧餐飲 LOGO、
世界大學問、遠哲、楊牧文學獎、萬能盃 ESG、綠色生活——全都已經有了。
**這個來源品質很好，但它轉發的主辦單位我們已經覆蓋。**

**二、10 則是「答題型競賽」，標題無法分辨。**

| 活動 | 實際形式 |
|---|---|
| 2027 第3屆跨越盃全國數學能力競賽 | 線上 Google 表單試題測驗 |
| 2027 醫藥先鋒盃全國學生生醫競賽 | 線上 Google 表單試題測驗 |
| 2026 第五屆全國高中職信託知識競賽 | 初賽網路線上測驗、決賽現場作答 |
| 2026 全國高中學術能力檢定賽 | 線上學科能力測驗題型 |
| 115 年金融知識線上競賽 | 線上 20 題選擇／判斷題 |

**名稱都叫「競賽」，形式全是考試**，依三硬條件第 1 項（要交出作品）不收錄。

#### 預篩公式的三個盲點（同一輪內連續發現）

| 版本 | 公式 | 被什麼打破 |
|---|---|---|
| v1 | 命中競賽關鍵字 | 淡水商工 29% 假分數——4 則全是「賀…榮獲金牌」**得獎公告** |
| v2 | 競賽關鍵字 **且不含**得獎字樣 | 錦和高中 64% 但實跑 0——大量是**答題型競賽** |
| — | 華南高商 29% | 4 則全是船模、風力、鐵道模型等**實體製作類**，門檻四排除 |

**結論：預篩分數只能用來排除明顯不合格的來源（0–15%），
不能用來預測產出。** 標題層級無法區分徵件競賽／答題競賽／實體競賽，
也無法知道該來源轉發的活動是否已被其他來源覆蓋。

#### 預篩公式的修正：得獎公告會被誤算成競賽

初版公式只比對競賽關鍵字，**淡水商工因此得到 29% 的假分數**——
它命中的 4 則全是「賀！本校教師指導第56屆全國技能競賽…榮獲金牌」。

**修正後公式：命中競賽關鍵字（競賽|比賽|大賽|徵件|徵稿|徵選|選拔|營隊|工作坊|
專題製作|創作|設計獎|盃）且不含得獎字樣（賀|榮獲|恭賀|得獎|獲獎|錄取|名單|榜|表揚|捷報）
才計為真競賽。**

#### 尚未探通的擴充軸線

- **全國技藝競賽資訊平臺的其他類別**（現只用商業類 `c_class=2`）：
  嘗試 `c_class=1,3,4,5,6` 時純 HTTP 與瀏覽器導航皆被擋，
  但 worker 曾成功存取商業類，**可能是 UA 或 session 差異，值得由 worker 重試**
- 縣市教育局的學生競賽專區

#### ⚠ 獎金獵人：已降級為低優先（2026-08-13）

**第二輪曾記載「一個頂十個學校轉發端」，該推論已被實測推翻，不要再照它投成本。**

2026-08-13 遍歷第一頁 29 則，**只有 1 則可用**（高雄青年文學獎 16-18 歲組）。
篩掉的原因分布：

| 原因 | 例子 |
|---|---|
| **大專以上限定**（最主要） | 康寧創星家（獎學金 30 萬）、消除種族歧視短影音、Young Lotus、台北金融科技獎 |
| 需實體製作 | 苗栗陶瓷、玩具設計、雲林文化藝術獎 |
| 對象不符 | 樹屋設計（兒童組）、信誼幼兒文學獎、海洋素養教案（對象為教師）、文化部文學創作獎勵（專業作家） |

**高獎金反映的是專業門檻與大專限定，不是學生的機會。獎金金額不是價值訊號。**

**低成本操作法（務必採用）：**
每則競賽頁都有結構化的「**身分限制**」欄位，直接列出「國中／高中／高職／大學／五專…」。
**先讀這個欄位，沒有「高中」或「高職」就直接跳過，不要下鑽全文。**
這能把單則成本從「渲染＋讀全文」降到「渲染＋讀一欄」。

排程時建議：此來源每週掃一次即可，不必每日；且只掃第一頁。

**第二頁待評估候選（2026-08-13 已列出標題，未下鑽）：**
文化部 115 年「青漫獎」、2026 集保藝術賞平面創作徵件、2026 天籟詩獎、
115 年度第五屆 VUSAM 文學獎、2026 金塑獎「我行我不塑」徵件、2026 雲林設計獎、
琅琅話題投稿〈校園回憶錄〉、2026 裕元獎全國中小學生文字創作徵文。

已用身分限制欄位篩掉：靜心盃硬筆書法（實體原件）、宮氏繪畫大賽（實體）、
羅馬國際藝術展（實體）、小王子愛塗鴉／黃香老師兒童繪畫獎（兒童組）、
兒少樂齡寫生比賽（實體寫生）、台北金融科技獎（大專以上）、
臺北市兒童認識勞權四格漫畫（兒童組）、教師節徵稿（對象為教師）。

#### ⚠ 季節性來源（回報 0 則不代表來源失效）

部分主辦端一年只開放一次報名，其餘時間掃描必然是 0 則。
**不要因為連續多日 0 則就把它移出【啟用】。**

| 來源 | 報名期 | 實測 |
|---|---|---|
| 旺宏科學獎 | 每年 **3/1 ～ 5/20** | 2026-08-13 已截止（第25屆），對象確為高中職含五專三年級以下 |
| 旺宏金矽獎 | — | 對象為大專院校與研究所，**不含高中職**，本專案不適用 |
| 聯發科 智在家鄉 | 本屆 **～6/18** | 2026-08-15 已截止；高中職可報名（「團隊組成不限年齡」） |
| AI CUP | 春季賽 **～5/30**；秋季賽秋季開放 | 2026-08-15 春季賽已截止、**秋季賽僅有主題預告尚未開放報名** |
| 教育部 氣候變遷競賽 | 創意實作競賽 **～1/12** | 2026-08-15 已截止；注意該競賽**僅限大專校院**，高中職不適用 |
| 臺灣國際科學展覽會 TISF | 全國科展初賽多在上半年 | 2026-08-15 全為得獎名單與行政公告 |

**這六個來源都不是壞來源，只是此刻不在產出期。**
排程時可維持每日掃描（成本低），但**不要因為連續回報 0 則就移除**。
若要省成本，可依上表的報名期，只在該區間前後一個月啟用。

**先前的基線 4 來源**（嘉義高工活動公告、士林高商研習公告、北科大產學連結執行辦公室、教育部最新消息）
未進入本輪前 12，但仍可用，網址見【已體檢】區與下方備註：

- 嘉義高工 活動公告 https://www.cyivs.cy.edu.tw/category/announcement/events/ （HTTP 200 已複驗）
- 士林高商 研習公告 https://www3.slhs.tp.edu.tw/training/board.asp
- 北科大 產學連結執行辦公室 https://moeoiac.ntut.edu.tw/p/412-1117-15038.php?Lang=zh-tw
- 教育部 最新消息 https://www.edu.tw/News.aspx?n=9E7AC85F1954DDA8&sms=169B8E91BB75571F

---

## 【候選】

由下鑽落地或使用者提供而發現的主辦端網址。命中次數越高代表越多學校轉發，價值越高。

| 名稱 | 網址 | 命中次數 | 來源 | 備註 |
|---|---|---|---|---|
| 資訊應用服務創新競賽 InnoServe | https://innoserve.tca.org.tw/ | 2 | 使用者提供；鳳新高中轉發 | 高中職組 IPSH 為校準樣本。活動頁 `advertise26_IPSH.htm` 為 **Big5 未宣告 charset** |
| 獎金獵人 競賽平台 | https://contest.bhuntr.com/ | 1 | 使用者提供 | **SPA，必須瀏覽器渲染**。渲染後全文完整含獎項 |
| 南大 數位學習科技學系 AI 專題競賽 | https://phpweb4.nutn.edu.tw/ilt/wordpress/ | 1 | 使用者提供 | 獎金金額在 JS 分頁內，需渲染 |
| 高餐大 AI+ 智慧餐飲實創平台 | https://smart.nkuht.edu.tw/ | 1 | 使用者提供 | 內容全在 PDF 附件 |
| 全國高中職專題競賽（屏東大學） | https://ccsnptu.wixsite.com/contest | 1 | 使用者提供 | **Wix 站，必須瀏覽器渲染** |
| YTP 少年圖靈計畫（真實官網） | https://www.tw-ytp.org/ | — | 體檢時修正 | 原清單的 `ytp.tw` 是錯誤網域，尚未體檢此網址 |

---

## 【棄用】

| 名稱 | 原網址 | 狀態 | 原因 |
|---|---|---|---|
| YTP 少年圖靈計畫 | https://ytp.tw/news | PARSE_FAILED | HTTP 404。此網域非 YTP 官網 |
| YTP 少年圖靈計畫 | https://ytp.tw/ | NO_LIST_PAGE | 實為宥通企業 Mail Server 登入頁，SSL 憑證無效 |
| 新北高工 | https://www.ntvs.ntpc.edu.tw/ | NO_LIST_PAGE | 網域正常（HTTP 200），但「公告訊息」連結導向系統登入頁，無公開列表 |
| 新北高工 最新訊息 | https://www.ntvs.ntpc.edu.tw/nss/s/main/p/index | DEAD_PATH | 網域正常，路徑 404（推測式網址） |
| 三重商工 行政公告 | https://www.scvs.ntpc.edu.tw/nss/s/main/p/index | DEAD_PATH | 網域正常，路徑 404（推測式網址）。三重商工本體見【已體檢】 |
| 羅東高工 最新消息 | https://www.ltivs.ilc.edu.tw/p/403-1000-1004.php | DEAD_PATH | 網域正常，路徑 404。羅東高工本體見【已體檢】 |
| 嘉義高工 最新消息 | https://www.cyivs.cy.edu.tw/p/403-1000-1004.php | DEAD_PATH | 網域正常，路徑 404。嘉義高工已在【啟用】區 |
| 木柵高工 榮譽榜 | https://www.mcvs.tp.edu.tw/ischool/publish_page/158/ | PARSE_FAILED | HTTP 200 但頁面內容為「東西不見囉！」錯誤提示 |

---

## 【已體檢】

「修正後列表頁」為體檢時實際定位到的可用網址；原網址失效時**必須使用修正後網址**。
「競賽專屬」標記代表該列表頁專門刊登競賽／活動，而非混合行政公告。

### 甲、競賽主辦端（21 筆）

| 名稱 | 修正後列表頁 | 狀態 | RSS | 競賽專屬 | 最新一則公告標題（原文照抄） |
|---|---|---|---|---|---|
| AI CUP 全國大專/高中職AI競賽 | https://www.aicup.tw/news | NEEDS_RENDER | 無 | ✅ | 【AI CUP 2026】得獎名單－ESG永續承諾驗證競賽 |
| AI CUP 教育部人工智慧競賽 | https://www.aicup.tw/news | NEEDS_RENDER | 無 | ✅ | （同上，與前筆重複） |
| ewant 育網自主學習競賽 | https://www.ewant.org/ | SUCCESS | 無 | ✅ | 【2026育網盃】全國高中數位課程自主學習成果競賽活動開跑！ |
| 中學生網站 | https://www.shs.edu.tw/ | PARSE_FAILED→首頁可用 | 無 | ✅ | 115年7月31日（星期五）08:00~18:00網站維護公告 |
| 中華民國電腦技能基金會 CSF | https://www.csf.org.tw/csfnew/Home/NewsList | SUCCESS | 無 | | 【停考通知】TQC+認證部分測驗項目版本別自116/1/1起停考，敬請留意！ |
| 全國中小學科學展覽會 | https://twsf.ntsec.gov.tw/Article.aspx?a=4&lang=1 | SUCCESS | 無 | ✅ | 第66屆全國科展獎項出爐-彰化縣及花蓮縣奪縣市團體獎第一 |
| 全國技能競賽（勞動部） | https://www.wdasec.gov.tw/News.aspx?n=F240F6BB01FE46BA&sms=DD855C7DF840A224 | SUCCESS | 無 | | 勞動部勞動力發展署桃竹苗分署徵聘建築職類助理訓練師徵才資訊 |
| 國立科學工藝博物館 NSTM | https://www.nstm.gov.tw/News.aspx?n=5121&sms=11145 | SUCCESS | https://www.nstm.gov.tw/Other/RSS.htm | | 【公告】平日「樂齡輕旅行」套裝優惠，即刻預約！ |
| 國立臺灣科學教育館 NTSEC | https://www.ntsec.gov.tw/article/list.aspx?a=15 | SUCCESS | 無 | | 銓敘部開發「公務人員退休所得重審後實發金額試算器」上線囉 |
| 教育部氣候變遷競賽 | https://climatechange.moe.edu.tw/Climate/NewsList/0?pageId=51 | SUCCESS | 無 | ✅ | 115學年度大專校院氣候變遷教學活動補助名單公告 |
| 旺宏教育基金會 | https://www.mxeduc.org.tw/_layouts/15/WebPages/NewsSearch.aspx | SUCCESS | 無 | ✅ | 【新聞】AI賦能X智慧創新成趨勢 第26屆旺宏金矽獎清華大學、陽明交通大學、逢甲大學及彰化師範大學四校 分奪設計組及應用組金獎 |
| 旺宏科學獎 | https://www.mxeduc.org.tw/_layouts/15/webpages/NewsSearch.aspx?Type=旺宏科學獎 | SUCCESS | 無 | ✅ | 【公告】第二十五屆旺宏科學獎初賽結果 |
| 旺宏金矽獎 | https://www.mxeduc.org.tw/_layouts/15/webpages/NewsSearch.aspx?Type=旺宏金矽獎 | SUCCESS | 無 | ✅ | 【新聞】AI賦能X智慧創新成趨勢 第26屆旺宏金矽獎…（同上） |
| 總統盃黑客松 | https://presidential-hackathon.taiwan.gov.tw/news | NEEDS_RENDER | 無 | ✅ | （列表目前 0 筆） |
| 聯發科技智在家鄉 | https://geniusforhome.mediatek.com/news | SUCCESS | 無 | ✅ | 【第九屆智在家鄉】入圍名單公告 |
| 臺北市電腦商業同業公會 TCA | https://www.tca.org.tw/news_list.php?t=h | SUCCESS | 無 | | 2026 未來科技館｜產業媒合啟動 下一個產業獨角獸就在這 |
| 臺灣國際科學展覽會 TISF | https://twsf.ntsec.gov.tw/News.aspx | SUCCESS | 無 | ✅ | 115年青少年科學人才培育計畫_期中報告作者注意事項 |
| 臺灣軟體工程學會 TSA | https://tsa.org.tw/category/最新消息 | SUCCESS | 無 | | Ralph Lauren 2027 財年第一季營收表現超越預期成長14%（**內容疑似非學會本業，需複查**） |
| 金點概念設計獎 Golden Pin | https://www.goldenpin.org.tw/news/ | SUCCESS | 無 | ✅ | 2026金點設計獎 作品送件運輸事宜聲明 |
| YTP 少年圖靈計畫 ×2 | — | 見【棄用】 | | | |

### 乙、政府與教育主管機關（20 筆）

| 名稱 | 修正後列表頁 | 狀態 | RSS | 競賽專屬 | 最新一則公告標題（原文照抄） |
|---|---|---|---|---|---|
| 教育部國民及學前教育署 | https://www.k12ea.gov.tw/Tw/News/NewsList?filter=35950C34-6713-4B14-AB90-2461920C0386 | SUCCESS | https://www.k12ea.gov.tw/Tw/Unique/RSS | | 本署全球資訊網訂於115年8月14日中午12時30分至13時30分進行系統維護作業… |
| 教育部技術及職業教育司 | https://depart.moe.edu.tw/ED2300/News.aspx?n=5D06F8190A65710E&sms=0DB78B5F69DB38E4 | SUCCESS | https://depart.moe.edu.tw/ED2300/Rss_News.aspx?n=5D06F8190A65710E | | 2026臺灣技職教育年會暨第二屆技職力100頒獎典禮… |
| 教育部資訊及科技教育司 | https://depart.moe.edu.tw/ED2700/News.aspx?n=727087A8A1328DEE&sms=49589CE1E2730CC8 | SUCCESS | https://depart.moe.edu.tw/ED2700/Rss_News.aspx?n=727087A8A1328DEE | | 匯聚全球視野深化師生AI素養 2026數位學習國際論壇高雄登場 |
| 數位發展部 MODA | https://moda.gov.tw/press/bulletin/1179.html | SUCCESS | 無 | | 2026-08-04公告數位發展部「提升海纜韌性建設補助案」之受理申請期間 |
| 數位發展部數位產業署 ADI | https://moda.gov.tw/ADI/news/758.html | NEEDS_RENDER | 無 | | 【數位逗鎮趣×2026湖西童玩嘉年華囝仔的春天暨愛物惜福做環保宣導活動💗】 |
| 全國高級中等學校技藝競賽資訊平臺－商業類 | https://sci-me.k12ea.gov.tw/Contest/ContestAnnounList?c_class=2 | SUCCESS | 無 | ✅ | 115學年度商業類學生技藝競賽「服務調查」相關事宜 |
| 國家科學及技術委員會 NSTC | https://www.nstc.gov.tw/folksonomy/list/d3c30297-bb63-44c5-ad30-38a65b203288?l=ch | SUCCESS | https://www.nstc.gov.tw/folksonomy/rss?l=ch | | 公告徵求 2027-2028年國科會與匈牙利科學院 (NSTC-HAS)雙邊合作研究人員交流互訪PPP計畫 |
| 經濟部產業發展署 IDA | https://www.ida.gov.tw/ctlr?PRO=news.NewsList | SUCCESS | https://www.ida.gov.tw/ctlr?PRO=rss.RSSList&lang=0 | | 產發署攜手27家業者展高齡科技 深耕偏鄉… |
| 勞動部勞動力發展署 | https://www.wda.gov.tw/News.aspx?n=7F220D7E7D9088E0&sms=9D72A82BE16D9E73 | NEEDS_RENDER | https://www.wda.gov.tw/cp.aspx?n=229 | | 無礙學習展潛能，身障青年開創職涯新未來 |
| 基隆市政府教育處 | https://www.klcg.gov.tw/tw/education/3473.html | SUCCESS | 無 | | 轉知考選部「115年第三次護理師考試」報名訊息 |
| 宜蘭縣政府教育處 | https://ilcmain.ilc.edu.tw/default | SUCCESS | 無 | | 各校116年度預算編列（辦公費及人事費公告） |
| 彰化縣政府教育處 | https://newboe.chc.edu.tw/bulletin/1 | NEEDS_RENDER | 無 | | 轉知苗栗縣公館鄉公所辦理「115年泳抱公館・游你游我 鄉長盃游泳比賽」… |
| 新北市政府教育局 | https://www.ntpc.edu.tw/home.jsp?id=3d145d2a095e211d | SUCCESS | 無 | | 2026新北愛教師「百業應援團」優惠暨響應專區 |
| 桃園市政府教育局 | https://www.tyc.edu.tw/News.aspx?n=5143&sms=10535 | SUCCESS | https://www.tyc.edu.tw/cp.aspx?n=5145 | | 轉知本府辦理活動、徵才及宣導資訊 |
| 臺中市政府教育局 | https://www.tc.edu.tw/page/6ea0d0a0-c3e7-4485-9925-ac95271ad618 | SUCCESS | 無 | | 臺中市外埔區水美國民小學115學年度代理教師第4次招考無人報名 |
| 臺北市政府教育局 | https://www.doe.gov.taipei/News.aspx?n=B3DDF0458F0FFC11&sms=72544237BBE4C5F6 | SUCCESS | https://www.doe.gov.taipei/OpenData.aspx?SN=C9413224249DB760 | | 共築未來學校：人文・創新・永續… |
| 臺南市政府教育局 | https://www.tn.edu.tw/本局新聞稿/ | SUCCESS | https://www.tn.edu.tw/feed/ | | 臺南市政府教育局第449次局務會議紀錄115.8.5 |
| 高雄市政府教育局 | https://www.kh.edu.tw/bulletin/boe | SUCCESS | http://bulletin.kh.edu.tw/_RSSList.php?T=B | | 調查本市公立專幼教師與契進教保員及國小附幼契進教保員擔任行政職「行政工作獎金」經費 |
| 花蓮縣政府教育處 | https://bulletin.hlc.edu.tw/modules/news/index.php?page=department | SUCCESS | https://bulletin.hlc.edu.tw/backend.php | | 為辦理115學年度國中小學校午餐相關事宜… |
| 苗栗縣政府教育處 | https://www.mlc.edu.tw/System/main/News/Index.php | SUCCESS | 無 | | 苗栗縣立文林國中115學年度增置學務人力(第一階段)錄取情形 |

### 丙、大學端（35 筆）

| 名稱 | 修正後列表頁 | 狀態 | RSS | 競賽專屬 | 最新一則公告標題（原文照抄） |
|---|---|---|---|---|---|
| 臺北護理健康大學 學生專題競賽 | https://icd-rnd.ntunhs.edu.tw/p/412-1038-150.php?Lang=zh-tw | SUCCESS | 無 | ✅ | 【學生競賽】國立雲林科技大學「AI Manufacturing 2026 全國競賽」 |
| 臺科大 產學營運處創新育成中心 | https://www.bic.ntust.edu.tw/category/news/default | NEEDS_RENDER | https://www.bic.ntust.edu.tw/feed | ✅ | 【競賽資訊】延長報名至7/30｜2026第一屆臺科青創-創業黑客松 |
| 中興大學 資工系活動訊息 | https://cs.nchu.edu.tw/p/403-1002-71.php?Lang=zh-tw | SUCCESS | 無 | ✅ | 【競賽】資策會 AI 創新實戰大賽｜最高獎金 50,000 元 |
| 勤益科大 研發處最新公告 | https://n058.ncut.edu.tw/p/412-1058-1012.php?Lang=zh-tw | SUCCESS | 無 | ✅ | 【競賽】銘傳大學-第二屆銘傳金融科技盃 － ETF模擬交易實戰競賽 |
| 健行科大 競賽專區 | https://otc.uch.edu.tw/zh_tw/24 | SUCCESS | 無 | ✅ | 114年度大專校院實習制度更新暨查詢系統說明（第一則競賽類：【競賽訊息】2026年第二屆雙福三創盃競賽） |
| 明志科大 實輔組競賽活動 | https://ord.mcut.edu.tw/p/403-1010-1795-1.php?Lang=zh-tw | SUCCESS | 無 | ✅ | 🎓 [職涯] 104人力銀行舉辦「實習打工故事競賽」 |
| 虎尾科大 研發處最新消息 | https://ord.nfu.edu.tw/zh_tw/pcs/pnews | SUCCESS | https://ord.nfu.edu.tw/feed | ✅ | 【研發處轉知】新北市政府青年局與放伴教育協會合作辦理「2026【有青有議】－AI培力與議題實作計畫」 |
| 致理科大 徵稿與學術活動 | https://rd100.chihlee.edu.tw/p/403-1009-683-1.php | SUCCESS | 無 | ✅ | 國立臺灣師範大學教育學系《教育研究集刊》…專刊徵稿啟事 |
| 南臺科大 研產處最新訊息 | https://ieih.stust.edu.tw/index.php?inter=news | SUCCESS | 無 | ✅ | 「2026年第一屆南臺盃全國創新創業競賽」火熱報名中！ |
| 臺大 資工系全系所公告 | https://www.csie.ntu.edu.tw/zh_tw/Announcements/AllAnnouncement | SUCCESS | https://www.csie.ntu.edu.tw/feed | | 「國立臺灣大學科林研發論文獎及傑出科技獎學金」(即日起收件至9/2止) |
| 成功大學 資工系最新消息 | https://www.csie.ncku.edu.tw/zh-hant/news | SUCCESS | 無 | | [115學年資訊專題指導教授同意書上傳]… |
| 清大 資工系新聞公告 | https://dcs.site.nthu.edu.tw/p/403-1174-6969-1.php | SUCCESS | 無 | | 賀！魯立忠系友(計管所84級)榮獲第二十七屆清華大學傑出校友 |
| 靜宜大學 高中生專區 | https://hstopu.pu.edu.tw/ | SUCCESS | 無 | | 《尋找10萬菁英》新生入學獎學金 |
| 弘光科大 研發處公告 | https://www.hk.edu.tw/remote/ | SUCCESS | https://www.hk.edu.tw/remote/feed/ | | 【計畫申請】116年度學發會與臺中榮民總醫院合作計畫申請系統至115年9月30日截止 |
| 弘光科技大學 最新消息 | https://www.hk.edu.tw/category/news/ | SUCCESS | https://www.hk.edu.tw/category/administrative_notice/news/feed/ | | （同上） |
| 虎尾科技大學 行政公告 | https://www.nfu.edu.tw/zh_tw/ann/adm | SUCCESS | https://www.nfu.edu.tw/feed | | 2026-08-13虎科新聞虎科大電機系奇景盃獲佳績 |
| 雲科大 產學處新聞 | https://ttx.yuntech.edu.tw/index.php/newsclass/2020-03-05-07-13-35 | SUCCESS | https://ttx.yuntech.edu.tw/index.php?format=feed&type=rss | | 校友中心專案助理錄取公告 |
| 龍華科大 焦點新聞 | https://www.lhu.edu.tw/p/403-1000-32-1.php?Lang=zh-tw | SUCCESS | 無 | | 龍華科大攜手新光人壽培育AI跨域人才 |
| 臺中科大 研發處 | https://otc.nutc.edu.tw/ | SUCCESS | 無 | | 文藻外語大學…「李元欣紀念講座」… |
| 彰化師大 研發處公告資訊 | https://rndweb.ncue.edu.tw/p/403-1005-145-1.php?Lang=zh-tw | SUCCESS | 無 | | 公告本校115學年度特聘教授芳名錄。 |
| 技專校院招生策略委員會 | https://www.techadmi.edu.tw/bbs-list.php | SUCCESS | 無 | | 117學年度起擴大科技繁星推薦名額調整 |
| 朝陽科大 研產處重要宣導 | https://b03.cyut.edu.tw/p/403-1005-1547-1.php?Lang=zh-tw | SUCCESS | 無 | | 【公民營計畫作業流程】SOP |
| 朝陽科技大學 全校公告 | https://web.cyut.edu.tw/p/403-1000-13-1.php?Lang=zh-tw | SUCCESS | 無 | | 【就學貸款】115學年度第1學期學生申請就學貸款申請須知 |
| 正修科大 研發處最新公告 | https://ord.csu.edu.tw/p/403-1071-300-1.php?Lang=zh-tw | SUCCESS | 無 | | 國科會與法國國家研究總署(ANR)2028年雙邊協議國際合作研究計畫申請 |
| 正修科技大學 全部公告 | https://www.csu.edu.tw/p/403-1000-13-1.php?Lang=zh-tw | SUCCESS | 無 | | 【休學生保險公告】115學年度第1學期「休學生」辦理學生團體保險須知 |
| 淡江大學 淡江時報校園焦點 | https://tkutimes.tku.edu.tw/kwdlist.cshtml?t=校園焦點 | SUCCESS | https://www.tku.edu.tw/tku/?feed=rss2 | | 航太系王怡仁團隊連二年稱霸綠色發明展 再奪最高榮譽鈦金獎 |
| 中原大學 新聞報導 | https://www.cycu.edu.tw/?page_id=5680 | SUCCESS | https://www.cycu.edu.tw/?feed=rss2 | | 中原大學主辦2026 ACUCA執委會 |
| 崑山科大 焦點新聞 | https://www.ksu.edu.tw/focusNews/ | NEEDS_RENDER | 無 | | 奇美食品董座宋光夫捐500萬助學 |
| 崑山科技大學 最新消息 | https://www.ksu.edu.tw/focusNews/ | NEEDS_RENDER | 無 | | （同上，與前筆重複） |
| 南臺科技大學 最新消息 | https://news.stust.edu.tw/User/RwdNewsList.aspx | SUCCESS | 無 | | 南臺科大USR攜手西港檨林社區 舉辦藺草小粽子手作工作坊 |
| 屏東科大 最新消息 | https://www.npust.edu.tw/news1/index2.aspx | SUCCESS | https://ord.npust.edu.tw/feed/ | | 國家科學及技術委員會115年度「外科臨床手術創新計畫」申請期限更正 |
| 北科大 教務處最新公告 | https://oaa.ntut.edu.tw/p/403-1008-1617-1.php?Lang=zh-tw | SUCCESS | 無 | | 16+2週彈性學習制度公聽會紀錄、簡報及問卷資訊 |
| 北科大 教務處最新消息 | https://oaa.ntut.edu.tw/p/403-1008-1617-1.php?Lang=zh-tw | SUCCESS | 無 | | （同上，與前筆重複） |
| 北科大 研發處就業輔導 | https://rnd.ntut.edu.tw/p/403-1042-1659-1.php?Lang=zh-tw | SUCCESS | 無 | | 【職涯講座】115/4/9(四) 用 AI 寫出你的職涯說明書 |
| 明志科大／朝陽／正修 裸首頁三筆 | 同上各校 | SUCCESS | | | （已合併至各校列表頁） |

### 丁、高中職學校公告（31 筆）

| 名稱 | 修正後列表頁 | 狀態 | RSS | 競賽專屬 | 最新一則公告標題（原文照抄） |
|---|---|---|---|---|---|
| 高雄高工 競賽公告 | https://www.ksvs.kh.edu.tw/v4/cpsub/index-race.php | SUCCESS | 無 | ✅ | 轉知:健行學校財團法人健行科技大學財務金融系與台新證券辦理「2026全國高中職投資競賽」 |
| 彰化高中 競賽公告 | https://www.chsh.chc.edu.tw/p/403-1009-70.php | SUCCESS | 無 | ✅ | 【教學組轉知】：財團法人國際單親兒童文教基金會辦理「單親家庭子女徵文繪畫比賽」活動 |
| 鳳新高中 營隊競賽 | https://www.fhsh.khc.edu.tw/aa/營隊競賽 | SUCCESS | https://www.fhsh.khc.edu.tw/feed | ✅ | 【活動】台北市電腦商業同業公會舉辦之「2026第31屆大專校院資訊應用服務創新競賽」活動 |
| 西松高中 校外競賽公告 | https://www.hssh.tp.edu.tw/p/412-1000-540.php | SUCCESS | 無 | ✅ | 有關「教育部臺灣本土語言文學獎實施要點」部分規定，業經教育部於中華民國115年7月16日…修正發布 |
| 斗六高中 大專營隊/研習/活動/競賽 | https://www.tlsh.ylc.edu.tw/affairs/stu-affairs/camp/ | SUCCESS | https://www.tlsh.ylc.edu.tw/feed/ | ✅ | 【學生活動】崑山科技大學邀請師生蒞校參加「2026上銀科技工科賽培訓班」 |
| 高師大附中 校外競賽與活動 | https://www.nknush.kh.edu.tw/category/competitions-activities/external-competitions-activities/ | SUCCESS | https://www.nknush.kh.edu.tw/feed/ | ✅ | 115年教育部所轄高級中等學校數位學習推動辦公室『B5-1生成式AI與教育應用工作坊(中區第1場)』 |
| 大里高中 校外活動與競賽 | https://dlsh.tc.edu.tw/p/403-1068-2145-1.php | SUCCESS | 無 | ✅ | 「2026第十七屆教育創新國際學術研討會…」徵稿資訊 |
| 臺南女中 學生競賽 | https://www.tngs.tn.edu.tw/category/文章分類/學生活動/學生競賽/ | SUCCESS | https://www.tngs.tn.edu.tw/feed/ | ✅ | 「2026全國高中職投資競賽」公告 |
| 木柵高工 學習檔案專區 | http://www.mcvs.tp.edu.tw/content?a=T0RESU1EY3pOalV6TkRVPTRJak41SWpOeFExUWludGVseQ== | SUCCESS | http://www.mcvs.tp.edu.tw/rssfeeds?a=T0RESTgwNzM2NTM0NTI2OTI2MVRDaW50ZWx5&b=T0RESTYyaW50ZWx5&c=T0RESU16Y3hOelV6TkRFPTNrRE81SWpOeElrVGludGVseQ== | ✅ | 114學年度學習檔案競賽實施計畫 |
| 華南高商 最新消息 | https://www.hnvs.cy.edu.tw/sub/latestevent/index.asp?Parser=22%2C5%2C56%2C37 | SUCCESS | 無 | | 【轉知】國立海洋科技博物館辦理「2026全國學生遙控帆船STEAM創客大賽」 |
| 松山家商 榮譽榜 | https://www.ssvs.tp.edu.tw/content?a=T0RESU56azBPVEE0TXpnPXdjek40VXpOeFExUWludGVseQ== | SUCCESS | https://www.ssvs.tp.edu.tw/rssfeeds?a=T0RESTA3OTQ5MDgzODc3ODU3MVRDaW50ZWx5&b=T0RESTYyaW50ZWx5&c=T0RESU5qazJNakU1TXpVPXpBRE81VXpOeElrVGludGVseQ== | | 恭賀！廣設科312吳冠霖參加「第56屆全國技能競賽」青年組平面設計技術職類，榮獲全國第5名。（**得獎名單類，收錄時須排除**） |
| 淡水商工 | https://www.tsvs.ntpc.edu.tw/ | SUCCESS | 無 | | 【實習處公告】賀！本校教師指導第56屆全國技能競賽青少年組朱紹宇同學榮獲金牌 |
| 三重商工 最新消息 | https://www.scvs.ntpc.edu.tw/p/412-1000-223.php | SUCCESS | 無 | | 【進修部註冊組】115學年《免試入學續招》(分發結果)及(報到事宜) |
| 復興商工 公告列表 | https://www.fhvs.ntpc.edu.tw/news-list | SUCCESS | 無 | | 復興商工114學年度 (2026年 新視界) 應屆畢業生升學就業概況調查 |
| 鶯歌工商 最新消息 | https://www.ykvs.ntpc.edu.tw/p/403-1000-23-1.php | SUCCESS | 無 | | 🌟鶯歌工商備課日🌟115學年度第1學期課程準備日 研習課程表 |
| 臺中高工 最新消息 | https://tcivs.tc.edu.tw/p/428-1081-1.php | SUCCESS | 無 | | 115學年度資訊科高一新生暑期銜接課程通知 |
| 南港高工 公告列表 | https://www.nkhs.tp.edu.tw/ischool/publish_page/0/ | SUCCESS | 無 | | 臺北市114學年度國民小學寒假小小職人體驗營 |
| 北科附工 最新消息 | https://www.tyai.tyc.edu.tw/nss/p/index | NEEDS_RENDER | https://www.tyai.tyc.edu.tw/nss/main/feeder/5abf2d62aa93092cee58ceb4/zhQbO4V2331?f=normal&$0=GvAUgAZ4864&vector=private&static=false | | 公告本校進修部115學年度第1學期兼課教師甄聘事宜 |
| 苗栗農工 校園公告 | https://www.mlaivs.mlc.edu.tw/home?cid=11 | NEEDS_RENDER | 無 | | 教育部國教署高級中等學校美術學科中心「115學年度東區教師專業成長研習－2026台東博覽會參訪」實施計畫 |
| 屏東高工 最新消息 | https://www.ptivs.ptc.edu.tw/ischool/widget/site_news/main2.php?allbtn=0&maximize=1&uid=WID_0_2_a97cb21e4908cb5c0a28ac242d8206f1500fb2b1 | NEEDS_RENDER | 無 | | （渲染後可讀） |
| 羅東高工 | https://www.ltivs.ilc.edu.tw/ | NEEDS_RENDER | 無 | | （首頁 AJAX 載入，HTTP 200） |
| 壽山高中 最新消息 | https://www.sssh.tyc.edu.tw/category/news/news_01/ | SUCCESS | https://www.sssh.tyc.edu.tw/feed | | [夜間留校自習申請]115-1長期夜自習申請(8/13至9/3截止) |

（其餘丁類為與上列重複的裸首頁項目，已合併。）

---

## 精讀候選排序（供階段 B 使用）

依「競賽專屬列表頁 > 有 RSS > 可抓性」排序。詳見 LOG.md 2026-08-13 條目的說明。


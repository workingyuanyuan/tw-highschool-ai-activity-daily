# 高中職 AI 活動日報

這份日報從[公開競賽目錄](https://yuanaruru.com/tw-hs-contests/)挑出全臺高中職學生可以參加、能留下作品集素材的競賽。老師可以先看短日報，再從完整清單查簡章、獎項與 AI 使用限制。競賽主題不限 AI。

以 2026-12-10 為例，見[短日報](digest/2026-12-10.md)與[完整清單](activities/activities-2026-12-10.md)。這兩份是當天的紀錄，後續校準不回寫舊日報。

## 怎麼看分級

- **S 級**是全程不需到場、免報名費，且沒有其他保留事項的推薦。
- **A 級**是有一項保留的推薦，例如只有入圍者需要到場。
- **B 級**供補充參考，例如限單一縣市、限制作品內容使用 AI，或未分學生組而須與社會人士競爭。簡章明訂作品必須使用 AI 時，未分學生組這一項不扣分。
- **待讀簡章**表示還缺判定所需的辦法本文，暫不分級。

推薦前須核對簡章。完整判準與例外見[日報提示詞](prompts/daily-collection.md)第六節。

## 取得專案

專案只有 Markdown 文件，無需安裝套件。執行日報的 AI 工具須能讀寫專案檔案、下載公開資料、開啟動態網頁及讀取 PDF、Word 附件。

目前公開目錄版在 `restructure/step1-2` 分支。直接下載預設分支 `master` 會取得舊版。可在終端機執行以下指令，或在 GitHub 切到[公開目錄版](https://github.com/workingyuanyuan/tw-highschool-ai-activity-daily/tree/restructure/step1-2)再選 **Code → Download ZIP**。

```bash
git clone --branch restructure/step1-2 --single-branch https://github.com/workingyuanyuan/tw-highschool-ai-activity-daily.git
cd tw-highschool-ai-activity-daily
```

只有網頁對話、無法讀寫專案目錄時，可直接閱讀 [digest/](digest/) 裡的日報。舊版 `daily-collection-standalone.md` 已停用。

## 執行方式

下載專案後不會自動執行。請在專案根目錄開啟支援上述功能的 AI 工具，依需要選擇以下操作。

### 1. 單次執行（產出今日日報）

當天已有日報時，重新執行會覆寫當天的快照與短日報。

```text
請讀取 prompts/daily-collection.md 並完成今天的活動日報。
```

AI 會讀取公開競賽目錄的資料（`https://yuanaruru.com/tw-hs-contests/data/contests.json`）、套用篩選與分級規則，推薦前再自行讀完簡章，並產出全量快照（`activities/activities-YYYY-MM-DD.md`）與短日報（`digest/YYYY-MM-DD.md`）。比賽的蒐集由公開競賽目錄自己的流程負責。

### 2. 離線測試分級與跨日報名，不產生日報

在 AI 工具中輸入以下文字，可用專案內的校準樣本檢查規則，無須連網。分級共六案，預期遠哲、金電光、致理盃依序為 B／D2、B／D4、B／D2，僅要求揭露的設計獎與 FUSO 為 S，假設 FUSO 改為選用 AI 則為 B／D5。

另有兩個跨日案例，檢查第一階段截止後，只有仍接受新參賽者的活動會出現在「新增 B 級」。

```text
請依 prompts/review-calibration-2026-09-01.md 執行離線回歸測試，逐案回報判定與依據，不改檔案。
```

日報完成後，也可以請 AI 依[同一份檢查提示詞](prompts/review-calibration-2026-09-01.md)比對最近兩份完整快照。若要核對原始網頁，請另開獨立對話，依[審查提示詞](prompts/audit-agent.md)抽查指定的完整快照。

### 3. 設定每日自動排程

若 AI 工具支援排程，可指定專案目錄和臺灣時間。

```text
請在這個專案目錄設定排程，每天臺灣時間 08:00 讀取 prompts/daily-collection.md，依當天的臺灣日期完成日報。
```

---

## 專案結構與文件分工

各文件依維護週期與職責分工如下：

| 檔案 | 內容與用途 | 維護時機 |
|---|---|---|
| [PROJECT.md](PROJECT.md) | 專案核心定義：篩選標準、分類邏輯、欄位規格與協作規範 | 篩選原則調整時更新 |
| [SOURCES.md](SOURCES.md) | 追蹤來源清單：包含高中職公告頁、競賽專區與平台狀態 | 新增來源或來源狀態異動時更新 |
| [CALIBRATION.md](CALIBRATION.md) | 校準樣本與分級回歸案例 | 每學年定期複查 |
| [OPERATIONS.md](OPERATIONS.md) | 網站相容性說明：記錄各來源之讀取特性與格式問題 | 網站改版或讀取異常時更新 |
| [LOG.md](LOG.md) | 執行紀錄：記錄每次日報執行狀況與問題排查 | 每次執行後追加記錄 |
| `prompts/` | 執行提示詞：提供 AI 執行每日蒐集之完整指令 | 篩選原則變更時同步更新 |

---

## 維護與變更指引

- **調整篩選標準**：請以 [PROJECT.md](PROJECT.md) 為主要修訂依據。修改後請同步更新 `prompts/daily-collection.md`，並核對校準案例。
- **擴充活動來源**：比賽由公開競賽目錄蒐集，新增來源請在目錄的工作階段處理；[SOURCES.md](SOURCES.md) 只供日報的漏收自查挑選。
- **執行紀錄存查**：每次完成蒐集後，依規範於 [LOG.md](LOG.md) 追加當次執行結果。

---

## 說明

`SOURCES.md` 與 `OPERATIONS.md` 中所記錄之各網站讀取狀態與格式特性，僅供自動化擷取與日常維護參考，不代表對各主管機關或學校網站之評價。日報所列之活動主辦單位聯絡資訊均引自各活動之公開簡章。

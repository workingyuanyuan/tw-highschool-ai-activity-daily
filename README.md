# 高中職活動日報

每天自動產出一份**高中職學生可以參加、且參加後能留下作品集素材**的活動清單。
不是把所有公告抄一遍，而是替老師剔除沒價值的公告，省下每天搜尋與判斷的時間。

產出長什麼樣，直接看範例：**[activities/activities-2026-08-17.md](activities/activities-2026-08-17.md)**
（A 級精選表格 → 每則活動的「學生實際要做什麼」「獎項」「截止日剩幾天」→ B 級補充）。

---

## 怎麼跑出今天的日報

這個 repo 裡**沒有程式**。所有邏輯都寫在 prompt 裡，由 AI 代理執行。
用任何一種 harness（Claude Code / Codex / Antigravity / Gemini CLI …）在專案根目錄開一個 session，然後：

```
請完整讀過 prompts/daily-collection.md，並依照它執行今天的蒐集。
```

代理會逐一處理 `SOURCES.md` 的來源、套用判準、寫出 `activities/activities-<今天日期>.md`。
一輪大約要幾十分鐘，中途它會自己下鑽附件、修正編碼、剔除已截止的活動。

**如果你的環境沒有檔案系統**（例如純聊天視窗、Gemini Spark 這類介面），
改貼 `prompts/daily-collection-standalone.md` 的全文，它自給自足，會直接把日報輸出在對話裡。

### 代理需要具備的能力

這兩份 prompt 對抓取能力有硬要求，缺了就會大量誤判「網站失效」：

- HTTP client（跟隨 3xx、支援 gzip/br）
- **編碼嗅探**——有些來源宣告 charset 是錯的（宣告 iso-8859-1 實際 UTF-8、完全不宣告實際 Big5）
- **瀏覽器渲染**——Wix / SPA / ischool AJAX 這類來源純 HTTP 抓到是空白
- **PDF / DOC 附件讀取**——大量活動的截止日與獎項只寫在附件簡章裡

---

## 檔案怎麼分

文件依**壽命**分工，避免會過期的實例污染不會過期的原則。

| 檔案 | 內容 | 複查週期 |
|---|---|---|
| [PROJECT.md](PROJECT.md) | 目標、判斷標準、下鑽規則、產出規格。**所有代理都讀這一份** | 使用者校準後才改 |
| [CALIBRATION.md](CALIBRATION.md) | 校準樣本（正例與反例） | 每學年 |
| [OPERATIONS.md](OPERATIONS.md) | 抓取能力、特定網站陷阱 | 每季 |
| [SOURCES.md](SOURCES.md) | 來源清單與可抓性狀態 | 隨體檢更新 |
| [SOURCE-DISCOVERY.md](SOURCE-DISCOVERY.md) | 要擴充來源時才讀的尋源方法論 | — |
| [LOG.md](LOG.md) | 每次執行紀錄，含失敗排查 | 歷史存查 |
| `prompts/` | 執行入口，兩份日報 prompt 各自自給自足 | 判準改動時同步 |
| `CLAUDE.md` / `AGENTS.md` | 只是指標檔，內容都在 PROJECT.md | — |

**每日產出（`activities/`）不進版控**，只保留一份範例；`.gitignore` 已處理。

---

## 想改判準的話

不要直接改 prompt。判準的權威來源是 `PROJECT.md`，
改完之後**必須同步更新 `prompts/` 底下兩份 prompt**（見 PROJECT.md 第 7.0 節的同步義務），
否則兩份執行入口會漂移。

執行完任務請依 PROJECT.md 第 7.2 節的格式，追加一筆到 `LOG.md`。

---

## 備註

`SOURCES.md` 與 `OPERATIONS.md` 記錄了各校／各單位網站的抓取狀態與陷阱，
是為了讓代理少踩坑，**不代表對這些網站的評價**。
日報中出現的主辦單位聯絡方式，均取自各活動公開的簡章頁面。

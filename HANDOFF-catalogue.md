# 交接：公開競賽目錄改為自己找比賽（2026-11-24）

給接手日報的新工作階段。先讀這份，再讀 `PROJECT.md`。目錄網站的規則與現況一律以
`~/Projects/docs-sites/tw-hs-contests/AGENTS.md` 為準，本 repo 不重複記錄。

兩個 repo 都是公開的：這份檔案、`LOG.md` 與目錄的檔案都不寫個人資料。

## 改了什麼

- 公開競賽目錄（`tw-hs-contests`，https://yuanaruru.com/tw-hs-contests/）從 2026-11-24 起自己找比賽：
  程式讀 `data/sources.json` 的 42 個來源列表頁，模型只判斷標題是不是比賽、簡章寫了什麼。
  這 42 個包含日報 `SOURCES.md` 原本的 21 個彙整來源，另加 14 個學校、AIdea、國教署公告，
  以及 7 個 ischool 學校公告欄。
- 目錄**不再讀日報的快照**，也用不到日報的「📋 目錄候選」與「已排除」表裡的網址。
- `pnpm publish-daily` **不再讀快照、不再跑每日流程**。它現在只檢查目錄 repo 裡已寫好的資料
  （`pnpm verify`），通過就 commit 並推送。目錄的每日更新是另一套流程：`tw-hs-contests/RUN.md`。
- 收錄邊界多了兩條：只限單一學校學生的比賽不收；運動錦標賽、運動會不收。

## 日報裡因此不對的地方（2026-11-30 已修正）

1. `prompts/daily-collection.md` 第十五節「最後一步：更新公開競賽目錄」：說 `pnpm publish-daily`
   會讀今天的快照並更新目錄，已經不是事實。照舊執行的後果：目錄正在跑的一輪若還有未完成的任務，
   它會拒絕（`not published: tasks are waiting`）；若沒有，它會把目錄 repo 裡別人寫到一半的資料推上線。
   日報不應再呼叫它。
2. 第十一節「📋 目錄候選」整節，以及「已排除」表下「被排除的比賽之後會轉進公開的競賽目錄」一句：
   目錄已不讀。`prompts/daily-collection-standalone.md` 有同樣兩處。
3. `LOG.md` 較早幾筆的提醒（`pnpm daily` 讀快照、`publish-daily` 跑每日流程）已過時。

## 目錄提供給日報的介面

完整說明在目錄 `AGENTS.md` 的「Programs that read the catalogue」一節。重點：

- 資料檔：`https://yuanaruru.com/tw-hs-contests/data/contests.json`（或目錄 clone 裡
  `git pull` 後的 `public/data/contests.json`）。每屆比賽一筆，含已截止的。
  欄位定義在 `data/schema/contest.schema.json`。
- 日報用得到、但目錄頁面不顯示的欄位都在資料檔裡，各附 `basis`（`quote` 有原句、`absent` 文件讀完沒提、
  `unread` 沒讀到）：`attendance`（是否須到場）、`ai_policy`（AI 使用規定）、`fee`、`deliverables`、
  `eligibility`（學制、分組、地區、是否須學校推薦）、`verification.unread`（沒讀到的文件）。
- `level`：`verified`（兩次獨立讀取一致）、`checked`（讀一次）、`unverified`（沒有頁面，`url` 為 `null`）。
- 能不能報名不是欄位：新參賽者的報名截止日過了就算截止，規則是目錄 `pipeline/validate.py` 的
  `entry_deadline` 與 `passed`，臺灣時間。
- 新鮮度：`generated` 是建置日；`data/runs/<日期>.json` 列出那天每個來源讀了幾頁、狀態
  （`ok`、`partial`、`failed`）；沒有那天的檔案就是那天沒跑。
- 找到但還沒讀成紀錄的比賽在 `data/candidates.json`。

目錄只收事實，不評「適不適合用 AI 完成」。S／A／B 分級、可完成性、D 代碼仍是日報自己的判斷。

## 已決定（2026-11-30，使用者）

- 日報改從目錄的 `contests.json` 出發，再套日報自己的 S／A／B 分級和 D 代碼，不再自己逐一讀來源。
  已寫進 `prompts/daily-collection.md` 與 `PROJECT.md`〇「架構」。
- 目錄的每日更新（`RUN.md`）由負責目錄的代理跑，兩個專案盡可能解耦。日報不等目錄、也不觸發目錄。
- 目錄缺日報需要的欄位時，在目錄的工作階段改，並經使用者同意；日報不改 `tw-hs-contests` 的檔案，
  也不把日報的判準寫進目錄。日報把這類需求寫在快照末尾的「給目錄的回報」。

## 目錄現況（2026-11-24）

- 92 筆紀錄：`verified` 33、`checked` 54、`unverified` 5。
- 42 個來源還沒在正式 repo 跑過完整的一輪。第一次會往回讀 120 天的公告，國教署每頁要隔 120 秒，
  光它就約 20 分鐘。
- docs-sites 底下常有其他工作階段同時修改，commit 時只加自己改的路徑，不要 `git add -A`。

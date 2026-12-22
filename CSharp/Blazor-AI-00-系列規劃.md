# 我的 Blazor 腳手架系列：寫作規劃

- 規劃日期：2026/12/16
- 專案：[NET10-Blazor-Starter](https://github.com/vulcanlee/NET10-Blazor-Starter)（規劃時版本 0.10.61，597 個 commit）
- 已完成：第 1 篇 `Blazor-AI-01.md`、第 2 篇 `Blazor-AI-02.md`
- 初稿待檢視：第 3～16 篇 `Blazor-AI-03.md`～`Blazor-AI-16.md`（2026/12/22 全部寫完初稿）

## 一、系列定位

### 寫給誰
- 開發人員
- 對 .NET 技術有興趣的人
- 想知道以後怎麼有效率地用 AI 開發 .NET 專案的人

### 第 1 篇立下的三個出發點（後續各篇要回應）
1. **快速起步的腳手架**：每個系統都要用到的功能不必每次重做，一個人也維護得起來（第 3～8、10 篇）
2. **前端 UI／UX 是弱項**：期待 AI 做出有一致性、有專業品質的畫面（第 2 篇登入頁改版起，第 9 篇專門講）
3. **維運與可觀測性的遺憾**：系統能自我偵測與回報，並透過 AI（Microsoft Agent Framework）自動提出分析與建議（第 8、13～15 篇）
- 另外兩個背景：選 Blazor 是因為只用 .NET／C# 就能一個人做出全端系統（第 11 篇改寫成 WASM 時呼應）；年初就在研究 Microsoft Agent Framework（第 14 篇連結 MFA 系列）
- 第 16 篇回顧時，逐一回答這三個出發點做到了沒有

### 每篇都講兩條線
1. **.NET 技術線**：這部分用了哪些 .NET 技術、怎麼設計、為什麼這樣設計
2. **AI 合作線**：這部分怎麼交給 AI（Claude Code／Codex）、怎麼驗收、怎麼讓它下次不再犯同樣的錯

### 固定格式
- 標題：`我的 Blazor 腳手架 N - <主題>`
- 檔名：`Blazor-AI-02.md`～`Blazor-AI-16.md`
- 每篇固定一段 **「這次怎麼跟 AI 合作／踩到什麼雷」**
- 程式碼只放少量關鍵片段（每篇 1～3 段，不貼整份檔案），其餘用概念說明、截圖、提示詞與 repo 連結
- 衍生系統（知識庫、會議語音轉文字、工程設計圖後台、系統授權管理、臨床試驗 Hub）只寫「怎麼用腳手架搭配 AI 工具做出來」：流程、花多少時間、腳手架省下哪些工，不寫各系統的內部細節

### 寫作風格（比對第 2 篇的初稿與定稿整理）
- 要做：長段落、第一人稱、口語；從事實講到感受，再對比以往沒有 AI 時的做法；坦白寫出不懂與不確定的地方
- 避免：工整的排比、每段結尾的金句、連續的「不是 A 而是 B」、過度條列與粗體小標、摘要式開頭、說教式結論
- 慣用語（說實在的、畢竟、對我而言）分散使用；不刻意模仿錯字
- 個人經歷不編造：代寫的心情標【需要你補充】，不確定的事實標【待查證】，放在文章內，定稿時拿掉

### 敘事主軸
前段照時間（從手工到交給 AI），後段照主題（腳手架本體、大改造、系統裡的 AI），最後一篇回顧。

### 每篇建議的段落結構
1. 開場：這一篇要解決什麼問題（用當時遇到的實際狀況開頭）
2. 技術說明：設計與做法，搭配 1～3 段關鍵程式碼
3. 這次怎麼跟 AI 合作／踩到什麼雷
4. 結果：數字、截圖或前後對照
5. 下一篇預告

## 二、篇目總覽（16 篇，分四部）

| 部 | 篇 | 標題（暫定） | 時間範圍 |
| --- | --- | --- | --- |
| 一、起源與轉折 | 1 | 為什麼會有這樣的專案（已完成） | 2026/03 |
| | 2 | 停了 7 週之後，第一次把工作交給 Claude Code（已完成） | 2026/05 |
| | 3 | 讓 AI 照我的規矩寫：CLAUDE.md 與守門測試（初稿） | 2026/05～12 |
| | 4 | 一個人、沒有 CI，品質怎麼守（初稿） | 2026/08～11 |
| 二、腳手架本體 | 5 | 分層架構與 CRUD 產生器（初稿） | 2026/08～11 |
| | 6 | 權限設計：RBAC、宣告式選單與動作級授權（初稿） | 2026/06～10 |
| | 7 | 登入的演進：從 Cookie 到 JWT＋刷新 Token（初稿） | 2026/03～11 |
| | 8 | 維運的地基：日誌、稽核、排程、備份與健康監控（初稿） | 2026/08～12 |
| | 9 | 一個不擅長前端的人，怎麼讓 AI 做出一致的介面（初稿） | 2026/05～11 |
| | 10 | 從腳手架到新系統：五套系統是怎麼做出來的（初稿） | 2026/09～11 |
| 三、大改造 | 11 | 從 Blazor Server 改成 WASM＋純 API（初稿） | 2026/11 |
| | 12 | 升級 .NET 11、PWA 與載入體驗（初稿） | 2026/11～12 |
| 四、系統裡的 AI | 13 | AI 日誌與例外分析，以及 AI 的成本管理（初稿） | 2026/09～10 |
| | 14 | 改走 Microsoft Agent Framework 與系統管理助理（初稿） | 2026/11 |
| | 15 | 系統巡檢報告：燈號交給程式，說明交給 AI（初稿） | 2026/11 |
| | 16 | 回顧：一個人加 AI Agent 的這一年（初稿） | 全年 |

> 16 篇是目前的規劃，寫的時候可以再合併或拆開。

## 三、各篇規劃

以下「參考素材」的路徑都相對於專案 repo 根目錄；`docs/changelog/` 每份變更紀錄都寫了動機、做法與驗證，是最直接的寫作來源。

---

### 第 1 篇：為什麼會有這樣的專案（已完成）
- 內容：2026/03/03～03/17 用手工加 Copilot 補全完成第一版（59 個 commit），技術堆疊與分層，最後用一張表對照 AI Agent 介入前後
- 與後續的銜接：結尾可以加一段預告第 2 篇「停了 7 週之後」

---

### 第 2 篇：停了 7 週之後，第一次把工作交給 Claude Code（已完成）
**要講的事**
- 03/17 之後停了 7 週，05/07 重新開始，這次改用 Claude Code
- 從「程式碼補全」變成「交辦工作」：差別在哪裡，心態怎麼調整
- 第一批交給 AI 的工作：重寫 README 與系統設計文件、六份腳手架規劃與待辦、JWT API 認證與統一回傳格式、第一個 CI 與測試
- AI 第一次在 git 分支上工作（`claude/...` 分支合併回 main）

**.NET 技術線**
- 三月就有的 `ApiResult<T>`／`PagedResult<T>`，在 5/8 補上欄位驗證錯誤、TraceId 與 `ApiExceptionFilter`
- JWT 認證第一次加進來（之後第 7 篇會講它怎麼長大）
- 呼應第 1 篇：5/7 先改版登入頁（前端弱項）、5/12 系統健康監控頁（維運遺憾的第一步）

**這次怎麼跟 AI 合作／踩到什麼雷（素材）**
- 先讓 AI 讀懂既有專案、寫出設計文件，再開始改程式
- 第一次看到 AI 一口氣產生大量文件與規劃時的感受：哪些可用、哪些要退回
- 還不知道要怎麼把「我的寫法」告訴 AI → 引出第 3 篇

**建議程式片段**
- `src/MyProject/MyProject.Dtos/Commons/ApiResult.cs`（只取型別定義）

**截圖／提示詞**
- 當時交給 Claude Code 的第一個提示詞（如果還留著）
- git log 中 05/07～05/08 的 commit 列表

**參考素材**
- `git log --since=2026-05-01 --until=2026-05-31`
- 第一份「建立 CRUD 網頁 Prompt」與 `copilot-instructions.md`（03 月就出現，可對照 05 月之後的 `CLAUDE.md`）

---

### 第 3 篇：讓 AI 照我的規矩寫：CLAUDE.md 與守門測試（初稿）
**要講的事**
- `CLAUDE.md`（與內容相同的 `AGENTS.md`）放什麼：通用行為準則＋專案的不變量
- 「開發慣例與限制速查」：把踩過的雷逐點記下，AI 動手前先讀
- 只寫在文件裡的規則 AI 還是會漏 → 改成**守門測試（Convention Tests）**：用測試讀原始碼，違反慣例就建置失敗
- 文件也是規格：PRD、操作說明、使用手冊，以及「每次異動要確認文件一起更新」的規則

**.NET 技術線**
- 用 xUnit 讀原始碼做慣例檢查（`SourceTree` 共用讀檔）
- 幾個代表性的守門測試：表單選項（`FormOptionsConventionTests`）、色票（`ThemeConventionTests`）、日誌寫法（`LoggingConventionTests`）、PWA（`PwaConventionTests`）

**這次怎麼跟 AI 合作／踩到什麼雷（素材）**
- 同一個錯 AI 犯第二次時，不是再講一次，而是寫成規則或測試
- `CLAUDE.md` 只寫現行規則、不寫版本標註：為什麼這樣決定
- 規則寫太多會不會反而變成負擔？怎麼取捨

**建議程式片段**
- `CLAUDE.md` 中「最關鍵的不變量」的一兩條
- `src/MyProject/MyProject.Tests/Client/FormOptionsConventionTests.cs` 的一個測試方法

**截圖／提示詞**
- 守門測試失敗時的訊息（讓讀者看到它怎麼擋下 AI）

**參考素材**
- `CLAUDE.md`、`AGENTS.md`
- `docs/architecture/開發慣例與限制速查.md`
- `docs/README.md`（352 份文件的分類方式）

---

### 第 4 篇：一個人、沒有 CI，品質怎麼守（初稿）
**要講的事**
- 從 0 個測試到 3,465 個測試
- 本機一鍵品質關卡 `Invoke-QualityGate.ps1` 的 8 個步驟：Restore、Build、Format、Test、Coverage、Docs encoding、CRUD anchors、Vulnerability
- 為什麼後來把 GitHub Actions 的 CI 拿掉，改成提交前在本機跑
- 覆蓋率門檻：整體下限＋18 個安全關鍵檔案各自的下限
- 實機驗證：測試過了不代表畫面對，AI 改完要真的跑網站看

**.NET 技術線**
- xUnit、bUnit 元件測試、覆蓋率蒐集
- `dotnet format --verify-no-changes`、`dotnet list package --vulnerable`

**這次怎麼跟 AI 合作／踩到什麼雷（素材）**
- AI 說「完成了」不等於完成：要求它跑品質關卡、附上結果
- 偶發失敗的元件測試（Dispose 搶訂閱清單）是怎麼被抓出來的
- 重構類工作要附測試報告：證明改了什麼、如何證明沒有影響

**建議程式片段**
- `scripts/Invoke-QualityGate.ps1` 的步驟清單（第 84～97 行附近）

**截圖／提示詞**
- 品質關卡跑完的結果表（每個步驟的結果與耗時）

**參考素材**
- `docs/changelog/2026-08-26-工程品質關卡.md`
- `docs/changelog/2026-10-03-本機一鍵品質關卡.md`
- `docs/changelog/2026-10-03-bUnit元件測試.md`
- `docs/changelog/2026-11-16-伺服器端補測與覆蓋率門檻.md`
- `docs/guides/測試指南.md`、`docs/operations/CI-CD與品質檢查.md`

---

### 第 5 篇：分層架構與 CRUD 產生器（初稿）
**要講的事**
- 六個分層專案與相依方向：Web → Business → AccessDatas，`Share` 不相依任何專案
- 資料服務注入 `IDbContextFactory`，每個方法用完即棄（取代手動清除 EF 追蹤）
- 從 AutoMapper 換成 Mapperly：授權改變與編譯時檢查
- CRUD 產生器 `New-CrudModule.ps1`：一行指令產生一組 CRUD 並自動登記（選單、權限、說明、migration）
- 畫面選項資料一致性：開窗時重讀選項、存檔時伺服器以 `SelectedOptionGuard` 擋下已停用的選項

**.NET 技術線**
- EF Core＋SQLite、migration
- Mapperly（source generator）
- Blazor 表單、AntDesign Table

**這次怎麼跟 AI 合作／踩到什麼雷（素材）**
- 產生器的樣板就是「教 AI 怎麼寫 CRUD」的最好教材：AI 照樣板做，比照文字說明做穩定得多
- 產生器登記錨點失效：AI 改了程式卻沒發現產生器壞了 → 品質關卡加入錨點檢查

**建議程式片段**
- `New-CrudModule.ps1` 的使用方式（一行指令）
- `src/MyProject/MyProject.Business/Helpers/SelectedOptionGuard.cs` 的呼叫方式

**截圖／提示詞**
- 產生器執行後產生的檔案清單、新頁面畫面

**參考素材**
- `docs/architecture/架構總覽.md`
- `docs/guides/建立一個新 CRUD 操作網頁說明.md`
- `docs/changelog/2026-08-26-CRUD樣板收斂與產生器重寫.md`
- `docs/changelog/2026-10-04-CRUD產生器一鍵到位.md`
- `docs/changelog/2026-11-14-以Mapperly取代AutoMapper.md`
- `docs/changelog/2026-11-14-畫面選項資料一致性.md`

---

### 第 6 篇：權限設計：RBAC、宣告式選單與動作級授權（初稿）
**要講的事**
- 角色權限從最早的清單，變成對應功能表的二維分組結構
- 宣告式頁面權限：`Menu.json`（每項唯一 id）＋ `SidebarMenuService.MenuPermissionMap` ＋權限鍵常數
- 動作級授權：`[HasPermission("resource:action")]` ＋ `IPermissionChecker`，UI 與 API 共用同一個權威來源
- 團隊權控：紀錄的分類與團隊標籤
- 首頁不受權限限制（`PermissionRules.OpenToEveryone`）

**.NET 技術線**
- ASP.NET Core 授權篩選器、自訂 Attribute
- 無權限回 403 但維持 `ApiResult` 格式

**這次怎麼跟 AI 合作／踩到什麼雷（素材）**
- 「動作級授權名不副實」的兩個缺陷是怎麼被發現的
- 權限一致性的四方守門測試：選單、頁面、API、角色矩陣要對得上

**建議程式片段**
- `src/MyProject/MyProject.Web/Filters/HasPermissionAttribute.cs` 的用法（掛在一個 Controller action 上）
- `Menu.json` 的一個項目＋對應的 `MenuPermissionMap`

**截圖／提示詞**
- 角色權限編輯畫面（兩欄卡片）

**參考素材**
- `docs/security/認證授權與權限機制.md`
- `docs/changelog/2026-07-09-選單改用IPermissionChecker.md`
- `docs/changelog/2026-08-26-權限一致性修正.md`
- `docs/changelog/2026-09-19-權限控管設計指南.md`

---

### 第 7 篇：登入的演進：從 Cookie 到 JWT＋刷新 Token（初稿）
**要講的事**
- 演進路線：Cookie 登入 → 記住我、滑動續期 → 兩步驟驗證、Google 登入、密碼原則與登入鎖定 → `SecurityStamp` 強制登出 → 純 Token 登入
- 刷新 Token 一律經 `IRefreshTokenStore`：落庫、輪替、重用就撤銷整次登入
- API 的目前使用者由 `ApiActorMiddleware` 載入（唯一的載入規則）
- 登入失敗告警：抓帳號鎖定擋不到的橫向猜測

**.NET 技術線**
- ASP.NET Core 驗證、JWT Bearer、Data Protection
- 刷新 Token 輪替的資料表設計

**這次怎麼跟 AI 合作／踩到什麼雷（素材）**
- 「登入存不住」：Data Protection 金鑰與 Cookie 效期的連環問題
- 三項「防線存在但不生效」的缺陷：寫了安全機制，不代表它真的有作用
- 安全相關的修改要求 AI 實際打 API 驗證，不只看程式碼

**建議程式片段**
- `src/MyProject/MyProject.Business/Services/Other/RefreshTokenStore.cs` 的輪替與重用偵測（只取核心判斷）

**截圖／提示詞**
- 兩步驟驗證設定畫面

**參考素材**
- `docs/security/` 全部四份文件
- `docs/changelog/2026-09-19-登入存不住修正.md`
- `docs/changelog/2026-09-21-三項防線失效修正.md`
- `docs/changelog/2026-10-04-兩步驟驗證.md`
- `docs/changelog/2026-11-10-WASM遷移M1基礎建設.md`
- `docs/changelog/2026-11-07-登入失敗告警與稽核索引.md`

---

### 第 8 篇：維運的地基：日誌、稽核、排程、備份與健康監控（初稿）
**要講的事**
- 每個系統上線後都會需要、但開發時常被忽略的東西（呼應第 1 篇「維運與可觀測性的遺憾」）
- 日誌與例外：日誌等級前後端同一套規範、錯誤追蹤碼、前端錯誤回報（`client-error-reporter.js`）
- 稽核紀錄防竄改：簽章＋雜湊鏈，每天自動驗證
- 排程作業框架、系統參數、備份與還原（整個資料根目錄）、資料保留與清理
- 系統健康監控：從資料目錄到 CPU、記憶體、作業系統事件
- 系統與資料分離：所有檔案放在資料根目錄，IIS 目錄只放發佈檔

**.NET 技術線**
- NLog、`IHostedService` 排程、`TimeProvider`
- SQLite 線上備份、HMAC 雜湊鏈

**這次怎麼跟 AI 合作／踩到什麼雷（素材）**
- 先寫「日誌與例外處理 PRD」再讓 AI 依缺口清單分 P0／P1／P2 修
- 日誌等級稽核：一次修 75 處，再加守門測試讓它不再走樣
- 撤銷一次評估（0.10.53）：AI 做出來的東西不合用時，果斷退回

**建議程式片段**
- 稽核雜湊鏈的計算（`AuditChainStore.cs` 的核心幾行）
- 排程作業的宣告方式（一個作業的設定）

**截圖／提示詞**
- 系統健康監控頁、稽核紀錄「驗證完整性」結果

**參考素材**
- `docs/prd/日誌與例外處理-prd.md`
- `docs/changelog/2026-10-01-日誌例外P0修正.md`、`P1`、`P2`
- `docs/changelog/2026-11-08-稽核紀錄防竄改.md`
- `docs/changelog/2026-10-04-排程作業框架.md`
- `docs/changelog/2026-12-10-系統備份改為整個資料根目錄.md`
- `docs/features/系統健康監控.md`、`docs/operations/備份與還原操作手冊.md`

---

### 第 9 篇：一個不擅長前端的人，怎麼讓 AI 做出一致的介面（初稿）
**要講的事**
- 呼應第 1 篇的第二個出發點：前端 UI／UX 不是我的專長，以往的系統畫面不好看、也沒有一致性
- 演進路線：5/7 登入頁玻璃擬態改版 → 8/25 工具列 emoji 改用 Material Icon → 9 月「粉梅暖雪」登入頁、對話窗 UI 設計規範與果凍動畫、全站粉梅視覺收尾 → 11 月表格欄寬、手機寬度、操作按鈕改成無框線小方塊
- 從「每次調一頁」到「先訂規範」：介面視覺設計規範、對話窗 UI 設計規範
- 色票的唯一來源 `theme.css` 的 `:root`，樣式寫哪裡看 DOM 位置（浮層 → `OverlayStyles.razor`，頁面內 → `theme.css`）
- 衍生系統的畫面改善再移植回腳手架（操作按鈕比照 KnowledgeExtraction.AI、操作說明對齊 ReviewSkills.AI）

**.NET 技術線**
- Blazor scoped CSS 的限制：寫在元件 scoped CSS 的樣式套不到 AntDesign 渲染在 `AntContainer` 底下的浮層
- AntDesign 主題覆寫、CSS 變數別名層（`--ov-*`、`--login-*`）

**這次怎麼跟 AI 合作／踩到什麼雷（素材）**
- 不會前端的人怎麼描述想要的畫面：給參考系統、給截圖、讓 AI 先提多個方案
- 側邊欄展開後出現黑字與藍字：AntDesign 蓋過了自訂配色
- 操作按鈕原本寫在 scoped CSS 的外觀從來沒套到 AntDesign 按鈕上
- 色票守門（`ThemeConventionTests`）：不讓 AI 在各處寫死顏色

**建議程式片段**
- `theme.css` 的 `:root` 色票幾行
- `ThemeConventionTests` 的一個檢查

**截圖／提示詞**
- 登入頁三個時期的對照（3 月、5/7 玻璃擬態、9 月粉梅暖雪）
- 對話窗改版前後、手機寬度的清單頁

**參考素材**
- `docs/architecture/介面視覺設計規範.md`、`docs/architecture/對話窗 UI 設計規範.md`
- `docs/changelog/login-redesign.md`
- `docs/changelog/2026-08-25-按鈕圖示慣例統一.md`
- `docs/changelog/2026-09-18-對話窗UI設計規範.md`、`2026-09-18-對話窗果凍共用基底.md`
- `docs/changelog/2026-09-19-全站粉梅視覺收尾.md`、`2026-09-19-側邊欄選單文字對比修正.md`
- `docs/changelog/2026-11-15-手機寬度的工具列與每一張表.md`、`2026-11-15-操作按鈕改成無框線小方塊.md`
- 載入體驗（骨架、進度條）放在第 12 篇，這裡只帶一句

---

### 第 10 篇：從腳手架到新系統：五套系統是怎麼做出來的（初稿）
**要講的事**
- 複刻腳本 `New-StarterProject.ps1`：換 namespace、專案名稱、系統名稱、開發連接埠，清掉腳手架自己的歷史文件
- 複刻之後怎麼用 AI 開發：先整理客戶需求、寫 PRD，再交給 Claude Code
- 五套系統：知識庫、會議紀錄語音轉文字、工程設計圖後台管理、系統授權管理、臨床試驗 Hub
- 主例：臨床試驗 Hub 不到兩天完成，之後與醫師討論迭代
- 腳手架省下哪些工：登入、權限、日誌、稽核、備份、AI 基礎建設全部不用重做

**.NET 技術線**
- 複刻腳本做了哪些替換、怎麼確認沒有殘留
- 衍生專案的 migration 重建、版本號重設為 1.0.0

**這次怎麼跟 AI 合作／踩到什麼雷（素材）**
- 複刻腳本自己也要實際跑一次新專案驗證（曾經修出 4 個會讓新專案出錯的問題）
- 每套系統開發時發現的通用改善，再移植回腳手架

**建議程式片段**
- `New-StarterProject.ps1` 的一行使用方式

**截圖／提示詞**
- 開發臨床試驗 Hub 時給 AI 的需求描述（去除敏感內容）
- 各系統的時間對照（從複刻到可展示花了多久）

**參考素材**
- `docs/guides/腳手架新專案啟動流程.md`
- `docs/features/腳手架總覽與複刻上手.md`
- `docs/changelog/2026-11-08-複刻腳本驗證與修正.md`
- `docs/changelog/2026-11-15-複刻腳本換系統名稱與實機全測.md`
- `docs/changelog/2026-06-22-通用型改善移植.md`

---

### 第 11 篇：從 Blazor Server 改成 WASM＋純 API（初稿）
**要講的事**
- 為什麼要改：第 1 篇選 Blazor Server 的理由，在系統變大後的代價
- 改成 WASM 之後，前後端仍然只用 .NET／C#：呼應第 1 篇選 Blazor 的初衷
- 先做可行性分析報告，再拆成 12 個里程碑（M01～M12），每個里程碑都有測試報告
- 改完的架構：獨立 WASM 靜態站台＋純 API 主機，同站台或雙站台部署
- 最終驗收：全功能回歸、雙站台、真實模型 AI、離線

**.NET 技術線**
- Blazor WebAssembly、前端只能參考 Dtos／Models／Share
- 前端連伺服器一律經 `ApiAddress`
- AI 串流改用 NDJSON

**這次怎麼跟 AI 合作／踩到什麼雷（素材）**
- 這麼大的改寫，怎麼切成 AI 可以一次做完、又能驗收的里程碑
- 每個里程碑都要求一份測試報告
- 改寫期間踩到的雷：勾選欄造成清單頁空白、提示框擋住關閉鈕等

**建議程式片段**
- `src/MyProject/MyProject.Web.Client/Api/ApiAddress.cs`（同站台／雙站台的判斷）

**截圖／提示詞**
- 改寫前後的架構圖
- 里程碑清單

**參考素材**
- `docs/migration/WASM改寫可行性分析報告.md`
- `docs/migration/WASM遷移計畫.md`
- `docs/migration/測試報告/`（M01～M12 與最終驗收）

---

### 第 12 篇：升級 .NET 11、PWA 與載入體驗（初稿）
**要講的事**
- 升級 .NET 11：新的 Blazor 分析器、`ValidateAsync` 非同步表單驗證、WASM 發佈瘦身
- PWA：Service Worker 只快取前端檔案、絕不快取 API；新增伺服器端點要加進 `networkOnlyPaths`
- 部署踩雷：http 加 IP 時 `crypto.subtle` 不存在、瀏覽器關掉 JIT 時的提示
- 載入體驗：先畫框架、骨架、頂端進度條，不再整片空白

**.NET 技術線**
- .NET 11 Blazor 新功能
- Service Worker、`FormLoadGate`、`LoadingPlaceholders`、`ClientActivity`

**這次怎麼跟 AI 合作／踩到什麼雷（素材）**
- 用 AI 寫探索腳本做全面實機探索（每個 API、錯誤輸入、慢速網路、離線、手機）
- 新版 SDK 的資訊 AI 不一定知道：要先查證再讓它改

**建議程式片段**
- `service-worker.published.js` 的 `networkOnlyPaths`
- `FormLoadGate` 的用法（先開窗再讀）

**截圖／提示詞**
- 骨架載入畫面、PWA 安裝畫面、離線提示列

**參考素材**
- `docs/migration/測試報告/升級NET11.md`
- `docs/migration/測試報告/NET11全面實機探索.md`
- `docs/changelog/2026-11-13-WASM遷移M12PWA與離線.md`
- `docs/changelog/2026-11-15-http也能啟動.md`
- `docs/changelog/2026-12-11-換頁與載入改用骨架與頂端進度條.md`
- `docs/changelog/2026-12-11-瀏覽器增強安全性提示.md`

---

### 第 13 篇：AI 日誌與例外分析，以及 AI 的成本管理（初稿）
**要講的事**
- 系統裡第一個 AI 功能：日誌檢視頁的 AI 分析（第 1 篇期待的「AI 自動提出分析與建議」第一次實現）
- AI 例外分析：分析報告、多輪追問、匯出 PDF
- 成本管理：Token 用量、費用計算（USD／TWD）、AI 對話紀錄、提示詞版本化、每人每日／每月用量上限
- AI 模型計費更新指南：模型調價或下架時怎麼更新

**.NET 技術線**
- 呼叫 Azure OpenAI／OpenAI、串流顯示
- Token 記帳與費用計算的資料設計

**這次怎麼跟 AI 合作／踩到什麼雷（素材）**
- 用 AI 開發 AI 功能：提示詞也是程式的一部分，要版本化
- 模型名稱不帶日期後綴、推論等級與工具不相容等供應商細節

**建議程式片段**
- 費用計算的核心（`AiUsageCostCalculator.cs`）
- 一份提示詞範本

**截圖／提示詞**
- AI 例外分析對話窗、Token 用量趨勢圖

**參考素材**
- `docs/features/AI日誌分析.md`、`docs/features/AI例外分析.md`
- `docs/changelog/2026-09-11-日誌AI分析.md`
- `docs/changelog/2026-09-17-LLM呼叫費用計算.md`
- `docs/changelog/2026-10-04-AI提示詞管理.md`、`2026-10-04-AI用量配額.md`
- `docs/operations/AI模型計費更新指南.md`

---

### 第 14 篇：改走 Microsoft Agent Framework 與系統管理助理（初稿）
**要講的事**
- 第 1 篇提到年初就在研究 MAF：從 MFA 系列的練習到放進正式系統
- AI 呼叫改走 MAF 的四個階段：換底層、串流與停止產生、Agent 骨架、工作流程
- 系統管理助理：每則訊息自動分派領域、依權限執行工具
- 工具分三級：唯讀查詢、經核准才執行的可復原異動、要輸入「確認」的不可復原操作
- 後來移除 Agent 測試台與工作流程：做出來的功能不一定要留
- 與 MFA 系列互相連結（MFA010 函式工具呼叫、MFA011 工具核准、MFA012 中介層）

**.NET 技術線**
- Microsoft Agent Framework、Function Calling、Responses API
- 工具核准窗的流程設計

**這次怎麼跟 AI 合作／踩到什麼雷（素材）**
- 帶工具時的 400 `reasoning_effort` 錯誤、改走 Responses API
- AI 修改 AI 功能要實際跑網站驗證，不能只看單元測試

**建議程式片段**
- 一個系統管理助理工具的定義
- 核准流程的判斷

**截圖／提示詞**
- 系統管理助理對話與核准窗
- 範例問句

**參考素材**
- `docs/architecture/MAF-AI呼叫架構.md`
- `docs/features/系統管理助理.md`
- `docs/changelog/2026-11-02-AI呼叫改走MAF.md` 起的四階段
- `docs/changelog/2026-11-06-系統管理助理M1.md`～`M4`
- `docs/changelog/2026-11-14-移除Agent測試台與Agent工作流程.md`

---

### 第 15 篇：系統巡檢報告：燈號交給程式，說明交給 AI（初稿）
**要講的事**
- 從「AI 定時巡檢」改成「程式規則判燈號、AI 只寫說明」：為什麼不讓 AI 決定燈號
- 日報、週報、月報，報告可下載 PDF、信件附 PDF
- 報告內容不放路徑、設定值、例外內文與帳號
- 備份可還原驗證（`BackupVerifier`）

**.NET 技術線**
- 規則引擎設計（`SystemReportRules`）
- PDF 產生、信件附件加密

**這次怎麼跟 AI 合作／踩到什麼雷（素材）**
- 哪些判斷可以交給 AI、哪些不行：可重現、可稽核的判斷留給程式
- 對話中產生巡檢報告的兩個明文例外，以及為什麼不要擴大

**建議程式片段**
- 一條巡檢規則的寫法

**截圖／提示詞**
- 有燈號的日報、PDF 報告

**參考素材**
- `docs/prd/系統巡檢報告-prd.md`
- `docs/changelog/2026-11-20-系統巡檢報告M1.md`～`2026-11-23-系統巡檢報告M4.md`

---

### 第 16 篇：回顧：一個人加 AI Agent 的這一年（初稿）
**要講的事**
- 數字回顧：版本、commit、檔案、測試、文件的變化（延續第 1 篇的對照表，更新到收尾時）
- 逐一回答第 1 篇的三個出發點：腳手架、前端 UI／UX、維運與可觀測性，各做到了多少
- 角色的改變：從寫程式變成整理需求、定規則、驗收
- 有效的做法：規則寫成測試、里程碑加測試報告、實機驗證、決定紀錄
- 失敗與撤銷：撤銷評估、移除功能、死碼清理
- 給想開始用 AI 開發 .NET 專案的人的建議

**這次怎麼跟 AI 合作／踩到什麼雷（素材）**
- 全系列踩雷的總整理

**參考素材**
- `docs/changelog/2026-10-03-腳手架路線圖v2-前提修訂與翻案.md`
- `docs/changelog/2026-12-09-撤銷維護性評估.md`
- `docs/changelog/2026-11-26-死碼清理.md`
- `docs/migration/測試報告/重複程式碼與死碼清理.md`

## 四、寫作前的待辦
- [ ] 每篇動筆前，用 `git log` 確認該篇時間範圍內的 commit 與版本號
- [ ] 截圖統一在同一版本、同一組測試資料下拍
- [ ] 第 10 篇的衍生系統內容先確認可公開的範圍
- [ ] 第 14 篇與 MFA 系列互相加連結
- [ ] 第 16 篇的數字在收尾時重新統計

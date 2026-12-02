---
name: wanfangai-publish
description: 醫智匯平台上的工具要存版本、發佈測試版或正式版、更新已上線的工具時用（使用者說「發佈」「放上去試試」「上線」，而且是醫智匯的工具）；上線後的維運與錯誤碼也在這裡找。
---

## 先用平台工具（這個 plugin 帶了醫智匯的平台工具）

0. **先確定是醫智匯的工具**：使用者沒說要放在醫智匯（院內平台）給院內同仁用、也沒有貼連接頁的文字，只說「做一個小工具」，
   或要做網頁、表單、後台、儀表板而提到科室、病房、同事、院內時，**動手之前、也在用別的建站工具（例如 Sites）之前**，
   先問一句：「這個工具是要放在**醫智匯平台給院內同仁用**，還是**自己用、不放院內**？」
   答院內用：用醫智匯做，不要改用別的建站工具——那些放在院外，同事要另外登入，資料也不在院內（2026-11-11 S64 第四輪，第 350 項）。
   答自己用：這份與其他醫智匯 skill 都不用、也不要呼叫 `wanfangai_` 工具，照一般的方式做（2026-10-12 Gary：有些同仁也做自己的專案）。
1. **先呼叫 `wanfangai_status`**（工具清單裡沒看到就先用工具搜尋找 `wanfangai`）。回了使用者的名字＝平台工具可用，接下來一律用工具：
   查重複 `wanfangai_find_similar`、分級問診 `wanfangai_classify`、建立應用 `wanfangai_create_app`、
   存版本 `wanfangai_save_version`（不用 git；檔案多、有圖片或有建置輸出時，先用 `wanfangai_upload_url` 拿上傳網址，
   在專案資料夾執行這份 skill 旁 `wanfangai-publish` 的 `scripts/pack-upload.cjs` 打包上傳，再帶 upload_id 存）、
   換電腦或本機沒有專案資料夾時用 `wanfangai_read_files` 讀回來、發佈 `wanfangai_publish`、問狀態與發佈進度 `wanfangai_app_status`。
   分級的題目與建立前的確認**在醫智匯的網頁上由使用者本人答**：工具回網址，把網址給他、請他答完回來說一聲，你再呼叫一次。發佈前的同意**由平台的表單直接問他**。你不要在對話裡問那幾題、不要替他回答、不要用瀏覽器替他按、不要自己說是幾級。
2. 回「Authentication required」：請使用者登入，在瀏覽器**確認頁面上是他本人的名字**（不是就按「換成我的帳號」）、
   共用電腦**每次都要再勾**「這是大家共用的電腦」（預設不勾），再按「允許」，**完成後再呼叫一次**。
   Codex：按「重新連線」（或 設定 → 外掛程式 → MCP → wanfangai 的「驗證」）。
   Claude 桌面版（Code）：對話裡會出現「This MCP server needs you to sign in」卡片，請他按卡片上的「Open MCP servers」，在 wanfangai 那一列按「Connect」。
   Claude Code 終端機：在對話框輸入 `/mcp`，選 `plugin:wanfangai:wanfangai` 登入；看不到登入的選項，就請他在終端機執行 `claude mcp login plugin:wanfangai:wanfangai`。
   在這之前**不要改用下面的做法、不要先做本機原型**。
3. **找不到 `wanfangai_` 開頭的工具**：告訴使用者「醫智匯的平台工具沒有連上」。
   Codex，**以前用過、突然找不到**：多半是連線中斷了，Codex 還留著失效的登入資料，所以不會跳「驗證」（2026-11-13，第 360 項）。
   照官方做法 `troubleshoot` 的「以前連得上，突然找不到醫智匯的工具」做：請他把 ChatGPT **完全結束再打開**（Windows：工作列右下角的 ChatGPT 圖示按右鍵選「Exit」，只關視窗不算；Mac：⌘Q），
   到 設定 → 外掛程式 → MCP 在 wanfangai 那一列按「驗證」、在瀏覽器確認是他的名字（共用電腦再勾一次「這是大家共用的電腦」）再按「允許」，再到 **Codex** **開一個新的對話**（左上角選「Codex」，不是「ChatGPT」；這個對話拿不到工具，不要在這裡重試）；
   把那一段的網址 https://platform.wanfangai.tw/help#reconnect 給他。不要代跑 `codex mcp logout`、不要用 Computer Use 替他按。
   共用電腦閒置兩小時、或連上滿 12 小時就會結束，是正常的，照同樣的步驟重新連上就好。
   **不要叫他重裝外掛**，照那一段做完還是不行才是。第一次用：請他到 設定 → 外掛程式 → MCP 看 wanfangai 是不是要按「驗證」。
   Claude 桌面版（Code）：請他到 設定 → Customize → Plugins 打開 Wanfangai，看開關有沒有開、有沒有「Connectors」分頁（沒有就是舊版，按「Update」），再開一個新的 Code 對話。
   Claude Code 終端機：請他在 `/mcp` 看 `plugin:wanfangai:wanfangai` 是不是被關掉或連不上；清單裡沒有，請他把 Claude 完全關掉重開（剛裝或剛更新外掛時會這樣），
   還是沒有就執行 `claude plugin update wanfangai@wanfangai` 再重開。
   他確認了、還是沒有平台工具，才照下面的做法。
4. **有平台工具時不要用 `read.cjs`**：做法用 `wanfangai_list_skills`、`wanfangai_read_skill` 讀。
   `read.cjs` 回 DNS、ENOTFOUND、EAI_AGAIN、ECONNREFUSED、fetch failed 這類錯誤，是這台電腦的沙箱擋了它的網路，**不是平台壞了，也不是要重新驗證**：
   不要跟使用者說平台連不上、不要叫他去按「驗證」，改用平台工具繼續（2026-10-12 演練站：叫使用者去驗證，但他早就驗證過了）。
   沒有平台工具、非用 `read.cjs` 不可時，直接用要求提高權限的方式執行它（Codex：`sandbox_permissions: "require_escalated"`；Claude Code：有開沙箱就用 `dangerouslyDisableSandbox: true`），不要先在一般沙箱跑。
5. **這個平台已停發設定碼**：不要向使用者要設定碼、不要叫他去連接頁產生設定碼，
   也不要找 `bootstrap.cjs`、`create-app.cjs`、`rotate-key.cjs`（這版外掛沒有）；專案鑰匙與 git 也都不用。
   平台工具連不上就停下來，請使用者照第 2、3 步處理，或到平台的「連接 AI 助手」頁看步驟。
   下面的做法只剩讀做法與說明可以參考，要做的事一律用平台工具。


# 檢核與發佈

**規則只有一份：平台上的契約（llms.txt）。**一律一章一章讀：

```
node "<這個資料夾>/scripts/read.cjs" contract 4
```
```
node "<這個資料夾>/scripts/read.cjs" contract 6
```

`<這個資料夾>` 是這份 SKILL.md 所在的資料夾（完整路徑去掉 `SKILL.md`；Windows 也用 `/`），長得像 `~/.codex/plugins/cache/wanfangai/wanfangai/<版本>/skills/<skill 名稱>`（Codex）或 `~/.claude/plugins/cache/wanfangai/wanfangai/<版本>/skills/<skill 名稱>`（Claude Code）——**照這份 SKILL.md 實際的路徑填，不要自己拼**。每一份醫智匯 skill 的 `scripts/read.cjs` 都一樣，這份的找不到就用 `wanfangai-connect` 那份的（2026-10-01 第 171 項）。

**一個指令只讀一章**（兩章放在同一個指令裡，加起來就超過讀取工具的上限，會被截掉）。
每一章的輸出最後一行是「（第 N 章到此結束）」；**沒看到這一行、或看到 `truncated`／`omitted` 之類的省略標記，就單獨再讀那一章**，不要憑記憶補。

## 做法

1. 存到雲端之前：第 4 章的檢核；分支與提交慣例在第 5 章。
   **`git fetch`、`git push` 直接用要求提高權限的方式執行**，帶鐵律 2「沙箱：不經 helper 的做法」的標頭——沙箱擋 git 的網路（撞到 `127.0.0.1:9`），node 不受影響（第 181 項）。
2. 使用者說發佈：第 6 章。**預設直接發正式區，他要求先測試、先給自己看才發測試版**（團隊 2026-12-02）。**第一次上正式區，先單獨問「給誰用」、等他回答，再問要不要發佈**（第 6 章；細節在第 4.55 章）。
3. 遇到要人在網頁上按的按鈕：第 7 章。上線之後的事：第 8 章。
4. 收到錯誤碼：第 9 章。照回應的 `hint` 告訴使用者要按哪裡，不要自己猜。
5. 推不上去、要換這台電腦的專案鑰匙：**直接用要求提高權限的方式**執行（先試寫、寫不進去就不換）：
   ```
   node "<這個資料夾>/scripts/rotate-key.cjs" <金鑰檔完整路徑> <slug>
   ```

平台發佈時會自己檢查 pipeline、等級與開放程度；被擋下時照實告訴使用者原因與做法，不要想辦法繞過。

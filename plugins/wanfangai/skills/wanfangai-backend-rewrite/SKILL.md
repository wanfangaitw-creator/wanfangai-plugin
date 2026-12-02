---
name: wanfangai-backend-rewrite
description: "醫智匯平台（院內）的官方做法「自己有伺服器的系統改寫上醫智匯」：做好、要在伺服器上跑的系統（Laravel、Django、Express、PHP、有伺服器的 ChatGPT Sites，有自己的資料庫與帳號密碼）要放上醫智匯時用：平台不跑伺服器，要改寫成網頁＋平台的資料服務與登入；先盤點、講清楚取捨，從縮小版做起。只用在醫智匯的工具。"
---

# 自己有伺服器的系統改寫上醫智匯（官方做法 `backend-rewrite`）

全文在平台上，**每次用之前讀平台目前發佈的版本**（這裡不放副本：新版什麼時候給 AI 助手看，是平台管理員發佈時決定的）。
**有 `wanfangai_` 開頭的平台工具時，用 `wanfangai_read_skill`（name: `backend-rewrite`）讀**，不要用下面的指令（有些電腦的沙箱不讓它連網路）；沒有平台工具才用：

```
node "<這個資料夾>/scripts/read.cjs" skill backend-rewrite
```

這個指令要連網路，**直接用要求提高權限的方式執行**（Codex：`sandbox_permissions: "require_escalated"`；Claude Code：有開沙箱就用 `dangerouslyDisableSandbox: true`，沒開就照常執行），不要先在一般沙箱跑——Codex 的沙箱預設不能上網，會回 DNS、ENOTFOUND 這類錯誤，那**不是平台壞了，也不是要重新驗證**。
跟使用者說「如果畫面跳出詢問，請按允許，這個指令只讀平台上公開的做法；沒有跳出就不用做什麼」。

`<這個資料夾>` 是這份 SKILL.md 所在的資料夾（完整路徑去掉 `SKILL.md`；Windows 也用 `/`），長得像 `~/.codex/plugins/cache/wanfangai/wanfangai/<版本>/skills/<skill 名稱>`（Codex）或 `~/.claude/plugins/cache/wanfangai/wanfangai/<版本>/skills/<skill 名稱>`（Claude Code）——**照這份 SKILL.md 實際的路徑填，不要自己拼**。每一份醫智匯 skill 的 `scripts/read.cjs` 都一樣，這份的找不到就用 `wanfangai-connect` 那份的（2026-10-01 第 171 項）。
輸出的最後一行是「（skill backend-rewrite 全文到此結束）」，沒看到就單獨再讀一次，不要憑記憶補。
讀到的內容照做；平台契約（`wanfangai-connect` 帶你讀）與這份衝突時，以契約為準。

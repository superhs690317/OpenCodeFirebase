# OpenCodeFirebase

這個 repo 記錄在 Windows + OpenCode 環境下，將 Firebase Cloud Firestore 接進 OpenCode 並完成 MCP CRUD 驗證的完整流程。

內容包含：

- Firebase 專案與 Firestore 建置步驟
- Firestore 規則檔與本機設定檔
- OpenCode MCP 設定方式（`opencode.json` + Firebase MCP）
- OpenCode Skill 設定（`.opencode/skills/firebase/SKILL.md`）
- 實際驗證流程與踩坑紀錄

## 驗證結果

已完成並確認成功：

- Firebase CLI 可登入並列出專案（`engineering-4c95b`）
- Firestore Database 存在（STANDARD / FIRESTORE_NATIVE / asia-east1）
- Firestore 規則可成功部署
- OpenCode 可透過 MCP 對 Firestore 做 CRUD

## 工作區檔案

- `firestore.rules` — Firestore 安全規則
- `firebase.json` — Firebase 本機設定
- `.firebaserc` — 預設 Firebase 專案 ID
- `opencode.json` — OpenCode 子專案設定（指向 `AGENTS.md`）
- `AGENTS.md` — OpenCode Firebase 操作指引
- `setup-log-2026-06-02.md` — 本次從安裝到驗證的完整執行紀錄

## 環境

- OS: Windows
- Shell: PowerShell
- OpenCode: CLI mode
- Node.js: `v25.9.0`
- npx: `11.12.1`
- Firebase Project: `engineering-4c95b`（Display Name: Engineering）

## 快速重做

1. 準備 Node.js 與 `npx.cmd`
2. 建立 Firebase 專案與 Firestore Database
3. 在專案資料夾放入：
   - `firestore.rules`
   - `firebase.json`
   - `.firebaserc`
   - `opencode.json` + `AGENTS.md`（或直接 clone 這個 repo）
4. 部署規則：
   ```powershell
   npx.cmd -y firebase-tools@latest deploy --only firestore:rules
   ```
5. 在根目錄 `opencode.json` 加入 Firebase MCP 設定：
   ```json
   "firebase": {
     "type": "local",
     "command": ["npx.cmd", "-y", "firebase-tools@latest", "mcp"],
     "enabled": true,
     "timeout": 120000
   }
   ```
6. 重新載入 OpenCode 設定
7. 執行 Firebase MCP CRUD 驗證

## 注意事項

- Windows 上建議用 `npx.cmd`，不要直接用 `npx`
- `npx firebase-tools` 在有 sandbox 限制的環境可能撞到 npm cache 權限問題（`EPERM`）
- MCP 設定變更後需重新載入 OpenCode 設定（或重啟）才能生效
- 若只是驗證 Firestore 可用，優先走 MCP 的 `add/get/delete`
- `firestore_query_collection` 在某些情況可能出現 `read_time cannot be in the future`
- 不要將 Firebase Admin SDK 憑證提交到公開 repo

## 相關連結

- [Firebase Console](https://console.firebase.google.com/)
- [Firebase MCP Server 文件](https://firebase.google.com/docs/ai-assistance/mcp-server)
- [OpenCode 官方文件](https://opencode.ai)

## Firebase 專案操作指引

### 專案資訊

- Firebase 專案 ID：`engineering-4c95b`
- 顯示名稱：Engineering
- Firestore Database：`(default)` — STANDARD 版 / FIRESTORE_NATIVE
- 資料庫位置：依主控台設定（建議 `asia-east1` 或 `asia-northeast1`）
- 既有集合：`wordcloud_words`

### MCP 設定

Firebase MCP 需透過 `npx.cmd` 以 local 方式啟動：

```json
{
  "mcp": {
    "firebase": {
      "type": "local",
      "command": ["npx.cmd", "-y", "firebase-tools@latest", "mcp"],
      "enabled": true,
      "timeout": 120000
    }
  }
}
```

> Windows 環境必須用 `npx.cmd` 而非 `npx`，避免 PowerShell 執行原則擋到 `npx.ps1`。

### 常用 Firestore CRUD 操作

| 操作 | MCP 工具 | 說明 |
|------|----------|------|
| 新增文件 | `firestore_add_document` | 在指定集合新增文件 |
| 讀取文件 | `firestore_get_document` | 依路徑讀取單一文件 |
| 列出文件 | `firestore_list_documents` | 列出集合內所有文件 |
| 查詢集合 | `firestore_query_collection` | 條件查詢（注意時間參數問題） |
| 刪除文件 | `firestore_delete_document` | 依路徑刪除文件 |
| 更新文件 | `firestore_update_document` | 更新現有文件欄位 |

### Firestore 規則管理

- 規則檔：`firestore.rules`
- 部署指令：
  ```powershell
  npx.cmd -y firebase-tools@latest deploy --only firestore:rules
  ```
- 新增集合權限範例：在 `firestore.rules` 加入
  ```
  match /new_collection/{document} {
    allow read, write: if true;
  }
  ```

### 環境檢查

- Node.js：`v25.9.0`
- npx：`11.12.1`
- Firebase CLI：透過 `npx.cmd -y firebase-tools@latest` 執行

### 注意事項

1. 所有 Firebase CLI 操作在 Windows 上使用 `npx.cmd` 而非 `npx`
2. 在有 sandbox 限制的環境執行 `firebase-tools` 時，須注意 npm cache 權限問題（`EPERM`），必要時以系統管理員身分執行
3. MCP 設定變更後需重新載入 OpenCode 設定（或重啟）才能生效
4. `firestore_query_collection` 可能出現 `read_time cannot be in the future` 錯誤，驗證連通性時優先使用 `add` / `get` / `delete`
5. 不要將 Firebase Admin SDK 憑證提交到公開 repo
6. 建立 Firestore 文件時勿使用 `/` 結尾的集合路徑

### 參考資源

- [Firebase Console](https://console.firebase.google.com/)
- [Firebase MCP Server 文件](https://firebase.google.com/docs/ai-assistance/mcp-server)

# 工廠客戶拜訪管理系統

Render Web Service 部署用 Node.js 專案。

## 善水報告功能

已整合同站入口：

```text
/shanshui/
```

相關 API：

```text
/api/shanshui/health
/api/shanshui/config
/api/shanshui/report
/api/shanshui/extension
/api/shanshui/chat
/api/shanshui/validate
```

預設為 `mock` 模式。若要改接真實 Gemini：

```text
SHANSHUI_PROVIDER_MODE=live
GEMINI_API_KEY=...
GEMINI_MODEL=gemini-2.5-flash
```

## Render 設定

Build Command:

```text
npm install
```

Start Command:

```text
npm start
```

Environment Variables:

```text
DATA_DIR=/opt/render/project/src/data
GOOGLE_SHEET_WRITE_URL=Apps Script Web App URL
GOOGLE_SHEET_WRITE_SECRET=<your-secret>
```

若尚未部署 Apps Script，可先只設定 `DATA_DIR`。

## 首次建立管理員

全新資料庫若需建立管理員，請在首次啟動前將 `INITIAL_ADMIN_PASSWORD` 設為由
`openssl rand -hex 32` 產生的 64 字元十六進位值。首次啟動會建立 `admin`
帳號，並只儲存密碼雜湊。確認能登入後，請移除該環境變數。已有資料庫或從遠端
還原備份時，系統會保留原有帳號。

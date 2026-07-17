# 日本留學生活指南 / Japan Study & Life Guide

這是一個學生小組製作的多語言靜態網站，提供日本留學前準備、抵達後手續、日本生活、畢業與就職的基本資訊。

## 支援語言

- 繁體中文
- 簡體中文
- 日本語
- English

語言選擇會保存在瀏覽器中，下次開啟仍會使用上次的語言。

## 主要頁面

- `index.html`：首頁與四階段導覽
- `preparation.html`：留學前準備
- `arrival.html`：抵達日本後的手續
- `life.html`：日本生活指南
- `career.html`：畢業與就職
- `checklist.html`：可儲存進度的留學準備清單
- `sources.html`：官方資料來源
- `team.html`：小組成員

## 使用技術

- HTML5
- CSS3
- JavaScript
- `localStorage`：保存語言與 Checklist 勾選狀態

本專案沒有資料庫、登入系統、後端伺服器或外部框架，也沒有使用 CDN，因此下載後可以離線瀏覽。

## 在電腦上開啟

### 最簡單方式

1. 解壓縮專案。
2. 雙擊 `index.html`。
3. 使用 Chrome、Edge、Firefox 或 Safari 開啟。

### 使用本機伺服器（推薦開發時使用）

電腦有 Python 時，在專案資料夾執行：

```bash
python -m http.server 8000
```

瀏覽器開啟：

```text
http://localhost:8000
```

## GitHub Pages 部署

本專案已包含 `.github/workflows/pages.yml`。部署步驟：

1. 在 GitHub 建立新的 repository。
2. 將本專案所有檔案上傳到 repository 根目錄。
3. 打開 repository 的 **Settings → Pages**。
4. 在 **Build and deployment** 的 Source 選擇 **GitHub Actions**。
5. 推送檔案後，GitHub Actions 會自動部署。
6. 完成後，Pages 頁面會顯示公開網址。

若 repository 是公開專案，網址通常類似：

```text
https://帳號名稱.github.io/repository名稱/
```

## 修改文字

主要內容位於：

```text
js/content.js
```

四種語言分別以：

- `zh-Hant`
- `zh-Hans`
- `ja`
- `en`

作為語言代碼。

## 小組成員

- M26W0082 蔡璨宇
- M26W0383 周航宇
- M26W0280 劉玉文
- M26W0303 楊永茂
- M26W0070 甄培亨
- M26W0150 潘尚奕

## 注意事項

本網站為學生作品，內容僅供一般學習與資訊整理使用。簽證、在留資格、打工、醫療、保險與行政手續可能依個人情況或制度更新而不同，請以日本政府、學校與所在地自治體的最新公告為準。

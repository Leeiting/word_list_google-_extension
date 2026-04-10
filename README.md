# 英文單字卡 Chrome Extension

一個 Chrome 擴充功能，讓你在任意網頁上框選英文文字，透過 Gemini AI 自動翻譯並儲存為單字卡。

## 功能

- **框選翻譯**：拖曳滑鼠框選網頁上的英文文字，自動呼叫 Gemini AI 取得：
  - 中文翻譯
  - 詞性
  - 英文例句
  - 例句中文翻譯
- **單字卡列表**：所有儲存的單字以卡片形式展示，儲存於瀏覽器本地（不需帳號）
- **置頂功能**：重要單字可置頂顯示
- **搜尋過濾**：在列表頁即時搜尋單字或翻譯
- **快捷鍵支援**：透過 `Alt+Shift+W` 快速啟動框選模式
- **右鍵選單**：在任何頁面右鍵 → 選取英文單字

## 安裝

1. 下載或 clone 此 repo
2. 開啟 Chrome，前往 `chrome://extensions/`
3. 右上角開啟「**開發人員模式**」
4. 點擊「**載入未封裝擴充功能**」
5. 選取 `word-extension/` 資料夾

## 設定

1. 點擊瀏覽器工具列的擴充功能圖示（📚）
2. 在「Gemini API Key」欄位輸入你的 API Key
3. 點「儲存」

> 取得免費 Gemini API Key：[Google AI Studio](https://aistudio.google.com/app/apikey)

## 設定快捷鍵

前往 `chrome://extensions/shortcuts`，找到「英文單字卡」→ 設定快捷鍵（預設建議 `Alt+Shift+W`）

## 使用方式

| 操作 | 說明 |
|------|------|
| `Alt+Shift+W` | 啟動框選模式 |
| 右鍵 → 選取英文單字 | 啟動框選模式 |
| 拖曳滑鼠 | 框選文字範圍 |
| `ESC` | 取消框選 |
| 點擴充功能圖示 | 開啟 Popup，可進入單字列表 |

## 檔案結構

```
word-extension/
├── manifest.json       # MV3 設定檔
├── background.js       # Service Worker（Gemini API、右鍵選單、快捷鍵）
├── content.js          # 框選邏輯、翻譯 Popup、儲存
├── content.css         # Overlay、Popup、Toast 樣式
├── popup/              # 擴充功能彈出面板
│   ├── popup.html
│   ├── popup.js
│   └── popup.css
├── wordlist/           # 單字列表頁面
│   ├── wordlist.html
│   ├── wordlist.js
│   └── wordlist.css
└── icons/              # 16 / 48 / 128px 圖示
```

## 技術

- Chrome Extension Manifest V3
- Vanilla JavaScript（無框架）
- Gemini API（`gemini-2.5-flash`）
- `chrome.storage.local` 本地儲存

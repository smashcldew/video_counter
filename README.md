# video-counter 短影片計數器

繁體中文 | [English](README.en.md)

目前版本：**v0.2.0**

桌機瀏覽器擴充功能，統計你每天看了幾支 YouTube Shorts、YouTube 影片和 Instagram Reels，以及花了多少時間。

> 好玩用的，不是什麼實用工具。

## 功能

- 分開統計 YouTube Shorts、YouTube 影片和 Instagram Reels
- 記錄實際觀看時間：只有影片正在播放、而且你正在看那個分頁時才計算，所以 2 倍速不會多算，暫停也不會算
- 彈出視窗顯示今天的總數、各平台明細和 7 天堆疊圖。有資料的平台才會出現
- 資料只存在你的瀏覽器裡（`chrome.storage.local`），不會傳到任何地方
- 支援繁體中文和英文介面，跟隨瀏覽器語言

## 支援範圍

| 平台 | 計算的內容 | 網址 |
|---|---|---|
| YouTube | Shorts | `/shorts/<id>` |
| YouTube | 影片 | `/watch?v=<id>` |
| Instagram | 只有 Reels | `/reels/`、`/reels/<code>/`、`/reel/<code>/` |

Instagram 首頁不計算：那裡的影片會自動播放，網址又不會變，沒有可靠的方法判斷。

## 安裝

僅支援桌機瀏覽器。Chrome、Edge、Brave、Opera、Vivaldi 使用同一份檔案，Firefox 也可以用。

### Chrome / Edge / Brave（Chromium）

1. 下載或 clone 這個 repo
2. 打開 `chrome://extensions`（Edge 是 `edge://extensions`），開啟「開發人員模式」
3. 按「載入未封裝項目」，選擇 repo 資料夾

Chrome 可能會警告不認得 `browser_specific_settings`，這個設定只給 Firefox 使用，不影響功能。

### Firefox

1. 打開 `about:debugging#/runtime/this-firefox`
2. 按「載入暫用附加元件」，選擇 `manifest.json`（Firefox 重新啟動後會移除）
3. 如果沒有在計數，打開 `about:addons`，選擇 Video Counter，在「權限」裡允許存取 `www.youtube.com` 和 `www.instagram.com`

### 從 0.1 更新

重新載入擴充功能就好。0.1 的資料（只有 YouTube）會自動轉換，不會遺失。已經打開的頁面要重新整理，才會載入新的程式。

## 運作方式

- 在支援的網站上，瀏覽器會載入 `shared.js`、`platforms/` 裡該網站的轉接器，以及 `core.js`。
- 轉接器只回答一個問題：「這是什麼頁面？」不能計算的頁面回傳空值，其他則回傳影片種類和用來識別的代號。
- 其餘由 `core.js` 處理。它每秒詢問轉接器一次，並檢查有沒有 `<video>` 正在播放。出現新的代號就算一支影片。離開影片頁再回來會重新計算，單純重新整理則不會。
- 數字先暫存在記憶體，每 10 秒，以及分頁隱藏或關閉時寫入。
- `popup.html` 和 `popup.js` 讀取資料並畫出圖表。

每天一筆紀錄，以 `<平台>:<種類>` 區分：

```json
{
  "2026-10-28": {
    "youtube:shorts": { "count": 47, "seconds": 2280 },
    "youtube:videos": { "count": 6, "seconds": 4320 },
    "instagram:reels": { "count": 30, "seconds": 1500 }
  }
}
```

## 新增平台

1. 建立 `platforms/<網站>.js`，設定 `globalThis.VC_PLATFORM = { id, getCurrent(url, ctx) }`，可以參考 `platforms/youtube.js`。`getCurrent` 回傳 `null` 或 `{ type, key }`。
2. 在 `manifest.json` 新增 `content_scripts` 和網站權限，依序載入 `shared.js`、你的轉接器和 `core.js`。
3. 在 `shared.js` 的 `TYPES` 加上種類，在 `popup.css` 加上顏色 `--c-<平台>-<種類>`，並在兩個 `_locales` 檔案加上文字 `type_<平台>_<種類>`。

## 專案結構

```
video-counter/
├── manifest.json
├── shared.js            種類、日期工具、資料轉換
├── core.js              計數、計時、儲存
├── platforms/
│   ├── youtube.js
│   └── instagram.js
├── popup.html
├── popup.css
├── popup.js
├── icons/
├── _locales/
│   ├── en/messages.json
│   └── zh_TW/messages.json
├── LICENSE
├── README.md
└── README.en.md
```

## 已知限制

- 只支援 `www.youtube.com` 和 `www.instagram.com`，不包含 `music.youtube.com`、嵌入播放器和手機。
- 廣告和影片使用同一個播放器，所以廣告時間也會算進去。
- 影片頁上滑鼠停留的預覽播放，可能會多算幾秒。
- Instagram 經常改版。如果捲動 Reels 時網址一直停在 `/reels/`，會改用正在播放的 `<video>` 來區分，每次的第一支可能會重複計算。
- 網站如果改了網址格式，就要更新對應轉接器的 `getCurrent()`。

## 隱私

只使用 `storage` 權限，也只在 `www.youtube.com` 和 `www.instagram.com` 執行。不會連線到其他地方，也不追蹤。按彈出視窗裡的「清除資料」可以刪除全部紀錄。

## 授權

MIT

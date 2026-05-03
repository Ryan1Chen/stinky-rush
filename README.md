# 🦔 刺刺向前衝！Stinky's Dash

> 以可愛小刺蝟「刺刺」為主角的橫向闖關解謎 PWA 遊戲  
> A side-scrolling platformer puzzle PWA starring the adorable hedgehog **Stinky**!

![Platform](https://img.shields.io/badge/Platform-PWA-blueviolet?logo=pwa)
![Language](https://img.shields.io/badge/語言-中英雙語-orange)
![Levels](https://img.shields.io/badge/關卡-10_Levels-green)
![License](https://img.shields.io/badge/License-MIT-blue)

---

## 📖 遊戲介紹

刺刺被困在各種神秘場景中！玩家需要控制刺刺左右跑動、跳躍，找到隱藏的挑戰旗幟，通過各種益智關卡解鎖出口，最終帶領刺刺衝出迷境！

每關包含**橫向跑跳**和**益智挑戰**兩個階段，共 10 個風格各異的關卡，從神秘森林到終極冒險，越玩越燒腦！

---

## 🎮 操作方式

| 動作 | 手機按鈕 | 鍵盤 |
|------|----------|------|
| 向左移動 | ◀ 按鈕 | `←` 方向鍵 |
| 向右移動 | ▶ 按鈕 | `→` 方向鍵 |
| 跳躍 | 🦔 JUMP 按鈕 | `空白鍵` / `↑` |

---

## 🗺️ 關卡列表

| # | 關卡名稱 | 主題 | 挑戰類型 |
|---|----------|------|----------|
| 1 | 神秘森林 Mystic Forest | 🌲 森林 | 英文填空 + 找寶貝 |
| 2 | 星空草原 Starry Meadow | 🌙 夜空 | 成語挑戰 + 英文填空 |
| 3 | 海邊沙灘 Sandy Beach | 🐚 海灘 | 找寶貝 + 英文填空 |
| 4 | 古代神廟 Ancient Temple | 🏺 神廟 | 成語挑戰 + 找寶貝 |
| 5 | 魔法城堡 Magic Castle | 🏰 城堡 | 五子棋 + 英文填空 |
| 6 | 冰雪王國 Ice Kingdom | ❄️ 冰雪 | 英文填空 + 成語挑戰 |
| 7 | 蘑菇迷宮 Mushroom Maze | 🍄 迷宮 | 找寶貝 + 成語挑戰 |
| 8 | 海底世界 Under the Sea | 🐙 海底 | 英文填空 + 五子棋 |
| 9 | 火山島 Volcano Island | 🌋 火山 | 成語挑戰 + 找寶貝 |
| 10 | 終極冒險 Ultimate Quest | 🏆 終極 | 成語 + 找寶貝 + 五子棋 |

---

## 🧩 四種過關挑戰

### 📝 英文填空（小學三年級程度）
點選正確的英文單字，填入句子中的空格。  
例：`I ___ to school every day.` → 選 **go**

### 📖 國文成語填空
補完四字成語中缺少的漢字。  
例：`一石二＿` → 選 **鳥**（一石二鳥）

### 🔍 找寶貝（場景裝飾點選）
在多個隨機排列的物品中，點選出符合條件的正確物品。  
例：「找出所有食物！」→ 點選 🍕🍦🍎

### ♟️ 五子棋對弈
與 AI 下一盤五子棋，先連成 5 子者勝！AI 具備進攻與防守策略。

---

## 🎯 遊戲機制

- ❤️ **三條命**：答錯跳過挑戰或掉入坑中會扣命
- 💡 **提示系統**：每關 2 次提示機會，顯示正確答案方向
- 🚩 **挑戰觸發**：跑到旗幟位置自動觸發益智關卡
- 🚪 **解鎖出口**：通過所有挑戰後，大門發光開啟
- 💾 **進度存檔**：使用 `localStorage` 自動儲存通關進度

---

## 📁 專案結構

```
stinky-rush/
├── index.html              # 遊戲主體（含所有邏輯、畫面、挑戰系統）
├── manifest.json           # PWA Web App Manifest
├── sw.js                   # Service Worker（離線快取）
├── favicon.ico             # 多尺寸圖示（16/32/48/64/128/256px）
├── README.md               # 本文件
└── icons/
    ├── icon-72x72.png      # Android Chrome
    ├── icon-96x96.png
    ├── icon-128x128.png
    ├── icon-144x144.png    # Windows MS Tile
    ├── icon-152x152.png    # iOS Safari
    ├── icon-192x192.png    # Android 主畫面（必備）
    ├── icon-384x384.png
    ├── icon-512x512.png    # PWA 安裝畫面（必備）
    ├── maskable-192x192.png  # Android Adaptive Icon
    └── maskable-512x512.png  # Android Adaptive Icon（大）
```

---

## ✅ PWA 規範合規清單

| 項目 | 狀態 | 說明 |
|------|------|------|
| Web App Manifest | ✅ | 含 name / short_name / icons / display / start_url |
| Service Worker | ✅ | Cache-first 策略，支援完整離線遊玩 |
| HTTPS 部署 | ✅ | 需部署於 HTTPS 環境（見部署說明）|
| Icon 192×192 | ✅ | PNG 格式，any purpose |
| Icon 512×512 | ✅ | PNG 格式，any purpose |
| Maskable Icon | ✅ | 192 + 512，safe zone 符合規範 |
| apple-touch-icon | ✅ | 152 + 192 兩種尺寸 |
| favicon.ico | ✅ | 含 16/32/48/64/128/256 六種尺寸 |
| theme-color meta | ✅ | `#2d1b69` |
| viewport meta | ✅ | width=device-width, initial-scale=1 |
| manifest scope | ✅ | `"./"` |
| manifest screenshots | ✅ | form_factor: narrow |
| 離線可用 | ✅ | SW 快取所有核心資源 |

---

## 🚀 部署方式

### 方法一：GitHub Pages（免費）

```bash
# 1. 初始化 Git 並推送
git init
git add .
git commit -m "🦔 刺刺向前衝 v2.0"
git branch -M main
git remote add origin https://github.com/你的帳號/stinky-rush.git
git push -u origin main

# 2. 到 GitHub → Settings → Pages → Source 選 main branch
# 3. 約 1 分鐘後可存取 https://你的帳號.github.io/stinky-rush/
```

### 方法二：Netlify（拖曳即部署）

1. 前往 [netlify.com](https://netlify.com) 登入
2. 將 `stinky-rush/` 資料夾直接拖曳到 Deploy 區域
3. 自動產生 HTTPS 網址，完成！

### 方法三：Vercel

```bash
npm install -g vercel
cd stinky-rush
vercel --prod
```

### 方法四：本機測試

> ⚠️ Service Worker 需要 HTTPS 或 localhost，直接開啟 HTML 檔案無法啟用 PWA 功能。

```bash
# 使用 Python 快速起伺服器
cd stinky-rush
python3 -m http.server 8080
# 開啟 http://localhost:8080
```

---

## 📱 安裝為手機 App

部署後用手機瀏覽器開啟網址：

- **Android Chrome**：點選網址列右側「⋮」→「新增至主畫面」
- **iOS Safari**：點選底部「分享」→「加入主畫面」

安裝後即可像原生 App 一樣在主畫面啟動，**完全離線可玩**！

---

## 🛠️ 技術規格

| 項目 | 內容 |
|------|------|
| 框架 | 純 Vanilla JS + HTML5 Canvas |
| 物理引擎 | 自製輕量 2D 物理（重力 / 跳躍 / 平台碰撞）|
| 存檔 | localStorage |
| 離線 | Service Worker + Cache API |
| 字型 | Google Fonts（Nunito + Noto Sans TC）|
| 圖示 | Python Pillow 程式生成 |
| 授權 | MIT |

---

## 🔧 自訂擴充

### 新增關卡
在 `index.html` 的 `LEVELS` 陣列中新增一筆：

```js
{
  id: 11,
  title: '你的關卡名',
  titleEn: 'Your Level',
  bg: 'forest',          // 背景主題
  platforms: [[0,11,4],[4,9,2], ...],  // [起始格, 列, 寬度]
  decos: ['🌲','🌸'],    // 場景裝飾
  challengeIds: ['fb1', 'id1'],        // 挑戰 ID
  door: 16               // 出口位置（格數）
}
```

### 新增挑戰題目
在 `CHALLENGE_POOL` 陣列中新增，支援四種 type：
`fill_blank` / `idiom` / `deco_click` / `gomoku`

---

## 📝 更新日誌

### v2.0（目前版本）
- 🆕 改名為「刺刺向前衝」
- 🎮 加入橫向跑跳平台物理引擎
- 🧩 新增四種益智挑戰：英文填空、成語、找寶貝、五子棋
- 🎨 全新深紫色太空風 UI
- 📱 完整 PWA 規範（Manifest / SW / Icons）
- 🖼️ Python Pillow 生成各尺寸 icon + maskable icon + favicon.ico

### v1.0
- 🎮 初版「刺刺大冒險」
- 10 關純對話解謎
- 基礎 PWA 架構

---

## 👤 作者

製作：刺刺的主人 🦔  
遊戲角色：**刺刺**（刺蝟，超可愛，超勇敢）

---

*🦔 刺刺向前衝！Go Stinky Go！*

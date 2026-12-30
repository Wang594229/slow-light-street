# 光速慢下來 — 一條光走得比人還慢的街

一個單頁、純前端、零外部依賴的 3D 互動網頁體驗。  
深夜街道裡，光速被調成 **每秒 5 公尺（散步速度）**。

## 你可以玩什麼

1. **按開關（開燈／關燈）**  
   打開頁面是全黑的深夜街道。按一下開關，燈光不會瞬間亮起，而是像潮水一樣從燈泡一公尺一公尺漫過整條街，路旁長椅、柱子、窗框的影子會隨著光波延遲刻畫出來；關燈後，屋內房間因光線來回反射，要過好幾秒才會真正暗下來。連按開關還能送出一波又一波的光環。
2. **拖動光速滑桿**  
   從 **5 公尺/秒（散步速度）** 一路調到 **30 萬公里/秒（真實光速）**，在同一個街道場景裡直觀對比超現實與日常世界。
3. **聽見聲音比光快**  
   遠處庭院的狗會不定時叫兩聲並觸發感應門燈。在慢光速下，你會先聽見狗叫聲，等了好幾秒才看見遠處門燈亮起；把光速拉到超過音速（343 公尺/秒）後，眼睛與耳朵的順序就會反轉回日常世界。
4. **丟發光球**  
   按下「丟發光球」，朝深夜街道拋出一顆發光球，看它在慢光速下拖出一條長長的金色光尾，地面光暈與影子緊追在球體後方。
5. **輕滑畫面**  
   在街道畫面上拖曳手指或滑鼠，可以微幅轉動視角觀察街道與室內房間。

## 檔案內容

- `index.html`：完整單一 HTML 檔（已內嵌精簡版 Three.js、自訂 GLSL Shader 與 Web Audio 程式化音效，不需外部網路或伺服器，雙擊即可打開）。
- `README.md`：本說明與部署指南。

## 如何部署到 GitHub Pages

### 方法一：直接透過網頁上傳（最簡單，不需指令）

1. 登入 [GitHub](https://github.com)，點右上角 `+` → **New repository**。
2. 輸入專案名稱（例如 `slow-light-street`），選擇 **Public**，點 **Create repository**。
3. 在新專案頁面點 **uploading an existing file**，把解壓縮後的 `index.html` 拖進來，點 **Commit changes**。
4. 進入專案上方的 **Settings** → 左側選單 **Pages**。
5. 在 **Build and deployment** → **Branch** 選擇 `main`、資料夾選 `/ (root)`，按 **Save**。
6. 等待約 1～2 分鐘，頁面上方就會出現你的專屬網址：`https://<你的帳號>.github.io/<專案名稱>/`。

### 方法二：使用 Git 指令部署

```bash
git init
git add index.html README.md
git commit -m "Deploy slow-light street"
git branch -M main
git remote add origin https://github.com/<你的帳號>/<專案名稱>.git
git push -u origin main
```

接著在 GitHub 專案的 **Settings → Pages** 將 Branch 設為 `main` / `(root)` 並儲存即可。

### 本機直接預覽

不需啟動伺服器，直接用瀏覽器打開 `index.html` 就能體驗完整互動與音效。

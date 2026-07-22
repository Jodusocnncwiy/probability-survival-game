# 🏪 Jodus 超商店長機率生存戰 (Manager's Probability Survival Game)

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![Vue.js](https://img.shields.io/badge/Vue.js-35495E?style=for-the-badge&logo=vue.js&logoColor=4FC08D)
![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)

這是一款專為**大學管理學院學生（如企管、資管系）**設計的互動式統計學教材。
將生硬的「機率分配」數學公式，轉化為超商營運中真實面臨的「備貨、排班、防損」等商業決策。透過新粗野主義 (Neo-Brutalism) 的潮流視覺與遊戲化機制，讓學生從「模擬虧損」的痛感中，深刻體悟統計學的實務價值。

👉 **[點此遊玩線上版 ([(https://jodusocnncwiy.github.io/probability-survival-game/)](#)**

## ✨ 核心特色 (Features)

*   🎮 **遊戲化經營模擬：** 拋棄枯燥的計算題，玩家必須在連續 7 天的隨機事件中，做出正確決策來維持店長生命值 (HP) 與營運資金。
*   📊 **涵蓋 6 大經典機率分配：** 
    *   `二項分配 (Binomial)`：尖峰時段咖啡機產能決策
    *   `超幾何分配 (Hypergeometric)`：團購便當過期食安危機
    *   `Poisson 分配`：大夜班奧客與保全成本控管
    *   `常態分配 (Normal)`：熱門商品庫存與報廢抉擇
    *   `幾何分配 (Geometric)`：物流找件與人力停損點
    *   `均勻分配 (Uniform)`：物流車夜配守候加班費
*   🎲 **真實 RNG 隨機結算：** 系統根據使用者設定的決策值，以真實的機率引擎進行「擲骰子」模擬，展現「極端風險 (Tail Risk)」的破壞力。
*   🤖 **AI 督導毒舌點評：** 根據玩家的決策偏誤（如：過度保守流失業績、過度防禦浪費成本），給予一針見血的實務管理點評。
*   🖨️ **專屬經營成績單：** 遊戲結束後自動生成具名的財務歷史紀錄表，支援一鍵列印成 PDF，方便作為課堂作業繳交。

## 🛠️ 技術架構 (Tech Stack)

本專案採用 **Zero-build (零建置)** 架構，無須安裝 npm 或 Webpack，開箱即用，極度適合教學展示與輕量部署。
*   **核心框架：** Vue 3 (Composition API / via CDN)
*   **UI 樣式：** Tailwind CSS (via CDN)
*   **圖示庫：** Lucide Icons
*   **視覺風格：** 新粗野主義 (Neo-Brutalism)
*   **檔案結構：** All-in-One 單一 `index.html` 檔案

## 🚀 如何運行 (How to Run)

1. 將本專案 Clone 到本地端或直接下載壓縮檔。
2. 直接點擊開啟 `index.html`，即可在任何現代瀏覽器（Chrome, Edge, Safari, Firefox）中流暢運行。
3. 部署推薦：直接開啟 GitHub 倉庫的 **GitHub Pages** 功能，將根目錄設為發布來源，即可獲得免費的線上遊玩網址！

## 💡 教學應用建議 (For Educators)

建議在課堂上講解完基礎機率模型後，讓學生進行此模擬遊戲。
**觀察重點：**
1.  學生是否能正確辨識文字情境對應的機率模型？
2.  學生在面對 Poisson 分配時，是否會因為害怕鉅額罰款而產生「過度防禦」的資源浪費？
3.  學生在操作常態分配時，如何拿捏「缺貨成本」與「持有(報廢)成本」的黃金交叉點？

---
*Designed for hands-on learning in Management Statistics.*

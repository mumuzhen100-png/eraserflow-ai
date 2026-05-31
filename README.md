# EraserFlow AI 🌊
### 影片與圖片浮水印/浮標無痕消除器 (Pure Client-Side Inpainting Tool)

[![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-Active-emerald?style=flat-square&logo=github)](https://mumuzhen100-png.github.io/eraserflow-ai/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square)](LICENSE)
[![Privacy](https://img.shields.io/badge/Privacy-100%25%20Local-indigo?style=flat-square)](https://mumuzhen100-png.github.io/eraserflow-ai/)

一個基於瀏覽器端運算的**無痕去浮水印大師**。採用邊緣自適應像素重建與雙邊引導紋理合成技術，完全在本地瀏覽器運行，無需上傳任何檔案至雲端，100% 保護您的隱私安全。

👉 **線上即刻使用：[https://mumuzhen100-png.github.io/eraserflow-ai/](https://mumuzhen100-png.github.io/eraserflow-ai/)**

---

## ✨ 核心特色

- 🔒 **100% 本地安全隱私**：所有圖片與影片的 AI 擦除與影格重建皆在您的瀏覽器端完成，不會將任何檔案上傳至任何伺服器。
- 🖼️ **圖片去浮水印**：支援 PNG, JPG, WEBP 等格式，智慧擦除文字、浮水印、路人或雜物。
- 🎬 **影片去浮水印**：支援 MP4, WEBM 格式，採用高效逐影格處理技術，無痕消除影片浮標，並完美保留**原始影片音軌**。
- 🖌️ **神奇畫筆與矩形框選**：提供自由畫筆與快速矩形工具，可精確或快速標記需要擦除的區域。
- 🎛️ **自訂融合度參數**：可自由調整畫筆大小與邊緣融合圈數（Bilateral Range），獲得最完美的修復過渡邊緣。
- ⚡ **即時載入範例**：提供一鍵載入測試範例功能，無需自備檔案即可體驗去浮水印效果。

---

## 🛠️ 技術架構

- **前端框架**：Tailwind CSS (響應式深色質感設計)
- **圖示庫**：FontAwesome Icons
- **運算核心**：
  - HTML5 Canvas & 2D Context (willReadFrequently 性能最佳化)
  - Web Audio API (安全容錯的音軌擷取與重組機制)
  - MediaRecorder & MediaStream (逐影格串流壓製與音訊混音)
  - 自研局部雙邊引導與微紋理合成無痕 Inpainting 演算法

---

## 🚀 本地開發與運行

如果您想在本地端運行或修改此專案，請按照以下步驟操作：

1. **複製專案**：
   ```bash
   git clone https://github.com/mumuzhen100-png/eraserflow-ai.git
   cd eraserflow-ai
   ```

2. **啟動本機伺服器**：
   因為瀏覽器安全政策（CORS）限制，直接雙擊打開 `index.html` 可能會限制 Canvas 處理影片檔案。請使用以下任一方式啟動本地 Server：

   * **使用 Python** (推薦，無需安裝額外工具)：
     ```bash
     python -m http.server 8000
     ```
   * **使用 Node.js (npx)**：
     ```bash
     npx http-server -p 8000
     ```

3. **開啟瀏覽器**：
   在瀏覽器輸入 `http://localhost:8000` 即可開始使用。

---

## 📄 授權條款

本專案採用 **MIT License** 進行授權。您可以自由使用、修改及散佈。

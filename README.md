# Puti-AI 全景環景工作室（雙引擎專業版）

純瀏覽器端執行的多照片全景拼接與 360° 環景檢視工作站，內建 **OpenCV WASM 背景引擎** 與 **純 JS 輕量備援引擎** 雙架構，照片完全留在本地端處理、不上傳雲端。

線上使用：[Puti-AI 全景環景工作室](https://puti001.github.io/puti-ai-panorama/)

## 核心亮點

- **雙引擎非同步拼接架構**
  - **OpenCV WASM（預設）**：透過 Blob Web Worker 在背景執行 `opencv-stitch.js`，採用 AKAZE 特徵偵測、旋轉／焦距估計、波形校正（Wave Correction）與多頻段融合，拼接過程不卡頓介面，且支援隨時取消。
  - **純 JS 輕量引擎（即時切換備援）**：採用 Harris 角點偵測＋三尺度描述子、全配對最小生成樹（MST）自動排序與略過離群照片、LM 束調整（Bundle Adjustment）、動態規劃接縫尋徑（支援顯示黃色接縫路徑）、曝光補償與多頻段融合。
- **誠實透明的 360° 環景與 GPano XMP 規範**
  - 明確區分頂欄「**一般寬幅全景 / 全周 360° (2:1)**」輸出目標與舞台「**平面展開 / 互動環視 / 小星球**」檢視模式。
  - 涵蓋角度未滿 330° 時自動顯示局部範圍提示，並在互動環視限制轉動邊界以免出現大片黑區；匯出時依實際涵蓋比例誠實計算 `GPano:FullPanoWidthPixels` 等中繼資料（未滿一圈預設不勾選寫入 360° 標記）。
- **工作室級操作體驗與智慧診斷**
  - 支援多圖拖曳上傳（含單張全景圖直接進入 360° 互動環視）、16 張照片／HEIC 格式即時提醒、自動水平拉直、四種投影切換（球面、柱面、麥卡托、平面）、手動姿態微調、8 點裁切框與邊緣自動補齊。
  - 內建診斷分頁：顯示涵蓋角度、鏡頭視角、對齊誤差、成對配對內點數、略過照片原因與老師看得懂的改善建議。
  - 匯出對話框支援 PNG / JPEG / WebP 格式、品質滑桿、GPano XMP 選項、直接下載、複製到剪貼簿與系統分享。

## 專案檔案說明

- `index.html`：主應用程式（工作室介面、純 JS 拼接引擎、WebGL 360° 環景檢視器與 GPano XMP 匯出）
- `opencv-stitch.js`：OpenCV WebAssembly 拼接模組（於背景 Web Worker 載入）

## 授權與致謝

- 本專案程式碼採用 MIT 授權；`opencv-stitch.js` 內含之 OpenCV WebAssembly 元件遵循 Apache 2.0 / 3-clause BSD 授權條款。

---

屏東縣後庄國小黃朝榮老師作品，請尊重著作權 ｜ [更多 Puti-AI 教學工具](https://padlet.com/clongwh/puti_ai_tools) ｜ [追蹤🐑泡咩的家](https://www.facebook.com/paomie.today)

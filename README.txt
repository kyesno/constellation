三合一中西命盤系統 v2.2（純本地離線版）使用說明
================================================

本版本已移除 Tailwind CDN，所有版面樣式均內建於 styles.css。
只需下載以下 3 個開源 JavaScript 套件到 libs/ 資料夾，即可 100% 斷網永久使用。

【快速開始（建議）】
1. 解壓縮整個資料夾到任意位置。
2. 執行一鍵下載腳本：
   - Windows：直接雙擊「download_libs.bat」
   - macOS / Linux：打開終端機，執行 `bash download_libs.sh`
3. 等待顯示「下載完成」後，直接雙擊「index.html」即可使用。

【若終端機無法連線，可手動下載】
用瀏覽器依序打開以下 3 個網址，按 Ctrl+S（Mac 按 Cmd+S）存進本資料夾的 `libs/` 內並維持對應檔名：
1. libs/lunar.min.js
   https://cdn.jsdelivr.net/npm/lunar-javascript@1.6.12/lunar.min.js
2. libs/astronomy.browser.min.js
   https://cdn.jsdelivr.net/npm/astronomy-engine@2.1.19/astronomy.browser.min.js
3. libs/html2canvas.min.js
   https://cdn.jsdelivr.net/npm/html2canvas@1.4.1/dist/html2canvas.min.js

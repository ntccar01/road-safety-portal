# 道路交通安全講習｜數位互動課程入口網站

本專案為道路交通安全講習系列數位互動教材的統一入口網站，方便講師在教室一鍵切換課程、列印學員 A4 防雷口袋卡，也方便學員掃碼複習。

## 🌐 入口網站網址

- **首頁**：[https://ntccar01.github.io/road-safety-portal/](https://ntccar01.github.io/road-safety-portal/)

## 📚 目前已上線課程

1. **UNIT 01｜2025–2026 交通法規新修正速覽（20 分鐘）**
   - 互動教材：[https://ntccar01.github.io/traffic-law-2026/](https://ntccar01.github.io/traffic-law-2026/)
   - A4 防雷口袋卡：[https://ntccar01.github.io/traffic-law-2026/2026_學員防雷口袋卡_A4列印版.html](https://ntccar01.github.io/traffic-law-2026/2026_學員防雷口袋卡_A4列印版.html)
2. **UNIT 02｜交通法令實戰防雷攻略（50 分鐘）**
   - 互動教材：[https://ntccar01.github.io/traffic-regulations-2026/](https://ntccar01.github.io/traffic-regulations-2026/)
   - A4 防雷口袋卡：[https://ntccar01.github.io/traffic-regulations-2026/交通法令_學員防雷口袋卡_A4列印版.html](https://ntccar01.github.io/traffic-regulations-2026/交通法令_學員防雷口袋卡_A4列印版.html)
3. **UNIT 03｜肇事預防與處理實戰攻略（40 分鐘）**
   - 互動教材：[https://ntccar01.github.io/accident-prevention-2026/](https://ntccar01.github.io/accident-prevention-2026/)
   - A4 車禍自保急救卡：[https://ntccar01.github.io/accident-prevention-2026/肇事預防與處理_車禍自保急救卡_A4列印版.html](https://ntccar01.github.io/accident-prevention-2026/肇事預防與處理_車禍自保急救卡_A4列印版.html)
   - 延伸課 C1《了解「以刑逼民」背後的法律邏輯》（15 分鐘）：[https://ntccar01.github.io/accident-prevention-2026/ext-c1/](https://ntccar01.github.io/accident-prevention-2026/ext-c1/)
4. **UNIT 04｜車輛簡易保養與故障自救（30–40 分鐘）**
   - 互動模擬教材：[https://ntccar01.github.io/vehicle-maintenance-2026/](https://ntccar01.github.io/vehicle-maintenance-2026/)
   - A4 行車前檢查＆拋錨自救口袋卡：[https://ntccar01.github.io/vehicle-maintenance-2026/車輛簡易保養_行車前檢查與拋錨自救口袋卡_A4列印版.html](https://ntccar01.github.io/vehicle-maintenance-2026/車輛簡易保養_行車前檢查與拋錨自救口袋卡_A4列印版.html)
5. **UNIT 05｜駕駛道德與防禦駕駛（30–40 分鐘）**
   - 互動教學教材：[https://ntccar01.github.io/driving-ethics-2026/](https://ntccar01.github.io/driving-ethics-2026/)
   - A4 駕駛道德與防禦駕駛安全自保卡：[https://ntccar01.github.io/driving-ethics-2026/駕駛道德_防禦駕駛與安全自保卡_A4列印版.html](https://ntccar01.github.io/driving-ethics-2026/駕駛道德_防禦駕駛與安全自保卡_A4列印版.html)

## 🔧 日後新增課程方式

只需開啟 `index.html`，在 `<script>` 頂部的 `COURSES` 陣列中新增一筆課程物件（或將既有「籌備中」課程的 `status` 改為 `"ready"` 並填入網址），推送到 GitHub 後入口網站即會自動更新卡片與統計數字。

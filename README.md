# 旅手帳 Trip Planner

行動裝置優先的單檔旅遊行程與預算管理工具，部署於 GitHub Pages。

- **線上網址**：https://yuyuyen1111.github.io/trip-planner/

## 主要功能
- 多旅程管理與建立行程後自動產生日期 Tab
- 行程儀表板（合計交通費、當日交通費、交通卡儲值合計）與匯率行內編輯
- 自訂交通卡名稱並連動付款顯示與儲值紀錄
- 每日行程編輯與底部安全刪除、分類購物清單（支援幣別與付款方式）
- JSON 匯出／匯入備份

## 技術與資料儲存
- 單一檔案 `index.html`（HTML、JavaScript、Tailwind CSS）
- 資料儲存在瀏覽器 `localStorage`，無後端資料庫

## 使用與備份提醒
- 更換裝置、瀏覽器或清除網站資料前，請先匯出 JSON 備份，再於目標網址匯入。

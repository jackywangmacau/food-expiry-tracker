🥬 食品保質期管家 | Food Expiry Tracker

一款輕量、免安裝、支援 繁體中文 / English 即時雙語切換 的網頁版食品保質期管理工具。透過直覺的三級到期警示、即時條碼掃描與相機拍照記錄，幫助家庭與個人輕鬆追蹤食材新鮮度、減少食物浪費。

A lightweight, zero-dependency, bilingual (Traditional Chinese / English) web application for tracking food expiration dates. Equipped with three-tier freshness alerts, live barcode scanning, and camera photo capture to help reduce household food waste.

✨ 核心功能 | Key Features

🌐 中英文雙語即時切換 (Bilingual Support)

點擊導覽列語言按鈕即可一鍵切換繁體中文與英文介面，並自動記住語言偏好。

🚦 智能三級到期警示與提醒 (Smart Expiry Alerts)

自動計算剩餘天數並依到期時間置頂排序，區分為 新鮮正常（綠）、即將到期（黃） 與 已經過期（紅）。

支援自訂提前提醒天數（預設 3 天）及 Web Notification API 瀏覽器桌面通知。

📷 條碼掃描與商品自動辨識 (Barcode Scanner & Auto-Lookup)

整合 html5-qrcode 鏡頭即時掃描（亦支援上傳條碼圖片與手動輸入），自動串接 Open Food Facts 資料庫帶入商品名稱與存放分類，並建立本機條碼記憶庫。

📸 相機拍照與圖片壓縮相簿 (Photo Capture & Lightbox)

支援 WebRTC 即時快拍、手機系統相機拍照或相簿上傳，透過 HTML5 Canvas 自動等比例壓縮儲存，並支援點擊縮圖全螢幕檢視（Lightbox）。

💾 本地隱私儲存與 JSON 備份還原 (Privacy-First & Backup)

所有資料完全儲存於瀏覽器 localStorage，無需註冊帳號；支援一鍵匯出 / 匯入 .json 備份檔案，跨裝置遷移更安心。

🚀 快速開始與部署 | Quick Start & Deployment

本專案採用單一檔案架構（Single-File HTML），無需建置工具即可運行：

GitHub Pages 部署（推薦，支援手機 HTTPS 相機與掃碼）

將主程式命名為 index.html 上傳至您的 GitHub 儲存庫。

前往 Settings → Pages，將 Branch 設為 main 並點擊 Save。

用手機瀏覽器開啟生成的 https://<your-username>.github.io/<repo-name>/ 網址，點擊瀏覽器選單的 「加入主畫面」 即可像原生 App 一樣全螢幕使用。

本機執行

直接下載 index.html 並使用現代瀏覽器（Chrome / Safari / Edge）開啟即可。

🛠️ 技術棧 | Tech Stack

HTML5 / Vanilla JavaScript (ES6+)

Tailwind CSS (via CDN)

Lucide Icons

html5-qrcode & Open Food Facts API

WebRTC (getUserMedia) & HTML5 Canvas Image Compression

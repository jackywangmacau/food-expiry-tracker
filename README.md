🥬 食品保質期管家 | Food Expiry Tracker
一款輕量、免後端伺服器、支援 简体中文 / 繁體中文 / English 三語即時切換 的網頁版與 PWA 食品保質期管理工具。透過直覺的三級到期警示、語音智能錄入、雙引擎商品條碼掃描 與 相機拍照記錄，幫助家庭與個人輕鬆追蹤食材新鮮度、減少食物浪費。
A lightweight, serverless, trilingual (Simplified Chinese / Traditional Chinese / English) web & PWA application for tracking food expiration dates. Equipped with three-tier freshness alerts, smart voice input, dual-engine barcode scanning, and camera photo capture to help reduce household food waste.
✨ 核心功能 | Key Features
• 🌐 三語即時循環切換 (Trilingual Support: 简体 / 繁體 / English)
• 點擊頂部導覽列語言按鈕即可在 简体中文、繁體中文 與 English 之間一鍵切換，自動記憶語言偏好並適配條碼資料庫語言。
• 🎙️ 語音智能錄入與自然語言解析 (Smart Voice Input & NLP Parser)
• 內建 Web Speech API 語音識別，說出自然口語（例如：「純牛奶 2瓶 7天後過期」、「冷凍水餃 1袋 12月30日到期」 或 "Organic milk 2 bottles expires in 5 days"），自動拆解並填入食品名稱、數量單位、存放分類與過期日期。
• 📷 雙引擎條碼掃描與中國商品自動辨識 (Dual-Engine Barcode Scanner)
• 整合 html5-qrcode 鏡頭即時掃描（亦支援上傳條碼圖片與手動輸入）。
• 三層查詢機制：優先讀取 本機條碼記憶庫 → 支援 RollToolsApi (mxnzp.com) 備援接口自動識別中國大陸 69 開頭商品條碼 → 串接全球 Open Food Facts 開源資料庫，自動帶入商品名稱、規格與存放分類。
• 📸 相機拍照與圖片自動壓縮相簿 (Photo Capture & Lightbox)
• 支援 WebRTC 即時快拍、手機系統相機拍照或相簿上傳，透過 HTML5 Canvas 自動等比例縮放壓縮為 JPEG 節省空間，並支援點擊卡片縮圖全螢幕檢視（Lightbox）。
• 🚦 智能三級到期警示與系統通知 (Smart Expiry Alerts)
• 自動計算剩餘天數並依到期時間置頂排序，區分為 新鮮正常（綠）、即將到期（黃） 與 已經過期（紅）。
• 支援自訂提前提醒天數（預設 3 天）及 Web Notification API 瀏覽器桌面通知。
• 💾 完整照片跨機備份與 PWA 原生安裝 (Full JSON Backup & PWA)
• 所有資料儲存於瀏覽器 localStorage，支援一鍵匯出 / 匯入包含食品照片、條碼編號與本機條碼記憶庫的 .json 備份檔，輕鬆跨手機遷移。
• 內建動態生成的 PNG 圖示與 Web App Manifest，支援 Android / iOS 瀏覽器 「加到主畫面 / 安裝應用程式」 全螢幕使用。
🚀 快速開始與部署 | Quick Start & Deployment
本專案採用單一檔案架構（Single-File HTML），無需任何建置工具或後端伺服器即可運行：
1. GitHub Pages 部署（推薦，支援手機 HTTPS 相機、麥克風與掃碼）
• 將主程式命名為 index.html 上傳至您的 GitHub 儲存庫根目錄。
• 前往 Settings → Pages，將 Branch 設為 main 並點擊 Save。
• 用手機瀏覽器開啟生成的 https://<your-username>.github.io/<repo-name>/ 網址，點擊瀏覽器選單的 「安裝應用程式 / 加到主畫面」 即可作為獨立 App 使用。
2. 設定中國商品條碼備援 API（選填）
• 前往 RollToolsApi (mxnzp.com) 免費申請個人 app_id 與 app_secret。
• 開啟本應用右上角的 「提醒設定」，填入 App ID 與 App Secret 並儲存，掃描 69 開頭商品即可自動識別。
🛠️ 技術棧 | Tech Stack
• HTML5 / Vanilla JavaScript (ES6+)
• Tailwind CSS (via CDN) & Lucide Icons
• Web Speech API (SpeechRecognition Natural Language Parsing)
• html5-qrcode, Open Food Facts API & RollToolsApi
• WebRTC (getUserMedia), HTML5 Canvas & PWA Manifest

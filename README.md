🥬 食品保質期管家 | Food Expiry Tracker

一款輕量、免後端伺服器、支援 简体中文 / 繁體中文 / English 三語即時切換 的網頁版與 PWA 食品保質期管理工具。透過直覺的三級到期警示、語音智能錄入、雙引擎商品條碼掃描、IndexedDB 大容量圖片儲存 與 Firebase 家庭雲端即時同步，幫助家庭與個人輕鬆追蹤食材新鮮度、減少食物浪費。

A lightweight, serverless, trilingual (Simplified Chinese / Traditional Chinese / English) web & PWA application for tracking food expiration dates. Equipped with three-tier freshness alerts, smart voice input, dual-engine barcode scanning, IndexedDB large-capacity storage, and Firebase family real-time sync to help reduce household food waste.

✨ 核心功能 | Key Features

🌐 三語即時循環切換 (Trilingual Support: 简体 / 繁體 / English)

點擊頂部導覽列語言按鈕即可在 简体中文、繁體中文 與 English 之間一鍵切換，自動記憶語言偏好並適配條碼資料庫語言。

👨‍👩‍👧‍👦 Firebase 家庭雲端即時同步 (Family Cloud Real-time Sync)

在「設定」中留空代碼即可維持 單機模式；填入專屬的 家庭同步代碼 (Family Sync ID)（例如 my-home-888），全家人輸入相同代碼即可免重新整理、1 秒內即時同步新增／修改／消耗紀錄。

不同家庭代碼彼此完全隔離，互不干擾，並提供「立即上傳至雲端」與「從雲端拉取覆蓋」按鈕。

🗄️ IndexedDB 大容量儲存與無痛自動遷移 (IndexedDB Storage & Auto-Migration)

食品資料（含照片）與條碼記憶庫全面改存於瀏覽器 IndexedDB (FoodExpiryTrackerDB)，突破傳統 localStorage 5MB 容量上限，支援數百 MB 以上照片儲存。

啟動時自動偵測並將舊版 localStorage 資料無痛遷移至 IndexedDB，同時釋放舊快取空間，確保設定與家庭代碼穩定保存。

🎙️ 語音智能錄入與自然語言解析 (Smart Voice Input & NLP Parser)

內建 Web Speech API 語音識別，說出自然口語（例如：「純牛奶 2瓶 7天後過期」、「冷凍水餃 1袋」），自動拆解並填入食品名稱、存放分類與過期日期。

📷 雙引擎條碼掃描與中國商品自動辨識 (Dual-Engine Barcode Scanner)

整合 html5-qrcode 鏡頭即時掃描（亦支援手動輸入條碼編號）。

三層查詢機制：優先讀取 本機條碼記憶庫 → 支援 RollToolsApi (mxnzp.com) 備援接口自動識別中國大陸 69 開頭商品條碼 → 串接全球 Open Food Facts 開源資料庫，自動帶入商品名稱與規格。

📸 相機拍照、自動壓縮與空間清理 (Photo Capture & Space Management)

支援手機系統相機拍照或相簿上傳，透過 HTML5 Canvas 自動等比例縮放壓縮為輕量 JPEG（最大邊長 480px、品質 0.55），支援點擊縮圖全螢幕檢視（Lightbox）。

設定中內建 「清理所有照片釋放空間」 功能（保留食品紀錄、日期與條碼）。

🚦 智能三級到期警示 (Smart Expiry Alerts)

自動計算剩餘天數並依到期時間置頂排序，區分為 新鮮正常（綠）、即將到期（黃） 與 已經過期（紅），支援自訂提前提醒天數（預設 3 天）。

💾 完整 JSON 備份還原與動態 PWA 安裝 (JSON Backup & PWA)

支援一鍵匯出 / 匯入包含食品照片、條碼編號與本機條碼記憶庫的 .json 備份檔，輕鬆跨手機遷移。

內建動態生成的 PNG 圖示（192px / 512px）與 Web App Manifest，支援 Android / iOS 瀏覽器 「安裝應用程式 / 加到主畫面」 全螢幕使用。

🚀 快速開始與部署 | Quick Start & Deployment

本專案採用單一檔案架構（Single-File HTML），無需任何建置工具或後端伺服器即可運行：

GitHub Pages 部署（推薦，支援手機 HTTPS 相機、麥克風、掃碼與 PWA 安裝）

將主程式命名為 index.html 上傳至您的 GitHub 儲存庫根目錄。

前往 Settings → Pages，將 Branch 設為 main 並點擊 Save。

用手機瀏覽器開啟生成的 https://<your-username>.github.io/<repo-name>/ 網址，點擊瀏覽器選單的 「安裝應用程式 / 加到主畫面」 即可作為獨立 App 使用。

設定家庭雲端同步（選填）

開啟右上角 「設定」 → 在「家庭雲端即時同步」輸入專屬代碼（例如 my-home-2026），點擊 「完成並應用」 並按一下 「↑ 立即上傳至雲端」。

在家人的手機輸入相同代碼，即可即時共用冰箱清單。

設定中國商品條碼備援 API（選填）

前往 RollToolsApi (mxnzp.com) 免費申請個人 app_id 與 app_secret。

開啟右上角的 「設定」，填入 App ID 與 App Secret 並儲存，掃描 69 開頭商品即可自動識別。

🛠️ 技術棧 | Tech Stack

HTML5 / Vanilla JavaScript (ES6+)

Tailwind CSS (via CDN) & Lucide Icons

IndexedDB (FoodExpiryTrackerDB) & localStorage

Firebase Realtime Database (REST + Server-Sent Events 即時串流)

Web Speech API (SpeechRecognition Natural Language Parsing)

html5-qrcode, Open Food Facts API & RollToolsApi

HTML5 Canvas & Dynamic PWA Manifest

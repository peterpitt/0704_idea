# 📈 AI 影音全自動切片與短影音引流變現系統 (AI Automated Video Clipper & Short-Video Traffic SaaS)
> **產品需求文檔 (PRD - Product Requirement Document)**
> **專案版本**: v1.0.0
> **開發日期**: 2026-07-04

---

## 1. 產品願景與定位 (Product Vision)

### 1.1 產品定位
本產品是一款針對**個人創作者、電商賣家、與品牌行銷團隊**設計的 SaaS 自動化短影音行銷系統。使用者僅需輸入長影片（如 YouTube/Bilibili 連結）或上傳影音，系統將全自動完成從「高潮切片 ➔ 字幕特效製作 ➔ 社群引流文案 ➔ 多平台排程發布 ➔ 私域自動追蹤成交」的完整漏斗閉環，實現一人公司無人值守流量變現。

### 1.2 核心痛點
*   **剪輯時間成本高**：手動尋找長影片爆點、上字幕、添加音效和貼圖非常耗時。
*   **跨平台分發繁瑣**：需要手動將短影片上傳到 TikTok, Instagram Reels, YouTube Shorts, Threads，格式與排程麻煩。
*   **流量無法直接變現**：短影片獲得播放量後，難以第一時間引導用戶進入私域或銷售網址，流失率高達 90%。

---

## 2. 核心功能模組 (Core Features)

### 2.1 AI 影音切片與編輯引擎 (AI Clipper & Auto-Subtitle)
*   **高潮段落識別**：利用 LLM 語意分析與聲音/畫面波動偵測，自動辨識影片中最有張力、最幽默或最具知識價值的黃金 30-60 秒。
*   **動態字幕與視覺花字**：自動語音轉文字 (Whisper API)，自動生成帶有霓虹呼吸燈效果的卡拉 OK 式字幕，並隨情緒渲染自動加入 Emoji 與發光花字。
*   **比例裁切**：自動將 16:9 橫向影片識別主體（Face Tracking），裁切為 9:16 垂直短影片。

### 2.2 跨平台一鍵發布與排程 (Cross-Platform Scheduler)
*   **Threads & Social APIs 串接**：串接 Threads API、TikTok Graph API 與 Instagram Graph API，實現一鍵群發或設定最優時間排程自動發布。
*   **自動 Hook 文案生成**：針對不同平台生成最適配的標題與第一句吸引眼球的 Hooks。

### 2.3 自動化引流與變現漏斗 (Lead Capture & Conversion)
*   **評論自動回覆 (Auto-responder)**：當用戶在影片下方評論關鍵字（如「+1」、「想了解」），系統自動透過 Webhook / API 自動私訊發送銷售連結或資料包。
*   **Webhook 跟單對接**：提供 Stripe / 藍新金流接口，確認付款後自動發送交付物。

---

## 3. 系統技術架構與資料流 (Technical Architecture)

```mermaid
graph TD
    A[使用者上傳影片 / 輸入 YouTube 網址] --> B[AI 語意與音頻分析引擎]
    B -->|切出熱門黃金片段| C[Whisper API 語音轉文字]
    C -->|時間戳對齊| D[FFmpeg 自動排版與字幕花字壓製]
    D -->|生成短影音 MP4| E[多平台排程 API: Threads/TikTok/Reels]
    E -->|用戶評論觸發 Webhook| F[n8n/Make.com 自動化引流機器人]
    F -->|引導至銷售漏斗| G[Stripe 支付交付變現]
```

### 3.1 技術棧選擇
*   **前端**：React + Vite + Tailwind CSS + Lucide Icons (保證輕量快速)
*   **後端**：Node.js Express + tRPC (與本智囊團主系統架構一致)
*   **資料庫**：MySQL (Drizzle ORM)
*   **影音處理核心**：FFmpeg (本地/Docker 容器內影音壓製) + OpenAI Whisper API
*   **自動化串接**：n8n / Make.com Webhook

---

## 4. 變現模式與定價 (Monetization Model)

### 4.1 定價方案
1.  **免費版 (Free Tier)**：
    *   每月免費切片 3 部影片。
    *   輸出帶有 TMF 浮水印。
    *   僅支援手動下載，不支援自動排程與 Webhook 評論回覆。
2.  **專業版 (Premium Tier) - NT$ 699/月**：
    *   無限制影片切片與 AI 字幕生成。
    *   移除浮水印，解鎖高級發光字體與特效。
    *   啟用多平台自動排程與評論自動私訊引流 Webhooks。

---

## 5. MVP 開發里程碑 (Milestones)

*   **第 1 週 (核心開發)**：FFmpeg 切片與字幕壓製管線打通，React 前端頁面實現影片預覽。
*   **第 2 週 (API 整合)**：完成 YouTube 下載器與多平台（Threads/TikTok）API 帳號對接發布測試。
*   **第 3 週 (變現模組)**：上線評論自動私訊與 Stripe 支付 Webhook 流程，完成全系統閉環測試。

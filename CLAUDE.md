# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 專案概述

HyRead 智能客服聊天機器人介面，使用 Vue 3 + Vite + Tailwind CSS v4 建構。主要應用位於 `chatbot-app/` 目錄下。語言為繁體中文。

## 常用指令

```bash
cd chatbot-app
npm run dev      # 啟動開發伺服器 (localhost:5173)
npm run build    # 正式環境建置
npm run preview  # 預覽正式建置結果
```

目前沒有設定 lint 或測試指令。

## 架構

- **Vue 3 SFC** 搭配 `<script setup>` Composition API
- **Tailwind CSS v4** — 自訂主題色定義在 `chatbot-app/src/style.css` 的 CSS 變數中（`--color-deep`、`--color-primary`、`--color-second` 等）
- **Vite** — `@` alias 對應 `./src`

### 元件結構

`chatbot-app/src/components/` 下的元件：

| 元件 | 用途 |
|------|------|
| `AiChatBubble.vue` | AI 回覆訊息泡泡（含機器人頭像） |
| `UserChatBubble.vue` | 使用者訊息泡泡 |
| `ChatInput.vue` | 訊息輸入框與送出按鈕 |
| `SourceCard.vue` | 可展開的來源連結卡片 |

`App.vue` 管理訊息陣列（`messages` ref），透過 `type` 欄位（`'user'` / `'ai'` / `'source'`）區分訊息類型。

### 設計規格

- 以 375px 手機寬度為主要斷點
- 圓角聊天泡泡風格
- 字型：Inter + 思源黑體（CJK）

<p align="center">
  <img src="docs/images/cover.png" alt="問問台北市政府：在瀏覽器裡搜尋 8,284 則台北市政 FAQ，每個答案都附出處；也能用自己的 Claude API key 讓 AI 整理答案" width="100%">
</p>

> **2017 台北市政 ChatBot 應用競賽作品，2026 年重新改寫。**
> 這個專案原本是參加「[2017 臺北市政 ChatBot 應用競賽](https://taipei.join.gov.tw/policies/detail/80c6fa3c-30a7-4899-8c88-de73349b4619)」的聊天機器人，掛在 Facebook 粉專和 LINE 上回答市政問題，可惜沒有入選。
> 2026 年改寫成不需要伺服器的網頁，並可以選擇接上 Claude。

# 問問台北市政府 Ask Taipei City Hall

[![CI](https://github.com/NatLee/ask-taipei-city-hall/actions/workflows/ci.yml/badge.svg)](https://github.com/NatLee/ask-taipei-city-hall/actions/workflows/ci.yml)
[![Deploy to GitHub Pages](https://github.com/NatLee/ask-taipei-city-hall/actions/workflows/pages.yml/badge.svg)](https://github.com/NatLee/ask-taipei-city-hall/actions/workflows/pages.yml)
[![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)
[![Data: OGDL-Taiwan 1.0](https://img.shields.io/badge/data-OGDL--Taiwan_1.0-0f766e.svg)](https://data.gov.tw/license)

用自己的話問台北市政的問題，網頁會從臺北市政府公開的 **8,000 多則常見問答**裡找出答案，附上發布機關、更新日期和原始網頁。
搜尋在你的瀏覽器裡進行，不用帳號、不收費，問題也不會送到任何伺服器。
想要更口語的整理，可以貼上自己的 Claude API key 開啟 AI 模式：Claude 只根據找到的 FAQ 回答，每個重點都標出出處，FAQ 沒寫的它會直說沒有。

**線上使用：<https://natlee.github.io/ask-taipei-city-hall/>**

## 功能

- **免費搜尋**：在瀏覽器裡搜尋，問題不會送到任何伺服器。
- **不確定就反問**：很有把握時直接回答，差不多時問「您是不是想問…？」，找不到就給市府網站和 1999 的連結。
- **AI 模式（選用）**：Claude 只根據找到的 FAQ 回答，每個重點附出處，並顯示這次大約花了多少錢。
- **依主題瀏覽**：15 個主題，可以再依發布單位篩選。
- **分享**：每個答案都能變成一條連結。
- **吉祥物 Yee**：2017 版的閒聊還在。

## 畫面

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/images/screenshot-answer.png" alt="免費模式直接回答敬老卡遺失的問題" width="100%">
      <br><b>直接回答</b><br>附出處和相關問題
    </td>
    <td width="50%" valign="top">
      <img src="docs/images/screenshot-ai.png" alt="AI 模式的回答，附編號出處和引用的 FAQ" width="100%">
      <br><b>AI 模式</b><br>附編號出處，可以對照原文（截圖用模擬回應）
    </td>
  </tr>
</table>

## 快速開始

直接打開[線上版](https://natlee.github.io/ask-taipei-city-hall/)提問。想自己架設或修改，見[開發](docs/development.md)。

> **開啟 AI 模式前**：費用由你自己的 Anthropic 帳號支付，金鑰只會從你的瀏覽器直接送到 Anthropic。請先看[費用與風險](docs/ai-mode.md)。

## 文件

| 文件 | 內容 |
|---|---|
| [功能與畫面](docs/features.md) | 每個功能的細節、手機版和主題瀏覽的畫面 |
| [運作方式](docs/how-it-works.md) | 資料怎麼來、檢索怎麼找到答案 |
| [AI 模式：費用與風險](docs/ai-mode.md) | 模型、每次大約多少錢、金鑰的安全 |
| [開發](docs/development.md) | 自己架設、測試、部署 |
| [2017 年的版本](docs/2017-chatbot.md) | 當年的 Messenger 和 LINE 機器人 |

## 資料來源與授權

- 市政 FAQ 來自臺北市政府資訊局、臺北市政府捷運工程局在[臺北市資料大平臺](https://data.taipei/)開放的資料，依[政府資料開放授權條款－第1版](https://data.gov.tw/license)使用。
- `scripts/data/fixtures/` 是同樣這些資料的小樣本，供測試使用。
- 閒聊語料來自 2017 版：當年隊員從 [ChatterBot corpus](https://github.com/gunthercox/chatterbot-corpus)（BSD-3-Clause）翻成中文。
- 程式碼採用 [Apache License 2.0](LICENSE)。
- 這不是臺北市政府的官方服務；答案以各機關最新公告為準。

## 2017 版與團隊

2017 版是 Flask 加上 Facebook Messenger 和 LINE 的 webhook，用 jieba 斷詞，再比對 8,515 則市政 FAQ 和自製的閒聊語料。
Messenger 和 LINE 機器人依專案擁有者的決定退役，由這個網頁取代。當年的運作方式、程式連結和功能對照，整理在 [`docs/2017-chatbot.md`](docs/2017-chatbot.md)。

2017 團隊：

- [NatLee](https://github.com/NatLee)
- 張語航（[changyuhang](https://github.com/changyuhang)，2017 年的 PR 都由他開出）
- impaulapple

完整的 211 個 commit 都保留在這個 repo 的歷史裡。

## English summary

**Ask Taipei City Hall** is a 2026 rewrite of a chatbot built for the *2017 Taipei City Government ChatBot contest*.
The original bot answered questions on Facebook Messenger and LINE; this version is a static web page on GitHub Pages.

- **Free mode**: searches 8,000+ official Taipei City Government FAQs (open data, fetched at build time) entirely in the browser. It uses BM25 with Chinese character bigrams plus `Intl.Segmenter` words, and every answer links to its source.
- **AI mode (opt-in)**: visitors paste their own Claude API key. The browser calls the Anthropic Messages API directly and sends the top FAQ entries as cited search results, so the answer streams in with numbered citations. If the FAQ does not cover the question, Claude says so.
- **The key**: stays in memory unless the visitor chooses "remember on this device". Costs go to the visitor's own Anthropic account.

Built with React, Tailwind CSS, Vite and TypeScript; tested with Vitest. Code is Apache-2.0; the data is under Taiwan's Open Government Data License v1.0.

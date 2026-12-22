[回到 README](../README.md)

# 運作方式

```mermaid
flowchart TB
  subgraph build["建置時：GitHub Actions，每次合併和每週一"]
    direction LR
    dump["data.taipei 完整檔<br/>8,282 則"] --> merge["用 DataSN 合併<br/>HTML 轉純文字<br/>去掉已下架的題目<br/>依發布單位分主題"]
    latest["市府即時 feed<br/>最新 50 則"] --> merge
    dorts["捷運局 FAQ feed"] --> merge
    merge --> json[("faq.json<br/>8,284 則")]
  end
  subgraph browser["訪客的瀏覽器"]
    direction LR
    json --> index["Web Worker<br/>建立 BM25 索引"]
    question(["訪客的問題"]) --> chat{"閒聊？"}
    chat -- 是 --> yee["Yee 回話"]
    chat -- 否 --> index
    index --> mode{"免費／AI"}
    mode -- 免費 --> reply["直接回答<br/>您是不是想問<br/>找不到時給連結"]
    mode -- AI --> top["最相關的 6 則 FAQ<br/>當成 search_result"]
  end
  top -- "訪客自己的 API key<br/>直接連線" --> api["Anthropic Messages API"]
  api -- "串流回答＋引用" --> cited["有編號出處的回答"]
```

## 資料怎麼來的

建置時，`scripts/data/build.ts` 依 [`data/sources.json`](../data/sources.json) 下載三份開放資料：

| 資料集 | 用途 |
|---|---|
| [臺北市市政網站整合平台之常見問答](https://data.taipei/dataset/detail?id=203f1657-bb4a-45a7-b25f-279b63136645)（完整檔） | 主要內容，8,282 則，2007 到 2026 年 |
| 同一資料集的「最新 50 筆」feed | 補上完整檔還沒有的新題目，以及每題的原始網頁 |
| [臺北市政府捷運工程局常見問答](https://data.taipei/dataset/detail?id=cb7269a6-2614-4a91-a6b4-bd2a20d6ec65) | 補上捷運工程相關題目的原始網頁 |

接著把三份資料依題目編號（DataSN）合併，把答案的 HTML 轉成純文字並保留連結和附件，去掉機關已經設定下架的題目，再依發布單位分成 15 個主題（規則在 [`data/categories.json`](../data/categories.json)）。
原始資料不放進 repo，每次部署時重新下載。下載失敗時會用 Actions 快取裡上一次成功的版本，題目少於 1,000 則就停止部署，避免把網站換成空的。

## 檢索怎麼運作

- **斷詞**：中文沒有空格，所以索引同時用三種詞：
  - 每兩個字一組的「二元組」（不需要詞典，每個瀏覽器結果都一樣）。
  - 瀏覽器內建斷詞（`Intl.Segmenter`）切出的整詞。這個角色在 2017 版是 jieba。
  - 問題標題裡的單字，讓「狗」這種一個字的問題也找得到。
- **排序**：BM25F，問題標題的權重最高，答案和發布單位次之。前 50 名再依「問題裡的詞有多少出現在這則 FAQ」重新排序。
- **前處理**：
  - 拿掉「請問、怎麼、是誰」這類只表示發問的字。
  - 「臺」和「台」視為同一個字。
  - 一份短短的同義詞表把口語對應到市府用語，例如「狗」對到「犬」、「不見了」對到「遺失」，規則在 [`src/search/vocabulary.ts`](../src/search/vocabulary.ts)。
- **要不要直接回答**：
  - 最佳結果的標題涵蓋問題八成以上，而且明顯贏過第二名，就直接回答。
  - 否則列出三個候選。
  - 連三成五都不到，就說找不到。

用真實資料測過 20 個問題，逐題結果在 [PR #1 的評估表](https://github.com/NatLee/ask-taipei-city-hall/pull/1)。大部分口語問題都能找到對的題目。
免費模式只比對字詞，所以也有失手的時候：
- 「違規停車罰單怎麼繳」會先給「紅線違規停車罰鍰費用為多少？」。
- 「火星移民」會因為「移民」兩個字列出新住民的題目。

需要理解語意的問題，AI 模式會處理得比較好。

**為什麼沒有用向量模型（embeddings）**：

| 項目 | 下載量 |
|---|---|
| 最小的中文向量模型 `bge-small-zh-v1.5`（int8） | 24 MB |
| ONNX 執行環境 | 約 10 MB |
| 8,000 多則 FAQ 的向量 | 約 4 MB |
| 現在的 BM25 版本 | faq.json 經 gzip 後約 2.2 MB |

向量模型合計約 38 MB，是現在的 15 倍以上，在手機網路上不划算。語意理解交給選用的 AI 模式。

2026-11-04 從台灣連到線上網站實測（Edge）：
- 一般桌機：第一次約 4 秒後可以搜尋，之後瀏覽器有快取，約 2 秒。
- 模擬手機（CPU 降速 4 倍、9 Mbps 網路、不使用快取）：頁面約 0.8 秒出現，FAQ 約 3.7–4.4 秒後可以搜尋，在那之前送出的問題會等資料好了再回答。
- 真的手機沒有測過。

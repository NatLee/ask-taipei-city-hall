[回到 README](../README.md)

# AI 模式：費用與風險

AI 模式從你的瀏覽器直接呼叫 Anthropic Messages API，請求會帶 `anthropic-dangerous-direct-browser-access` 標頭，中間不經過任何伺服器。
每個問題會送出最相關的 6 則 FAQ（`search_result` 區塊，開啟引用功能）和你的問題。
- **模型**：預設 Claude Opus 5.5，可以改成 Sonnet 5.5 或 Haiku 5.5。
- **設定**：`effort: low`，每題上限 4,096 tokens。
- **安全拒答的備援**：Opus 和 Sonnet 開啟 `fallbacks: "default"`，被安全機制拒答時，由 API 自動換模型重試。Haiku 沒有這個功能。

**費用由你的 Anthropic 帳戶支付。**
- 以 Opus 5.5 估計每題約 US$0.01–0.05；Sonnet 約一半；Haiku 不到 US$0.005。
- 追問時會帶上前面的對話，有快取所以比較便宜。
- 每個回答下面會顯示這次實際用了多少 tokens 和大約多少錢。

**使用前請了解：**

- **金鑰存在哪**：預設只放在分頁的記憶體裡，關掉或重新整理就忘記。勾選「在這台裝置記住金鑰」才會存進 localStorage，直到你按「忘記金鑰」。
- **誰可能讀到**：存進 localStorage 後，能使用這個瀏覽器的人、或惡意的瀏覽器擴充功能，都可能讀到金鑰。公用電腦請不要勾選。
- **網頁的限制**：網頁設定了 Content-Security-Policy，只允許連到自己和 `api.anthropic.com`，金鑰無法被送到其他網址。
- **建議做法**：為這個網站另外建一把金鑰，並在 [Claude Console](https://platform.claude.com/settings/limits) 設定用量上限；用完可以直接刪除。
- **個人資料**：你的問題和找到的 FAQ 會送給 Anthropic 處理，請不要輸入身分證字號等個人資料。

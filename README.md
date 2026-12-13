# Lyric Studio AI
純靜態動態歌詞影片編輯器 MVP。使用 Chrome 或 Edge 桌面版。

## GitHub Pages
建立公開 repository，將 index.html、app.js、README.md 上傳至 main 分支根目錄。Settings → Pages → Deploy from a branch → main / (root) → Save。

## 本機測試
在此目錄執行 `python -m http.server 8000`，瀏覽 http://localhost:8000。

## 使用
上傳音樂，選擇語言，點 AI 辨識，或匯入 LRC。編輯 JSON 時間軸後按套用。選擇背景及動畫，播放預覽，按匯出即時錄製。錄製需要歌曲實際播放時間。

## 限制
首次需連網下載 Transformers.js 和 Whisper 模型；模型運算在本機。未包含人聲分離、強制對齊、翻譯、繁簡轉換或 1080p 輸出。Whisper 單詞時間戳為模型估計；多字片段內部與 LRC 逐字時間為均分估算。可手動修改。歌詞辨識可能出錯。影片為 720p 級、30 FPS；MP4 或 WebM 依瀏覽器支援。背景影片循環播放，不含其聲音。沒有實際瀏覽器端到端測試。

## JSON 範例
[{"start":0,"end":2,"words":[{"text":"Hello","start":0,"end":1},{"text":"world","start":1,"end":2}]}]

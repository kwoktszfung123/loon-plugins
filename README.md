# Loon Plugins

## YouTube + YouTube Music 二合一無衝突插件

- 插件檔案：`YouTube-AllInOne.plugin`
- 分流機制：依 `$request.headers['User-Agent']` 精準分流，確保同一封包絕不被兩套腳本重複處理：
  - **YouTube Music** (`youtubemusic` / `music.youtube.com`)：僅執行 Maasea / 可莉 YouTube Enhance 邏輯（背景播放、去廣告、底欄精簡、歌詞翻譯）。
  - **YouTube 主程式** (`com.google.ios.youtube`)：僅執行 teaoea YouTubeNoAds 邏輯（影片貼片與資訊流去廣告、Shorts 隱藏、字幕翻譯、UP 主屏蔽）。

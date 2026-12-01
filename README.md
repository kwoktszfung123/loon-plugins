# Loon Plugins

## YouTube + YouTube Music 二合一無衝突插件

- **作者與協作**：`kwoktszfung123`、`Gemini 4 Carbon`、`Gemini 4 Neon`
- **倉庫主頁**：https://github.com/kwoktszfung123/loon-plugins
- **插件檔案**：`YouTube-AllInOne.plugin`

### Loon 訂閱配置

```ini
https://raw.githubusercontent.com/kwoktszfung123/loon-plugins/main/YouTube-AllInOne.plugin, enabled=true
```

### 無衝突分流機制

透過 `$request.headers['User-Agent']` 精準分流，確保同一封包絕不被兩套腳本重複處理：

- **YouTube Music**（UA 含 `youtubemusic` 或 `music.youtube.com`）：僅執行 Maasea / 可莉 YouTube Enhance 邏輯（背景播放、去廣告、底欄精簡、歌詞翻譯）。
- **YouTube 主程式**（`com.google.ios.youtube` 與網頁版）：僅執行 teaoea YouTubeNoAds 邏輯（影片貼片與資訊流去廣告、Shorts 隱藏、字幕翻譯、UP 主屏蔽）。

### 上游致謝（Credits）

本插件基於以下開源專案與原作者成果整合而成，特此致謝：

- **teaoea**（YouTubeNoAds 插件與主站去廣告腳本）
- **Maasea**（YouTube Enhance 模組與腳本）
- **VirgilClyne**、**Choler**、**DivineEngine**、**app2smile**、**Kelee（可莉）**

# Jellyfin SubtitleCat Plugin

Jellyfin 12.x 外掛:係 [subtitlecat.com](https://www.subtitlecat.com) 搵字幕,揀最啱嘅版本,Download `.srt` 入 Jellyfin。**唔需要 API key,唔需要設定。**

## 功能
- 電影:用片名、檔案名、年份自動搵對應字幕
- 劇集:用 `SxxExx` 格式搵各集字幕
- 自動模式:跟住你嘅字幕語言偏好(例如英文)篩選
- 手動模式:顯示最佳匹配版本入所有可用語言,俾你揀
- 評分排序:語言匹配 + 年份 + 下載次數 + 語言數量

## 安装(Synology Docker 版 Jellyfin 12.4)

> ⚠️ 注意:Jellyfin 12.x 係逐個**子資料夾**咁掃描 `plugins` 資料夾。DLL 必須放喺 `plugins\<外掛名>\` 入面,**唔好**直接放喺 `plugins` 底(直接放嘅話 Jellyfin 係搵唔到佅)。

1. 解壓 `SubtitleCat-plugin-v1.0.1.zip`,你會見到一個 `SubtitleCat` 資料夾,入面有 `meta.json` 同 `Jellyfin.Plugin.SubtitleCat.dll`。
2. 搵你 Jellyfin container 映射咗去 `/config` 嘅嗰個宿主資料夾(入面有 `plugins`、`cache` 等資料夾嗰個)。
3. 如果冇 `plugins` 資料夾,喺入面新建一個。
4. 將成個 `SubtitleCat` 資料夾(連入面兩個檔案)搬入 `plugins` 資料夾,令路徑變成 `plugins\SubtitleCat\meta.json` 同 `plugins\SubtitleCat\Jellyfin.Plugin.SubtitleCat.dll`。
5. 重新啟動 container( DSM → Container → 選 Jellyfin → restart,或者 `docker restart <container名>`)。
6. 開 Jellyfin Dashboard → Plugins,應該見到 "SubtitleCat"。唔使再做任何設定。

成功載入之後,Jellyfin 會自動喺 `plugins\SubtitleCat\` 入面寫入/更新佢自己嘅 `meta.json`(所以如果你見唔到 meta.json,即係個資料夾係被 Jellyfin 掃描到嘅)。

## 使用
- **自動**:播放緊嘅時侯,Jellyfin 會自動向所有已安裝嘅字幕提供者搵字幕(包括本外掛)。
- **手動**:播放器入面撳字幕圖標 → 揀 "Download subtitles" / 從清單揀 SubtitleCat 嘅結果。

## 由源代碼組建
```powershell
dotnet build Jellyfin.Plugin.SubtitleCat -c Release
```
輸出喺 `Jellyfin.Plugin.SubtitleCat\bin\Release\net10.0\Jellyfin.Plugin.SubtitleCat.dll`。

## 注意
- subtitlecat.com 嘅 origin server 有时会比较慢(外掛已設 120 秒 timeout 同重試)。
- 适用於 Jellyfin **12.x**(.NET 10)。
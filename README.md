# Pixelx 音源匯入指南

[下載 Pixelx](https://github.com/yuzlyn/Pixelx/releases/latest) · [瀏覽音源檔案](sources/) · [檢查 SHA-256](SHA256SUMS.txt)

在 Pixelx 開啟 **設定 → 自訂音源 → 從網址匯入**，貼上下方任一網址，按「新增音源」。匯入後，**再點一下音源名稱**，看到「已啟用」就可以到搜尋頁選平台。

> [!IMPORTANT]
> 第三方腳本能連上網路，取得你播放的線上歌曲資訊。請只啟用你信任且有權使用的腳本。請勿將含有個人帳號、Cookie 或權杖的檔案上傳到公開倉庫。
>
> 「洛雪音乐源」由 Sereinf 署名，收錄自 © 2026 Macrohard0001 的音源合集。限個人學習、研究與非商業交流，請閱讀[《巨硬简易许可证》第二版全文](licenses/Macrohard0001.md)。此腳本已混淆，難以逐行檢查。

## 複製音源網址

每次匯入一個網址。以下名稱與腳本內的名稱相同。

### 洛雪音乐源 · 1.0.0 v2-fix

```
https://raw.githubusercontent.com/yuzlyn/Pixelx-source/main/sources/luoxue-v2-fix.js
```

### 统一音乐源 · GDStudio 1.0.0

```
https://raw.githubusercontent.com/yuzlyn/Pixelx-source/main/sources/gdstudio.js
```

### Free listen · v1.1.2

```
https://raw.githubusercontent.com/yuzlyn/Pixelx-source/main/sources/free-listen.js
```

## 選平台和音質

| 音源 | 平台 | Pixelx 可選音質 |
| --- | --- | --- |
| 洛雪音乐源 | 網易雲、酷我、酷狗、QQ 音樂 | 128k、320k、FLAC |
| 洛雪音乐源 | 咪咕 | 128k、320k |
| 统一音乐源 | 網易雲、酷我 | 128k、320k、FLAC |
| Free listen | 酷我 | 128k、320k |
| Free listen | 網易雲、酷狗、QQ 音樂、咪咕 | 128k |

1. 在「自訂音源」點 **偏好音質**，選擇想用的音質。若歌曲未提供該音質，Pixelx 會依音源提供的順序選擇可用項目。
2. 開啟 **搜尋**，輸入歌名或歌手，點選上表中該音源支援的線上平台，再點歌曲播放。
3. 若要切換，回到「自訂音源」點另一個名稱。可保存多個音源，同時只能啟用一個。再點一次已啟用的名稱就會停用。

以上選項取自 [Pixelx](https://github.com/yuzlyn/Pixelx/tree/4c40876c472a239c367c8c68bfa87330863a7673) 在 Android 15 模擬器上的離線測試。三份腳本都能匯入、啟用和切換。測試未連線播放歌曲，實際播放和音質取決於歌曲、地區與服務狀態。

## 從手機檔案匯入

1. 在 [sources 資料夾](sources/) 點開需要的 `.js`，選 **Download raw file** 下載原始檔。手機上也可以用瀏覽器下載上方網址的內容，保留 `.js` 副檔名。
2. 在 Pixelx 選 **設定 → 自訂音源 → 從檔案匯入**，選擇剛才下載的檔案。
3. 點音源名稱啟用。已有相同腳本時，直接選取清單裡的音源即可。

## 在 LX-N Music 手機版匯入

以下使用簡體中文介面名稱。其他 LX Music 版本的選單位置可能不同。

1. 到「设置 → 基本设置 → 自定义源」，開啟「自定义源管理」。
2. 點「导入 → 在线导入」，貼上其中一個網址，按「导入」。如果已下載 `.js`，改選「本地导入」。
3. 關閉管理視窗，在「自定义源」清單選擇音源，確認顯示「初始化成功」。

## 常見問題

**匯入失敗怎麼辦？** 先看清單裡有沒有相同腳本。Pixelx 不接受重複檔案或大於 2 MiB 的腳本。網址需要直接回傳 JavaScript，包含 `/blob/` 的 GitHub 網頁無法匯入。若無法連上原始檔網址，可改用檔案匯入。

**搜得到歌卻不能播放？** 搜尋和取得播放網址是兩個步驟。先確認音源已啟用、平台在支援清單內，再試 128k、其他歌曲或另一個音源。

**如何更新或移除？** 匯入新版，點選新版名稱，確認可以播放後再用垃圾桶移除舊版。新版初始化失敗時，Pixelx 會保留原先啟用的音源。

## 原始檔與授權

以下連結指向收錄當時的上游版本。腳本只更改檔名，內容維持原樣。根目錄的 [MIT 授權](LICENSE) 適用於本倉庫的原創內容，第三方腳本保留各自的授權與署名。

| 腳本 | 上游原始檔 | 授權文件 |
| --- | --- | --- |
| [洛雪音乐源](sources/luoxue-v2-fix.js) | [Sereinf，收錄於 Macrohard0001/lx-ikun-music-sources](https://github.com/Macrohard0001/lx-ikun-music-sources/blob/c5db2c0eda85b6453b84d33b816ef641bdedbd11/V260328/优质-支持四平台FLAC/洛雪音乐源%201.0.0%20v2-fix.js) | [合集授權全文 · 限非商業用途](licenses/Macrohard0001.md) |
| [统一音乐源](sources/gdstudio.js) | [7878gyc/gdstudio-lx-source](https://github.com/7878gyc/gdstudio-lx-source/blob/17b22e8ff6d4d419e59c707a6ad5aa23c8cde6f1/洛雪音乐自定义音源-基于GD音乐台-v1.0.0.js) | [MIT · 桂奕晨](licenses/7878gyc.txt) |
| [Free listen](sources/free-listen.js) | [lyswhut/lx-music-source](https://github.com/lyswhut/lx-music-source/blob/55eb9881dad6ca895505352f3a0a7d1dfa3444e0/dist/lx-music-source.js) | [MIT · lyswhut](licenses/lyswhut.txt) |

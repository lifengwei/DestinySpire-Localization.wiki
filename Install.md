# 安裝與還原

## 安裝繁體中文

1. 關閉遊戲。在 Steam 遊戲庫中對《Destiny Spire》按右鍵，選「管理 → 瀏覽本機檔案」。確認資料夾內有 `destiny_spire.exe` 和 `data.win`。
2. 下載[繁體中文補丁 ZIP](https://github.com/lifengwei/DestinySpire-Localization/releases/download/destiny-spire-zh-tw-v1.0.0/DestinySpire-zh-TW-v1.0.0.zip)，解壓到遊戲安裝資料夾下的一個獨立資料夾。請從解壓後的資料夾執行程式。
3. 雙擊 `Install or Restore.cmd`，輸入 `1`。如果程式詢問遊戲位置，貼上第一步開啟的資料夾完整路徑。
4. 看到 `Traditional Chinese installed and verified.` 後，從 Steam 啟動遊戲。若顯示 `Traditional Chinese is already installed.`，代表已安裝這一版。

## 切回英文或重新安裝

關閉遊戲，執行同一個 `Install or Restore.cmd`，輸入 `2`，等候 `Original English restored and verified.`。要再次使用繁中，輸入 `1` 即可。安裝程式會核對檔案，再切換版本。

| 檔案 | 用途 |
| --- | --- |
| `data.win` | Steam 啟動時載入的遊戲資料 |
| `Traditional Chinese Patch/data.en-US.win` | 使用繁中時保留的英文原版備份 |
| `Traditional Chinese Patch/data.zh-TW.win` | 切回英文後保留的繁中資料檔，可供下次切換 |

安裝程式處理的是遊戲資料檔。既有遊戲存檔可繼續使用，技能的內部識別值沿用英文原版。

若安裝程式回報版本不符，或 Steam 更新後需要恢復，請見[相容版本與疑難排解](https://github.com/lifengwei/DestinySpire-Localization/wiki/Compatibility)。

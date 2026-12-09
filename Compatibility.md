# 相容版本與疑難排解

## v1.0.0 支援的遊戲版本

適用於下列 SHA-256 相符的《Destiny Spire》Steam Windows 英文正式版。其他構建、試玩版和不同平台尚未驗證。Steam 更新後，請先比對 `data.win`；遊戲名稱顯示相同，檔案內容仍可能不同。

| 檔案 | SHA-256 |
| --- | --- |
| 原版 `data.win` | `9B52A518C4BACB21E79F92095CB52A9095B3D0D8FD1D1E2C1132C757C811946A` |
| 套用繁中後的 `data.win` | `AB7759E3E6929FC6C316BF994D8633C6F881DB5BBBDD60C0E97C0B492086121F` |
| `DestinySpire-zh-TW-v1.0.0.zip` | `C9D45A92B6EE2575D1BC4EE2FBDEFECF9D703289170D7FA326AD1742574BD199` |

在遊戲安裝資料夾開啟 PowerShell，可用下列指令查詢雜湊。

```powershell
Get-FileHash -LiteralPath .\data.win -Algorithm SHA256
```

## 常見問題

| 狀況 | 怎麼處理 |
| --- | --- |
| `This game build does not match the patch.` | 確認選的是正式版安裝資料夾。可用 Steam 驗證遊戲檔案後再比對雜湊。如果驗證後仍不同，請在 Issues 回報目前的雜湊，或等候相容新版。 |
| `Close Destiny Spire and run the patch again.` | 關閉遊戲，等 Steam 顯示可重新啟動遊戲，再執行安裝程式。 |
| 找不到遊戲資料夾 | 在 Steam 遊戲庫選「管理 → 瀏覽本機檔案」，將有 `destiny_spire.exe` 和 `data.win` 的路徑交給安裝程式。 |
| 英文備份遺失或雜湊不同 | 先用 Steam 驗證遊戲檔案恢復目前的官方版本，再比對 `data.win` 雜湊。若安裝程式指出舊備份佔用了路徑，請先將該備份移到其他安全位置。 |
| Steam 更新後又變成英文 | Steam 可能已替換 `data.win`。先查雜湊，再決定是否可用現有補丁重新安裝。 |
| 中文字太密 | 到「設定 → 顯示 → 字型樣式」選 `2`。兩套都使用 9×9 點陣字，樣式 `2` 的字距較寬。 |
| 偶爾出現英文、缺字、文字超出框線 | 記下場景、目前字型樣式與補丁版本，在 Issues 附上可重現步驟或裁切過的畫面。 |

[回報安裝或顯示問題](https://github.com/lifengwei/DestinySpire-Localization/issues/new/choose)

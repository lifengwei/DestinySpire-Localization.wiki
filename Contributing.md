# 回報與維護

## 回報問題

請在 [Issues](https://github.com/lifengwei/DestinySpire-Localization/issues/new/choose) 提供補丁版本、場景與重現步驟。遇到翻譯問題，最好同時貼上畫面上的譯文及建議改法；遇到安裝問題，請附上安裝程式的完整訊息與目前 `data.win` 的 SHA-256。截圖請先裁掉帳號、個人資料與無關內容，含劇情或解謎答案時請標示劇透。

## 修改譯文

- `translations/zh-TW.json` 以原版字串索引對應譯文。可從本機原版重新提取資料，用 `.build/CodeEntries/` 查找字串的上下文。
- `translations/glossary.json` 是維護時的術語參考。`translations/skill_names.json` 是技能顯示譯名，修改技能時請一併核對劇情和書籍中的用法。
- 保留分頁、換行、替代符、數值及方向線索。技能的英文識別值由存檔與遊戲邏輯使用，畫面透過顯示層套用繁中。
- 送 PR 時，描述影響的場景及檢查方式。若調整字型或介面，附上兩種字型樣式的畫面有助於核對欄寬。

## 本機重建

準備 Windows、Python 3.12、UndertaleModCli 0.9.2.0，以及[相容的英文原版](https://github.com/lifengwei/DestinySpire-Localization/wiki/Compatibility)。在本倉庫資料夾執行：

```powershell
python -m pip install -r requirements.txt
& '.\Build Patch.ps1' -OriginalData '<英文版 data.win>' -UndertaleModCli '<UndertaleModCli.exe>'
```

若 `NotoSansTC-VF.ttf` 位於其他位置，傳入 `-FallbackFont`。重建資料放在 `.build/`，ZIP 輸出到 `dist/`。發布前以乾淨原版驗證安裝、還原與重新安裝，記下原檔、繁中檔和 ZIP 的 SHA-256。Steam 原版更新時，先對照新舊字串索引與程式替換位置，再重建並測試。

文件在 `docs/` 維護，發布後同步到 Wiki。遊戲原檔、存檔、執行檔與重建暫存保留在本機；GitHub Release 提供差分 ZIP。

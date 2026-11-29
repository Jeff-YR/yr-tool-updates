# 法國台北 YR 超級工具 — 電腦竄改猴更新來源

目前版本：9.3.3。此儲存庫只發布工具程式，不保存登入帳密、客戶紀錄、草稿或業績資料。

## 安裝或更新一次
1. 在已安裝 Tampermonkey 的電腦 Chrome／Edge 開啟：
   https://raw.githubusercontent.com/Jeff-YR/yr-tool-updates/main/france-taipei-yr.user.js
2. 在 Tampermonkey 安裝頁按「安裝」或「更新」。請保留既有腳本及資料，不先解除安裝。
3. 重新整理公司頁面。
4. 在 Tampermonkey 已安裝腳本確認版本9.3.3，腳本設定允許更新。更新檢查頻率由 Tampermonkey 設定控制，並非即時推送。

若開啟後只是程式文字：使用 GitHub 的檔案下載功能取得 france-taipei-yr.user.js，再到 Tampermonkey 管理面板→公用程式／工具→從檔案匯入。勿啟用兩份相同腳本。

## 固定網址
- 更新資訊：france-taipei-yr.meta.js
- 完整腳本：france-taipei-yr.user.js
- name與namespace保持不變，以維持既有GM資料識別。

## 後續發布
每次修改須先測試、提高@version，再先更新完整user.js、驗證可下載，最後發布相同版本meta.js。兩份metadata必須一致。
自動更新只會取得這裡已發布的版本；GitHub不會自行開發功能。不要上傳本機備份、客戶資料、帳密或整個專案資料夾。
此更新來源只處理電腦竄改猴腳本，不會自動更新Electron或iPhone工具，不提供資料跨裝置同步。

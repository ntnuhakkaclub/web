# 師大客家社網站（GitHub Pages 靜態版）

這是師大客家社網站的靜態版，內容為 2026-12-31 從 Muse 可編輯版匯出的版本。
檔案結構：`index.html`（網站本體）＋ `img/`（所有照片）。

## 上傳到 GitHub 並開啟 GitHub Pages

1. 登入 [github.com](https://github.com)，點右上角 **＋ → New repository**，取一個名字（例如 `ntnu-hakka-club`），選 **Public**，按 **Create repository**。
2. 在新 repo 頁面點 **uploading an existing file**（或 **Add file → Upload files**）。
3. 把解壓縮後的**所有檔案**（`index.html`、`README.md` 和整個 `img` 資料夾）拖進上傳區，按 **Commit changes**。
   - 注意：要上傳的是解壓縮後的檔案本身，不要把 zip 檔直接上傳，也不要多包一層資料夾，`index.html` 必須在 repo 的最上層。
4. 到 repo 的 **Settings → Pages**，在 **Build and deployment** 的 **Source** 選 **Deploy from a branch**，Branch 選 `main`、資料夾選 `/ (root)`，按 **Save**。
5. 等一兩分鐘，重新整理 Pages 設定頁，上方會出現網站網址，格式像 `https://你的帳號.github.io/ntnu-hakka-club/`，點開確認網站正常顯示。

## 之後怎麼更新內容

- 這個靜態版**不能**在網頁上直接編輯文字，也沒有許願池（問題與許願頁只保留常見問題）。
- 要改文字或照片：可以直接編輯 `index.html` 裡的文字後重新上傳；或回到 Muse 的可編輯版修改，請 Muse 重新打包一份新的靜態版，再把新檔案上傳覆蓋 repo 裡的舊檔案（Add file → Upload files，同名檔案會自動覆蓋），GitHub Pages 會自動更新。
- 新增照片時，把照片放進 `img/` 資料夾，並在 `index.html` 對應活動的照片清單加上檔名與圖說。

## 注意事項

- 照片總共約 130 張、29 MB，第一次上傳可能需要一點時間；GitHub 網頁上傳單檔上限 100 MB，這裡每個檔案都遠小於上限。
- 網站字體使用 Google Fonts（Noto Serif TC），需要網路才能載入；沒網路時會自動改用系統字體，內容不受影響。

# 小路的好物分享：設定教學

網站本身是 `index.html`，商品資料來自 Google 試算表。還沒接上試算表之前，網站會先讀 `data/` 資料夾裡的備份資料，所以第一步上傳完就能看到完整網站。

```
index.html          網站
data/items.csv      備份資料（商品）
data/translations.csv 備份資料（翻譯）
photos/             商品照片
```

---

## 一、把網站放上 GitHub Pages

1. 登入 [GitHub](https://github.com)（沒有帳號就先註冊）。
2. 右上角 **+** → **New repository**。
   - Repository name：例如 `lu-goods`
   - 選 **Public**（免費帳號的 GitHub Pages 需要公開的 repository）
   - 按 **Create repository**。
3. 在新的 repository 頁面點 **uploading an existing file**（或 **Add file → Upload files**）。
4. 把這個壓縮檔解開後的**所有檔案和資料夾**（`index.html`、`data`、`photos`、`README.md`）一起拖進去，按 **Commit changes**。
5. 到 **Settings → Pages**：
   - Source 選 **Deploy from a branch**
   - Branch 選 **main**、資料夾選 **/(root)**，按 **Save**。
6. 等 1～2 分鐘，重新整理 Pages 設定頁，上方會出現網址，例如 `https://你的帳號.github.io/lu-goods/`。

## 二、把資料匯入 Google 試算表

1. 打開 [Google 雲端硬碟](https://drive.google.com) → **新增 → 檔案上傳**，選 `小路的好物分享-資料.xlsx`。
2. 雙擊上傳好的檔案，選上方的 **用 Google 試算表開啟**。
3. 選單 **檔案 → 儲存為 Google 試算表**。這一步很重要：網站讀不到 .xlsx，只讀得到 Google 試算表格式。之後都編輯這份新的試算表。
4. 右上角 **共用** → 「一般存取權」改成 **知道連結的任何人**，角色是 **檢視者** → **完成**。
5. 看瀏覽器網址列，複製 `/d/` 和 `/edit` 中間那一長串，這就是試算表 ID。例如：
   `https://docs.google.com/spreadsheets/d/`**`1AbCdEfGh...`**`/edit`

> 分頁名稱「商品」「翻譯」不要改，網站靠名稱找資料。

## 三、讓網站改讀試算表

1. 回到 GitHub 的 repository，點 `index.html` → 右上角鉛筆圖示（Edit）。
2. 按 Ctrl+F（Mac 是 Cmd+F）搜尋 `sheetId:""`。
3. 把試算表 ID 貼進引號裡，變成 `sheetId:"1AbCdEfGh..."`。
4. 按 **Commit changes**。等 1～2 分鐘，網站就會改從試算表讀資料。

之後新增或修改商品，只要改試算表就好，不用再動 GitHub。改完大約 1～5 分鐘內網站會更新（Google 有快取）。

## 四、新增照片

1. 在 GitHub 打開 `photos` 資料夾 → **Add file → Upload files** → 上傳照片 → **Commit changes**。
2. 在試算表「照片」欄寫 `photos/檔名.jpg | 圖說`，一行一張。第一張會當上方小圖。
3. 心得裡要放某張照片，就寫 `![圖說](photos/檔名.jpg)`。

建議：檔名用英文和數字（例如 `camera-front.jpg`），照片寬度 1200 px 以下的 JPG，網頁比較快。也可以直接填其他網站的完整圖片網址。

## 五、常見問題

- **網站沒更新**：GitHub 和 Google 都有快取，等幾分鐘後強制重新整理（Ctrl+Shift+R，Mac 是 Cmd+Shift+R）。
- **網站顯示的是舊資料**：通常是試算表沒有設成「知道連結的任何人」，或還是 .xlsx 格式，網站讀不到就會改用 `data/` 裡的備份資料。
- **「購入」被試算表改成日期**：選取那一欄 → **格式 → 數字 → 純文字**，再重新輸入 `2026-11`。（就算變成日期，網站也看得懂。）
- **翻譯沒填**：該語言會自動顯示華語；長文章會在上方註明「尚未翻譯」。
- **想先確認寫法**：試算表的「說明」分頁有每個欄位和 Markdown 的寫法。

## 安全提醒

- 試算表設成「知道連結的任何人都能檢視」，代表拿到連結的人看得到內容，但**只有你的 Google 帳號能編輯**。不要在試算表放私人資料。
- 網站會過濾心得裡的程式碼（例如 `<script>`），避免頁面被弄壞。

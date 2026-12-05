# inline 自動訂位系統（Windows 免安裝版）

在自己的電腦上，用自己的 Google Chrome 自動完成 inline 線上訂位的填寫步驟。

## 下載

到 [Releases](../../releases/latest) 下載 `inline-booker-<版本>-win-x64.zip`。

## 需求

- Windows 10 / 11（64 位元）
- 已安裝 Google Chrome

## 使用方式

1. 把整個 zip 解壓縮到一般資料夾（不要放在 Program Files，不要直接在 zip 裡執行）。
2. 執行 `inline-booker.exe`。程式沒有數位簽章，Windows SmartScreen 可能提出警告。
3. 閱讀並同意使用聲明。
4. 在「個人資料」填寫姓、名、稱謂、國碼、手機、Email 後儲存。
5. 選擇流程，填寫網址、人數、日期、時段、桌型等，按「開始」。
   建議第一次先用「乾跑」流程：它停在「確認訂位」之前，不會建立訂位。
6. 遇到暫停（驗證碼、付款、人工確認等）時，依畫面提示在瀏覽器操作。

## 注意

- 訂位成功後部分店家需在 10 分鐘內按「保留訂位」。程式會嘗試自動按，結果請自行在瀏覽器或簡訊確認。
- 不保證訂位成功，風險由使用者自行承擔。請遵守各店家與訂位網站的使用規範。
- 本專案與 inline 沒有任何關係，也未經其授權或背書。

## 資料存放

個人資料、紀錄與瀏覽器登入狀態都存在程式資料夾的 `data` 子資料夾（明文），不會上傳給開發者。把資料夾交給別人之前，請先移除 `data`。

## 授權

程式授權見壓縮檔內的 `LICENSE.txt`；Electron 與 Chromium 的授權見 `LICENSE.electron.txt` 與 `LICENSES.chromium.html`。

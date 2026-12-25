# 日常帳本 Android 專案（v1.2）

這是將日常帳本 v1.2 包裝成 Android APK 的原生 WebView 專案。帳本 HTML 內嵌於 APK，資料透過 WebView 的本機 localStorage 儲存，不需網站或登入。

## 特色
- 離線使用，無網路權限、無外部 API。
- 本機資料儲存；Android 備份功能透過系統「建立文件」選擇器輸出 JSON。
- 還原備份透過系統文件選擇器選取 JSON。
- GitHub Actions 可自動建置可安裝的 debug APK。

## 取得 APK（不需在電腦安裝 Android Studio）
1. 建立一個 GitHub repository，將本專案所有檔案上傳到根目錄。
2. 開啟 repository 的 **Actions** 分頁。
3. 選擇 **Build Android APK**，按 **Run workflow**；或推送到 `main` 分支自動建置。
4. 工作完成後，進入該次 workflow run 頁面底部的 **Artifacts**。
5. 下載 `daily-ledger-v1.2-debug-apk`，解壓縮後取得 `app-debug.apk`。
6. 將 APK 傳到 Android 手機並開啟安裝。手機可能要求允許該來源安裝未知應用程式。

## 使用 Android Studio 建置
以 Android Studio 開啟此資料夾，等待 Gradle 同步後，執行 `app` 的 debug build，APK 位於 `app/build/outputs/apk/debug/app-debug.apk`。

## 資料注意事項
- 記帳資料只存於這個 App 的 WebView 本機儲存空間。移除 App、清除 App 資料或重置手機可能造成資料遺失，請定期使用 App 內的 JSON 備份。
- APK 是 debug 簽署版本，適合個人安裝測試；若要公開發佈或上架，需另行建立正式 release 簽章。
- 套件名稱目前為 `com.example.dailitledger`，若日後要公開發佈，建議改成自己持有的唯一套件名稱。

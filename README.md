# FGO 日版自動翻譯（繁體中文）

需要 Android 11（API 30）以上。

## 編譯
1. 安裝 Android Studio，File → Open 選本資料夾，等 Gradle 同步（需網路）。
   若提示沒有 Gradle wrapper，使用 Android Studio 建議的 Gradle（8.7 以上）。
2. 手機開 USB 偵錯，接電腦按 Run ▶；或 Build → Build APK(s)，把 app-debug.apk 傳到手機安裝。

## 一次性設定（之後全自動）
1. 開啟 app，選翻譯引擎；雲端翻譯需填 Google Cloud Translation API 金鑰。按「儲存設定」。
2. 按「開啟無障礙設定」→ 已下載的服務 → 開啟「FGO 翻譯」。
   - Android 13+ 若選項是灰色的：設定 → 應用程式 → FGO 翻譯 → 右上角 ⋮ → 允許受限制的設定，再回去開。
3. 之後打開 FGO，劇情出現約 1~3 秒就會自動顯示繁中譯文；離開遊戲自動停止，不需任何操作。

## 其他
- 遊戲套件名稱預設 com.aniplex.fategrandorder（日版）。若偵測不到，到 手機設定→應用程式→FGO→應用程式資訊 確認套件名稱，或在 app 裡填 * 暫時對所有 App 啟用。
- 專有名詞表：app/src/main/assets/glossary.tsv（日文 TAB 譯名），請自行對照台版校正。
- 對話框模式只掃畫面下方 38%；要調整請改 FgoAccessibilityService.kt 的 0.62f。
- 此專案未在實機編譯測試過，若 Gradle 報錯請把訊息貼給我。

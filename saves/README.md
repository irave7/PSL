# 平台存檔

- `android/latest.json`：Android／APK 的目前繼承存檔清單。
- `android/apk-3.10.0-c42/manifest.json`：不可混用版本的固定下載資訊。
- `ios/`：iOS／IPA 獨立位置，待 IPA 移植及驗證後提供實際下載。

每份清單明列 platform、container、遊戲資料版本、存檔版本、相容應用及 SHA-256。Android 與 iOS 的資源／原生快取不混用；跨平台存檔也必須另行遷移與驗證。

APK 首次載入下載並驗證繼承存檔；已存在的完整本機存檔優先使用。後續遊玩進度只寫入裝置本機，這個公開下載庫不會自動接收玩家即時存檔。正式更新保留已有進度。

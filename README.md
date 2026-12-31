# DriveOS Android 車機專屬桌面啟動器

專為 Android 車機（Android Head Unit / Automotive）打造的原生 **Kotlin + Jetpack Compose** 桌面啟動器，採用 **Night-Safe Dark Mode** 極簡高對比防眩光視覺設計，完整支援 16:9 / 16:10 橫屏、21:9 超寬帶魚屏、與 9:16 / 3:4 直屏車機。

## 功能總覽

- **響應式網格系統**：自動依螢幕長寬比切換三種佈局，並各自以 Room Database 獨立持久化排列與尺寸。
  - 標準橫屏（16:9 / 16:10）：`4 × 2` 網格 + Dock 佔 `18%`（5 個自訂 App + 1 個 App Drawer）
  - 超寬帶魚屏（21:9 / 1920×720）：`6 × 2` 網格 + Dock 佔 `16%`（6 個自訂 App + 1 個 App Drawer）
  - 直屏車機（9:16 / 3:4）：`2 × 4` 網格 + Dock 佔 `12%`（4 個自訂 App + 1 個 App Drawer）
- **自由編輯小工具卡片（長按 600ms）**：
  - 進入編輯模式後卡片縮小至 `96%`、顯示 `#F59E0B` 虛線高亮邊框與 `#FFFFFF 10%` 網格輔助線。
  - 右上角圓形 `×` 移除按鈕、右下角 `S / M / L / XL` 尺寸切換標籤、拖曳卡片交換位置、新增/重置卡片。
- **核心內建卡片**：
  - 導航捷徑 / 地圖卡片（Google 地圖 / Waze / 高德地圖，含快捷目的地）
  - Apple CarPlay / Android Auto 獨立互聯卡片（自動偵測 ZLink / TLink / AutoKit / Headunit Reloaded，亦可在設定手動綁定）
  - 正在播放媒體卡片（Now Playing，透過 `MediaSessionManager` + `NotificationListenerService`）
  - 數位時鐘卡片（`tabular-nums` 等寬數字）
  - 第三方系統 `AppWidgetHost` 小工具載入
- **底部懸浮 Dock 欄 & App Drawer**：長按替換/移除 Dock 圖示；固定保留 App Drawer 按鈕，展開支援搜尋與左右翻頁的應用程式網格。
- **設定頁面**：自動掃描已安裝 App 綁定導航/互聯套件、即時切換網格密度/圓角/字體大小，並提供權限捷徑。

## 編譯與安裝步驟

1. 使用 **Android Studio (Ladybug 2024.2+)** 開啟本專案資料夾 `carlauncher 2`。
2. 等待 Gradle Sync 完成（專案使用 AGP 8.7.3、Kotlin 2.0.21、Compose BOM 2024.12.01、Room 2.6.1、minSdk 26 / targetSdk 35）。
3. 電腦端可直接開啟 `app/src/main/java/com/carlauncher/headunit/ui/preview/CarLauncherPreviews.kt`，使用 Android Studio Compose Preview 檢視四種 Mock Data 預覽畫面。
4. 產生 APK 或直接安裝至車機：
   ```bash
   ./gradlew assembleDebug
   # 或透過 ADB 安裝
   adb install -r app/build/outputs/apk/debug/app-debug.apk
   ```

## 車機必要權限設定

1. **設為預設桌面 (HOME Launcher)**：
   - 安裝後按下車機「Home 鍵」，在系統跳出的選擇視窗中選擇 **DriveOS 車機桌面** → **一律採用**。
   - 或至 App Drawer → **設定** → **設為車機預設桌面**。
2. **授予媒體通知讀取權限（Now Playing 歌名、封面、播放控制必需）**：
   - 至 App Drawer → **設定** → **通知讀取權限** → 開啟 **DriveOS 媒體播放監聽**。
   - 若車機系統隱藏了設定入口，亦可透過 ADB 授權：
     ```bash
     adb shell cmd notification allow_listener com.carlauncher.headunit/com.carlauncher.headunit.service.MediaNotificationListenerService
     ```
3. **（選用）第三方 AppWidget 綁定**：
   - 長按卡片 600ms 進入編輯模式 → **新增卡片** → **系統小工具**，從系統選擇器加入天氣、時鐘等小工具。

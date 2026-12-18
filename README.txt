CHRISTMAS CHAOS — 聖誕大亂鬥
================================

內容
- index.html: 網站主程式
- firebase-config.js: 貼上 Firebase Web App 設定
- firestore.rules: Firestore 測試用規則

目前功能
1. 主持人建立房間及 6 位房間代碼
2. 玩家輸入暱稱及代碼加入
3. 房間 QR Code
4. 即時玩家名單及分數排行榜
5. 命運轉盤：抽玩家及搞笑任務
6. Secret Mission：每位玩家收到私人任務，完成後可領分
7. 反應大考驗：綠燈後按掣，最快者得分
8. 聖誕大亂鬥：聖誕選擇題搶答

啟用多人即時同步（必要）
1. 前往 https://console.firebase.google.com/ 建立 Firebase project。
2. 在 Project settings > Your apps 建立 Web App，複製 Firebase config。
3. 將設定貼入 firebase-config.js，取代 YOUR_... 文字。
4. Firebase Authentication > Sign-in method > Anonymous，啟用 Anonymous。
5. Firestore Database > Create database，建立資料庫。
6. Firestore Rules 貼上 firestore.rules 內容並 Publish。
7. 將整個資料夾內容上載到 GitHub repository，Settings > Pages > Deploy from branch。
8. 開啟 GitHub Pages 網址。主持人建立房間，玩家掃描 QR 或輸入代碼。

重要
- 未設定 Firebase 時只會進入示範模式，無法跨手機同步。
- 目前 Firestore rules 是派對原型的寬鬆規則：任何已登入玩家均可讀寫房間文件。
  只適合短期私人活動，活動後請刪除房間資料或收緊規則。
- 反應時間會受手機網絡及裝置時鐘影響，適合派對娛樂，不適合正式競賽。
- Secret Mission 只會在玩家自己的介面顯示，但目前原型使用整個房間文件同步；
  如需嚴格保密，正式版應改用獨立玩家文件及更嚴格 Firestore Rules。

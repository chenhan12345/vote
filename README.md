# 課堂 QR Code 即時投票與簡答互動系統（GitHub Pages + Firebase）

一套零後端、免打包編譯的單檔課堂互動網頁應用程式，專為教室 16:9 大螢幕投影與學生手機／iPad 掃碼即時作答設計。

- **本機模擬模式**：尚未填入 Firebase 設定碼時，直接用瀏覽器打開 [`index.html`](./index.html) 即可進入「左側老師控制＋右側手機模擬」雙視窗即時體驗所有功能。
- **正式上線模式**：於 `index.html` 填入 `DEFAULT_FIREBASE_CONFIG` 並推送至 GitHub Pages 後，老師與學生皆**無需重複輸入任何設定**，掃一次 QR Code 即可整堂課一碼到底。

---

## 逐步上線與資安防線指南

### 步驟 1：建立 Firebase 免費 Spark 方案專案
1. 使用個人 Gmail 登入 [Firebase Console](https://console.firebase.google.com/)。
2. 點選「新增專案」，輸入專案名稱（例如 `classroom-vote`）。
3. 維持 **Spark 免費方案**（**不綁定信用卡**，即具備天然停損線：同時 **100 人在線**、**1 GB** 儲存空間、**10 GB／月** 流量；本系統亦已內建 `🛑 結束本節課` 與切背景／閒置自動斷線保護）。

### 步驟 2：建立 Realtime Database 並發布安全規則
1. 左側選單進入 **Build → Realtime Database** → 點選「建立資料庫」。
2. 資料庫位置選擇 **新加坡（`asia-southeast1`）**，延遲最低。
3. 安全性規則先選「**以鎖定模式啟動（Start in locked mode）**」。
4. 建立完成後切換到「**規則（Rules）**」分頁，依學校需求貼入下方其中一套防禦型規則並按「**發布**」：

#### 範本 1：指定教育網域（如 `@ddjh.tc.edu.tw`）＋房主鎖定＋防灌水長度限制
```json
{
  "rules": {
    ".read": false,
    ".write": false,
    "usage_logs": {
      "$logId": {
        ".write": "auth !== null && auth.token.email_verified === true && auth.token.email.endsWith('@ddjh.tc.edu.tw') && !data.exists()"
      }
    },
    "rooms": {
      "$roomId": {
        "config": {
          ".read": true,
          ".write": "auth !== null && auth.token.email_verified === true && auth.token.email.endsWith('@ddjh.tc.edu.tw') && (!data.exists() || data.child('ownerUid').val() === auth.uid)",
          "question": { ".validate": "newData.isString() && newData.val().length <= 500" },
          "imageData": { ".validate": "!newData.exists() || (newData.isString() && newData.val().length <= 350000)" }
        },
        "responses": {
          ".read": "auth !== null && root.child('rooms').child($roomId).child('config').child('ownerUid').val() === auth.uid",
          "$deviceId": {
            ".read": true,
            ".write": "root.child('rooms').child($roomId).child('config').child('status').val() === 'open'",
            "seatNo": { ".validate": "!newData.exists() || (newData.isString() && newData.val().length <= 20)" },
            "answer": { ".validate": "newData.isString() && newData.val().length <= 200" }
          }
        }
      }
    }
  }
}
```

#### 範本 2：嚴格白名單制（`/allowlist/$uid === true`，不限網域）
若不想限制網域，可改在資料庫根節點手動新增 `allowlist/<老師UID>: true`，並使用以下規則：
```json
{
  "rules": {
    ".read": false,
    ".write": false,
    "allowlist": {
      "$uid": { ".read": "auth !== null && auth.uid === $uid" },
      ".write": false
    },
    "usage_logs": {
      "$logId": {
        ".write": "auth !== null && root.child('allowlist').child(auth.uid).val() === true && !data.exists()"
      }
    },
    "rooms": {
      "$roomId": {
        "config": {
          ".read": true,
          ".write": "auth !== null && root.child('allowlist').child(auth.uid).val() === true && (!data.exists() || data.child('ownerUid').val() === auth.uid)",
          "question": { ".validate": "newData.isString() && newData.val().length <= 500" },
          "imageData": { ".validate": "!newData.exists() || (newData.isString() && newData.val().length <= 350000)" }
        },
        "responses": {
          ".read": "auth !== null && root.child('rooms').child($roomId).child('config').child('ownerUid').val() === auth.uid",
          "$deviceId": {
            ".read": true,
            ".write": "root.child('rooms').child($roomId).child('config').child('status').val() === 'open'",
            "seatNo": { ".validate": "!newData.exists() || (newData.isString() && newData.val().length <= 20)" },
            "answer": { ".validate": "newData.isString() && newData.val().length <= 200" }
          }
        }
      }
    }
  }
}
```
*(若採用範本 2，請同步將 `index.html` 中 `AUTH_POLICY.mode` 改為 `"allowlist"`。)*

### 步驟 3：開啟 Authentication Google 登入與授權網域
1. 左側選單進入 **Build → Authentication** → 點選「開始使用」。
2. 在 **Sign-in method** 中啟用 **Google** 登入提供者（設定專案支援電子郵件後儲存）。
3. 切換到 **Settings → 授權網域（Authorized domains）** → 點選「新增網域」，加入您的 GitHub Pages 網域（例如 `<您的帳號>.github.io`）。

### 步驟 4：將 `firebaseConfig` 寫入 `index.html` 並部署到 GitHub Pages
1. 在 Firebase Console 左上角 **專案設定（齒輪圖示）→ 一般 → 您的應用程式**，點選網頁圖示 `</>` 註冊一個 Web 應用程式，取得 `firebaseConfig` 物件。
2. 打開 [`index.html`](./index.html)，找到頂端的 `const DEFAULT_FIREBASE_CONFIG = { ... };`，將貼上真實金鑰與 `databaseURL`。
3. Push `index.html` 與 `README.md` 到您的 GitHub 儲存庫，於 **Settings → Pages** 啟用 `main` 分支部署即可上線。
   - ⚠️ **資安鐵律：嚴禁將 Firebase Admin SDK 私鑰（`serviceAccountKey.json`）上傳至 GitHub 公開儲存庫！** 瀏覽器端只需使用公開的 `firebaseConfig`，安全性完全由 Realtime Database Security Rules 把關。

### 步驟 5：鎖定 API Key 網域白名單（防止盜用額度）
1. 前往 [Google Cloud Console](https://console.cloud.google.com/)，確認上方已選擇同一個 Firebase 專案。
2. 進入 **API 和服務 → 憑證（Credentials）**。
3. 找到名為 `Browser key (auto created by Firebase)` 的 API Key，點選編輯。
4. 在「**應用程式限制**」選擇 **網站（HTTP 參照網址）**，新增允許的網址格式：
   - `https://<您的帳號>.github.io/*`
5. 儲存設定後，其他人即使複製您的 `apiKey`，也無法在其他網域呼叫您的 Firebase 服務。

---

## 網址自動分流說明
- **老師投影管理端**：`https://<您的帳號>.github.io/<repo>/`（無 `?room=` 參數）
- **學生手機作答端**：`https://<您的帳號>.github.io/<repo>/?room=A1B2`（掃描老師端 QR Code 自動帶入）

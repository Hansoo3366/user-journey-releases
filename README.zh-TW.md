<!-- locale: zh-TW | source_locale: ko -->

# User Journey

[English](README.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [简体中文](README.zh-CN.md) · **繁體中文**

只要輸入網站首頁網址，就能讓 AI 訪客（人物誌）開啟真實瀏覽器模擬操作，量測使用者能否順利找到目標頁面與所需資訊的 macOS 桌面軟體。應用程式會記錄成功率、首次點擊命中率、卡關位置與每一步的判斷理由，並整理為視覺化結果與 A4 PDF 報告。

> **發布說明：** 此儲存庫 **僅提供安裝檔下載**，不公開原始碼。  
> **介面語言提醒：** 目前應用程式介面與匯出的 PDF 報告皆為韓文。

---

## 下載與安裝

請至 [**最新版本（GitHub Releases）**](https://github.com/Hansoo3366/user-journey-releases/releases/latest) 下載 `.dmg` 安裝檔。

### macOS（Apple Silicon · macOS 12 以上）

1. 開啟 `User.Journey_<版本>_aarch64.dmg`，將 **User Journey.app** 拖曳至 **應用程式（Applications）** 資料夾。
2. 由於安裝檔尚未經過 Apple 公證（Notarization），首次啟動時 macOS Gatekeeper 會顯示「已損毀」並阻擋開啟。請在終端機執行一次下列指令解除隔離屬性：

```sh
xattr -cr "/Applications/User Journey.app"
```

- **尚未支援的環境：** 目前暫未提供 Intel Mac 與 Windows 安裝檔。

---

## 使用前準備

- **瀏覽器：** 電腦須已安裝 **Google Chrome** 或 **Microsoft Edge（120 以上）**。
- **AI API 金鑰：** 需要 Anthropic（Claude）、Google（Gemini）或 OpenAI 的 API 金鑰。於應用程式引導畫面或設定中輸入，金鑰僅加密儲存於 macOS 鑰匙圈。
  - 預設探索模型為 `Claude Opus 5.5`，可在設定中切換為 Gemini 或 OpenAI 模型。
  - **資訊查找的語意判定** 與 **網站內容檢查** 目前固定使用 Anthropic（`Claude Sonnet 5.5`）。

---

## 使用方式

1. 首次啟動應用程式時，輸入待測網站的首頁網址（例如 `https://www.example.com`）。
2. 在下一個引導步驟中輸入 AI 供應商 API 金鑰（亦可略過，稍後在設定中補填）。
3. 前往 **新增測試** 建立情境：
   - 選擇 **頁面尋找**（抵達目標網址）或 **資訊查找**（摘錄頁面原文佐證並作答），並指定內建人物誌（4 組一般 + 2 組無障礙：螢幕報讀軟體、聽障使用者）或自訂人物誌。
4. 確認預估時間與費用後啟動測試。執行期間可即時監看瀏覽器畫面，結束後可於結果畫面檢視細節或匯出 A4 PDF 報告。

---

## 量測項目

- **雙模式探索：** 每個情境皆同時執行 **允許使用搜尋** 與 **僅用選單導覽** 兩種模式，依設定重複次數跑完（預設 2 次，共 4 次探索）。
- **真人耗時耐心上限：** 為排除模型回應時間波動的干擾，系統依操作累加模擬真人耗時（新頁面 8 秒、點擊 2 秒、輸入搜尋關鍵字 6 秒等），超過人物誌耐心上限（約 1、3 或 6 分鐘）即記為放棄。
- **指標與回放：** 提供成功率、目標頁到達率、首次點擊命中率、路徑效率、點擊數中位數、卡關位置、路徑流向圖，以及逐步螢幕截圖與 AI 思考紀錄。
- **網站內容檢查：** 測試結束後自動檢查已造訪頁面與相關頁面之間的數值矛盾、說明衝突、命名差異與資訊缺漏。

---

## 費用與限制

- **API 費用：** 所有請求皆直接使用您的個人 API 金鑰呼叫，費用由對應供應商計收。以 `Claude Opus 5.5` 執行 1 個情境 × 4 次（2 模式 × 2 重複）約為 **$0.3–$2**，測試後自動執行的網站內容檢查每批約 **$0.20**。開始前會顯示預估費用，實際花費則記錄在 **用量** 頁面。
- **無法探索的頁面：** 需要登入的頁面、設有嚴格反爬蟲／WAF 阻擋的網站，以及出現 CAPTCHA 驗證的頁面無法探索。
- **結果解讀：** AI 訪客並非真實人類，結果適合用來診斷網站資訊架構與文案是否容易尋找，無法取代真實流量統計。

---

## 隱私與本機資料

- 不會將資料傳送至任何開發者伺服器。所有連線皆由您的 Mac 直接連往待測網站與所選 AI 供應商。
- 測試紀錄與螢幕截圖僅儲存在本機資料夾：`~/Library/Application Support/dev.userjourney.desktop/`
- API 金鑰僅存放於 macOS 鑰匙圈，不會寫入匯出的報告檔案。

---

## 回報與字型

- 若有問題或建議，歡迎透過 [GitHub Issues](https://github.com/Hansoo3366/user-journey-releases/issues) 回報。
- 應用程式介面與 PDF 報告採用 [Pretendard](https://github.com/orioncactus/pretendard) 字型（SIL Open Font License 1.1）。

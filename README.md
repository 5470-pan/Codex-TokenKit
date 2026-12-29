# Codex TokenKit v1.9｜Windows x64

三種情境各三次，排除快取用量減少 13.00%，含快取減少 4.51%，累計耗時縮短 11.41%。會議提醒合計慢 3.14 秒。測試結果受快取及重試影響，詳見 BENCHMARK-v1.9.md。

v1.9 保留原本的選檔流程。單頁 PDF 另提供 proof.png 核對圖，只略去完整純白的上下邊界。逐像素驗證補回白邊後與原圖一致，保留完整 p1.png。版面、位置、疑義或未涵蓋內容仍須看完整頁面。保留舊版 review18.py 供回復。

[下載一鍵安裝包](https://github.com/5470-pan/Codex-TokenKit/raw/refs/heads/main/Codex-TokenKit-Windows-x64.zip) · [安裝與更新說明](./安裝及使用說明.txt) · [實測報告](./BENCHMARK-v1.9.md)

v1.9 以 Python 標準函式庫的唯讀日誌分析取代 RTK。安裝及執行都不需要 rtk.exe，不調整防毒、EDR、執行原則或排除清單。舊版 RTK 不會自動刪除。此替代只涵蓋日誌統計，沒有提供 RTK 的其他命令。
 
只處理已獲授權的本機公開資料。不要把公司機密、個資或憑證放入摘要流程。日誌分析程式本身不連網、不改原檔，但工具輸出與對話會依 Codex 帳號規範處理。PDF 會在工作目錄新增 pdf17-* 資料夾，請依公司規定保管或清除。

## 安裝或更新

1. 先確認公司允許使用 Codex、MCP 和套件來源。確認 Codex 已登入後完全關閉。
2. 下載上方 ZIP，在 PowerShell 執行 `Get-FileHash .\Codex-TokenKit-Windows-x64.zip`，比對 [SHA-256](./Codex-TokenKit-Windows-x64.sha256.txt)。請勿使用 GitHub 的原始碼壓縮檔。
3. 解壓至本機短路徑，雙擊 **Install.cmd**。缺少 uv、Python 3.13 時會自動取得。安裝需要網路，下載免登入 GitHub。
4. 等候 **LOCAL 5/5 PASS** 和 **LIVE 5/5 PASS**。每次本機驗收成功會使用一次 Codex 實際對話額度。若未通過，依使用說明查看紀錄，不要關閉防護。
5. 重開 Codex 並建立新對話。更新會保留原有設定。自訂規則與同名工具衝突時請交 IT 處理。

## 平常怎麼用

直接交辦工作，不需指定技能。簡單文字工作直接回答。單一日誌用原生分析。跨檔案工作可一起讀取 token-optimization 和 codex-token-optimizer 指引、統計日誌、以 Headroom MCP 處理長文字、以 cheap-scan1 和 PDFium 查核頁面。例：「請整理今天的產線交接，核對設備異常、更正紀錄與核准單，附代碼及頁碼。」

支援工作目錄下的 UTF-8 .log，含 BOM。辨識行首 INFO、ERROR、WARN、WARNING、FATAL、CRITICAL、DEBUG、TRACE，允許方括號及部分 ISO 時間戳。逐行核對總數、各等級、異常位置與 SHA-256。INFO 不代表業務已成功，仍須核對文字。非 INFO 及部分包含異常關鍵字的 INFO 會列為待查。最多顯示 40 筆、約 6,000 字元。未知、截斷、跨行、空檔或編碼不符時須回查原檔，不能推論沒有異常。讀取時發現檔案大小、時間或識別碼變更會停止。

實際工具選擇受任務、權限和模型影響。完整測試通過不保證每次使用都節省 Token。請留意快取和處理時間的差異。

[資安檢查摘要](./資安檢查摘要.txt) · [82 項相依套件](./DEPENDENCIES.md) · [cheap-scan1 授權](./LICENSE-cheap-scan1.txt) · [舊版 PDF 測試](./PDF-BENCHMARK.md)

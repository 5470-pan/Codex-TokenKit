# Codex TokenKit v1.5｜Windows x64

安裝前請讀 [相依套件授權表](./DEPENDENCIES.md)。PyMuPDF 2.3 採 AGPL v3 或 Artifex 商業授權。請先確認公司允許本機使用及整合方式，無法符合條件時請暫停安裝並洽 IT。自動下載不免除授權義務。請勿轉發整個已安裝環境。

本版不含 RTK 執行檔或 Python 套件。全新安裝需 Windows 系統 curl.exe，從 rtk-ai/rtk 官方 GitHub 下載 RTK OSS 1.4.0，驗證 ZIP 與執行檔 SHA-256。兩份鎖版清單由 uv 從 https://pypi.org/simple 取得或使用其快取。若公司要求內部鏡像，請先洽 IT，勿繞過網路政策。既有安裝沿用原檔並驗證。

供已獲授權的同仁內部使用。下載免登入 GitHub，實際對話驗收仍需登入 Codex。請遵守各元件授權條款，cheap-scan1 為 Codex 改寫版。[原專案標示 MIT](https://github.com/naj2r/claude-econ-paper-template/blob/31b21ac18ba724b08a7e8f79cf2d216fa830b60e/README.md#license)，再散布時請保留[授權聲明](./LICENSE-cheap-scan1.txt)。此授權不涵蓋其他元件。

## [下載一鍵安裝包](https://github.com/5470-pan/Codex-TokenKit/raw/refs/heads/main/Codex-TokenKit-Windows-x64.zip)

1. 點上方連結直接下載。請下載指定 ZIP，避免誤用儲存庫的原始碼壓縮檔。
2. 閱讀 [安裝與更新說明](./安裝及使用說明.txt) 和 [資安檢查摘要](./資安檢查摘要.txt)。用 PowerShell 執行 `Get-FileHash .\Codex-TokenKit-Windows-x64.zip`，與 [SHA-256](./Codex-TokenKit-Windows-x64.sha256.txt) 比對。
3. 確認 Codex 已登入，退出 Codex。解壓縮到本機短路徑，再雙擊 **Install.cmd**。安裝需要網路，缺少 uv 和 Python 3.13 時會自動下載。
4. 等待 **LOCAL 5/5 PASS** 和 **LIVE 5/5 PASS**，重開 Codex 並開新對話。每次執行本機檢查通過後會使用一次真實對話額度。若驗收有誤，請依說明檢查，不要略過公司安全限制。

舊版 v1.1 至 v1.4 原版規則可直接升級。安裝程式會備份原有規則，若已自訂則保留並停止。平時正常交辦即可，依工作自動選用工具。機密、個資與憑證請勿投入壓縮流程。

## 文件與測試資料

- 安裝包內含三個技能、RTK 授權、Headroom 設定與輔助程式、套件版本清單、安裝腳本及授權文件。
- [v1.5 對照報告](./TokenKit-v1.5-對照報告.html) 可下載後用瀏覽器開啟，另有 [12 次對照數據](./TokenKit-v1.5-12次對照.json) 和 [正式帳號驗收紀錄](./正式帳號-v1.5-驗收紀錄.txt)。
- 根目錄另收錄歷史對照報告及驗收資料。測試使用合成資料，結果依工作內容、環境及快取而異。

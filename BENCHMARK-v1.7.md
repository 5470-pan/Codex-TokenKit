# TokenKit v1.7 實測紀錄

## 同一台 Windows x64 電腦的日常工作對照

基準為先前 v1.6 正式帳號的三次 Codex CLI 暫時對話，當時 RTK 已遭拒絕。v1.7 更新後以原提示與相同的合成檔案各跑一次。使用相同的 CLI 工作區權限，沒有在使用者提示中指定工具。時間為對話程序耗時，包含工具等待，不含登入檢查和安裝。每種情境只有一次正式配對，模型、快取、主機負載及重試可能造成差異。

| 情境 | v1.6 總 Token | v1.7 總 Token | v1.6 秒 | v1.7 秒 | 舊快取輸入 | 新快取輸入 |
|---|---:|---:|---:|---:|---:|---:|
| 會議提醒 | 21,294 | 21,303 | 13.74 | 12.54 | 11,392 | 11,392 |
| 設備日誌 | 131,141 | 87,850 | 70.24 | 37.81 | 119,608 | 76,122 |
| 產線交接 | 275,800 | 139,760 | 133.72 | 56.03 | 257,344 | 122,216 |
| 合計 | 428,235 | 248,913 | 217.70 | 106.38 | 388,344 | 209,730 |

總 Token 為輸入加輸出，已包含快取輸入，下降 41.87%。排除快取的輸入再加輸出由 39,891 變成 39,183，下降 1.77%。耗時下降 51.13%。簡單提醒增加 9 Token，主要改善來自日誌和交接。這些數字不等於帳單折扣。隔離開發時的其中一輪為 300,825 Token、130.81 秒，不與正式數字混算。

## 正確性與五項證據

- 提醒保留明天上午十點、三樓會議室及上週出貨報表。日誌逐行核對共 1,371 筆，其中 1,370 筆 INFO 和第 651 行唯一 ERROR，代碼一致。交接正確列出三個編號、14:00 改為 16:30 與核准單第 1 頁。
- 交接對話同一個成功指令讀取 token-optimization 和 codex-token-optimizer 的技能指引並輸出識別資訊，原生日誌分析回傳原檔雜湊、計數及異常原文，cheap-scan1 擷取 PDF 核准編號並產生頁面 PNG，Headroom MCP 成功壓縮、取回及核對原文。這可證明讀取和工具執行，無法直接觀察模型內部推理。簡單工作按需使用，不強制開啟五項。
- 本次交接 Headroom MCP 本身為 4,152 → 4,152 Token，另以可驗證的本機連續重複行合併將 22,578 位元組縮為 606 位元組。未把位元組當作 Token。
- 日誌和交接均曾出現首次 shell 啟動失敗，後續成功的工具證據及總耗時已計入。正式環境與測試包不再執行 RTK，未調整 EDR 或 Windows 規則。
- 隔離測試重用現有 Python 環境，模擬 v1.6 升級及失敗回復。未測試全新、未安裝 Codex 的電腦。請以個別電腦的 LOCAL 和 LIVE 報告為準。

## 安裝程式獨立驗收

另用新產生的隨機編號跑實際交接對話，未併入上方日常比較。五項工具由同一個成功批次啟用。

```text
2026-12-29 14:37:20
Codex live test
PASS cheap-scan1
PASS codex-token-optimizer
PASS Native log
PASS Headroom MCP
PASS token-optimization
Headroom effect: MCP 4151 -> 4151 tokens; local-runs 22578 -> 606 bytes. Original verified.
Task result: PASS
Events: codex-token-optimizer item_6, token-optimization item_6, codex-token-optimizer item_8, token-optimization item_8, cheap-scan1 item_8, Native log item_8, Headroom MCP item_8
Nonzero shell batches (component evidence checked separately): item_2 exit -1
CLI usage: {"input_tokens": 154212, "cached_input_tokens": 138358, "cache_write_input_tokens": 0, "output_tokens": 771, "reasoning_output_tokens": 0}
LIVE 5/5 PASS
```

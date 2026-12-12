# 原始論文與資料放置目錄 (Raw Papers Directory)

請將您要讓 LLM 批次消化的學術論文（如 IEEE、ArXiv、Nature 等 PDF 檔或文字轉檔 Markdown）放入此目錄中。

### 批次消化流程指引：
1. 將一至多篇 PDF 或文字檔丟入此資料夾。
2. 在對話中向 Agent 下達指令（例如：「*請幫我批次消化 raw/papers 底下的論文*」）。
3. Agent 將會：
   - 提取論文研究成果與實驗數據。
   - 與現有維基頁面（`wiki/`）比對，自動補充新進展、標記衝突或極限刷新。
   - 同步更新 `wiki/index.md` 與 `wiki/log.md`。
   - 輸出本次批次匯入的變更清單報告。

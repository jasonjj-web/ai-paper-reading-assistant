# ai-paper-reading-assistant
# 📚 專屬學術論文閱讀助理（RAG 個人知識庫）

本專題運用生成式 AI 與檢索增強生成（RAG）技術，解決閱讀多篇學術 PDF 文獻時「篇幅過長、難以快速交叉比對重點與出處」的問題。

## 系統架構與資料流
1. **文件解析（`pypdf`）**：逐頁讀取 `docs/` 內的 PDF 文獻，保留檔名與頁碼 metadata。
2. **重疊切塊（Chunking with Overlap）**：以 700 字元為單位、重疊 120 字元切分段落，避免語意在邊界被截斷。
3. **向量化與索引（`gemini-embedding-001` + `FAISS`）**：將段落轉為正規化向量並建立餘弦相似度索引。
4. **檢索與生成（`gemini-2.5-flash`）**：依據使用者問題檢索 Top-K 相關片段，透過嚴格 System Instruction 限制模型僅依據檢索原文作答並標註 `[檔名, 第X頁]`。
5. **互動介面（`Gradio`）**：提供網頁端問答介面，並同步顯示檢索到的原始文獻片段供人工核對。

## 專案目錄結構
- `docs/`：存放測試用學術文獻 PDF
- `notebooks/rag_assistant.ipynb`：完整 Colab 實作程式碼
- `assets/demo.png`：Gradio 介面操作截圖

## 操作畫面展示
![Gradio Demo](assets/demo.png)

## 已知限制與未來改進方向
- **掃描版 PDF 限制**：目前僅支援可選取文字的 PDF，未來可整合 OCR 處理掃描影像文獻。
- **混合檢索優化**：未來可加入關鍵字檢索（BM25）與向量檢索並行的 Hybrid Search，提升專有名詞與縮寫的命中率。

# NLP 自然語言處理 (115 S1) - 課程專案

本專案為 NLP 課程開發環境與實作練習區。

---

## 開發者資訊 (Developer Info)
* **學號**：[U12627901]
* **姓名**：[黃章盛]

## 硬體與環境狀態 (Environment Setup)
* **PyTorch 執行環境**：[Windows CPU]

---

## 課程任務清單 (Task Checklist)

### Week 2：開發環境與專案架構初始化
請在完成下列任務後，將 `[ ]` 改為 `[x]`：
- [x] 成功建立 GitHub 帳號並 Clone 本專案至本機端。
- [x] 成功建立 `.venv` 虛擬環境，並透過 `.gitignore` 隱藏底層檔案。
- [x] 成功於虛擬環境內安裝通用套件清單 (`requirements.txt`) 與專屬硬體版本的 PyTorch。
- [x] 更新本 README 文件，填寫學號、姓名與 PyTorch 環境狀態。
- [x] 成功使用 Git 完成 `commit` 並 `push` 同步至 GitHub 雲端。

### Week 4 / 8：PDF 資料輸入與前處理
- [x] 三個斷言 (1-A、1-B、1-C) 都顯示 [Success]
- [x] Notebook (`notebooks/01_Data_Ingestion.ipynb`) 已存檔，保留輸出結果
- [x] `metrics.json` 在專案根目錄
- [x] `AI_USAGE.md` 的 Week 04/08 段落已填寫
- [x] `requirements.txt` 已新增 `docling` 與 `matplotlib`
- [x] `.gitignore` 已設定忽略 PDF、大量 JSON 與 MD 檔案
- [x] 在 GitHub 網頁上打開 notebook，看得到儀表板

### Week 9：期中評量 (Midterm Assessment)

Teacher instructions: [`week09_midterm.md`](reports/instructions/week09_midterm.md).

**Midterm does not require a Git Tag or Release.** Submit by Commit & Push. The teacher states a deadline of **2026-11-06 11:50 (Asia/Taipei)** and grades the version available at that time. Later updates need the teacher's acceptance.

- [x] `DATA_REPORT.md` sections 1–5 drafted; section 3.4 includes verification codes.
- [x] Images are stored in `reports/figures/`; three Compare images and the dashboard were visually checked locally.
- [x] `AI_USAGE.md` includes the Week 09 record.
- [x] `notebooks/09_midterm_chunks.ipynb` is saved with execution outputs.
- [x] Student has read and confirmed the AI-assisted explanations.
- Submission method: Commit & Push the report, figures, AI log, and selector notebook, then check their display on GitHub. No `v0.5-midterm` tag or Release is needed.

### Midterm review status

- Use `notebooks/01_Data_Ingestion.ipynb` for the ingestion work. Its saved run reuses existing Docling Markdown, reruns cleaning, chunking, metrics, and the dashboard, and does not claim a new PDF conversion.
- `01_Data_Injestion.ipynb` is an optional compatibility copy with the old spelling.
- Assigned chunks use SEED `1106`, with verification codes `7c7d73b6` and `ce165359`.
- Teacher reference evidence: `reports/figures/teacher_metrics_reference.jpg`; cleaned values 270.5, 100%, 0, and about 5.06. Own metrics remain unchanged.
- `reports/prepare_midterm.py` generates optional rendered previews under `reports/source_previews/`. It does not replace the submission images in `reports/figures/`.
- Earlier checkpoints were pushed before the deadline. The time of the latest correction does not establish that it was part of the version graded at 11:50.

---

### Week 10：關鍵字檢索 vs 語意檢索
- [x] 完成 `notebooks/10_setup.ipynb`（路徑設定、`.gitignore`、`requirements.txt`、載入 `models/bge-small-zh-v1.5`、預計算向量）
- [x] 完成 `notebooks/10_vector_similarity.ipynb` 全部 7 個 `TODO` 與 3 題反思並保留輸出
- [x] 產生 `week10_retrieval_comparison.json`（327 個 chunks；`hit@3`：TF-IDF `0.40`、BM25 `0.50`、Dense `0.80`）
- [x] 更新 `AI_USAGE.md`（Week 10 段落）

### Week 12: Chunking Strategies & Vector Index
- [x] 完成 `notebooks/12_vector_indexing.ipynb` 全部 `TODO` 與 3 題反思並保留輸出
- [x] 加入 `src/rechunk_v2.py` 並產生 `data/processed_v2/`（策略 D：264 個 chunks）與向量索引 `data/embeddings/week12_v2_emb.npy`
- [x] 產生 `week12_retrieval_eval.json`
- [x] 更新 `.gitignore`（忽略 `data/processed_v2/`、`data/processed_v2_800/`、`data/embeddings/`）與 `AI_USAGE.md`（Week 12 段落）

| 策略 | chunks | hit@1 | hit@3 | hit@5 | 前3名總字數(中位數) | 前5名總字數(最大) |
|---|---:|---:|---:|---:|---:|---:|
| A 第8週 | 327 | 0.67 | 0.75 | 0.79 | 881 | 13451 |
| B 固定長度+重疊 | 808 | 0.38 | 0.67 | 0.83 | 1500 | 2500 |
| C 依條文(無標題) | 264 | 0.50 | 0.67 | 0.83 | 708 | 2015 |
| D 依條文+標題 | 264 | 0.54 | 0.71 | 0.88 | 709 | 1832 |

### Week 13 & 14: API Key Setup, RAG Pipeline & Streamlit App
- [x] 建立 `.env`（已於 `.gitignore` 忽略）並完成 `notebooks/13_api_check.ipynb` 產生 `week13_api_check.json`
- [x] **檢索 R**：`retrieve`，使用第 12 週的索引（策略 D）取前 5 名
- [x] **組合提示 A**：`build_prompt`，只送中文 `embed_text`
- [x] **生成 G**：Groq `openai/gpt-oss-120b`，引用條號、找不到就說找不到
- [x] **11 題測試**：答對 **5 / 8**，校規沒有時說找不到 **3 / 3**（結果存於 `week14_rag_results.json`）
- [x] **自己出 3 題並親自查證**（2 題正確、1 題正確回答找不到）
- [x] （自學，12/27 前）Streamlit 網頁介面 `app/app.py`（已加入學號/姓名、3 個範例問題按鈕、`top-k` 滑桿）

執行 Streamlit 介面方式（專案根目錄、啟動 `.venv`）：
```bash
streamlit run app/app.py
```

---

### Week 15: Final Technical Challenge Report
- [x] 完成 `notebooks/15_final_questions.ipynb`（`SEED: MAPLE699`、驗證碼 `12808748`）並產生 `week15_final_questions.json`
- [x] 使用 `find()` 親自查證兩題指定問題並完成 `FINAL_REPORT.md` 第 1–5 節
- [x] 更新 `AI_USAGE.md`（Week 15 段落）

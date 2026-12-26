# SOP：每日 OOO 故障房報表處理

**Owner:** 房務組（待確認） | **Last Updated:** 2026-12-26 | **Review Cadence:** 每月（部門檢視會議）

## Purpose
每日將房務組轉寄的 T114「Out of Order by Reason」報表，轉為可比對的房號明細與月度歷史檔，掌握故障房數量、原因分類與每日增減。

## Scope
- **包含：** 每日報表解析、原因分類、與前一日比對、歷史檔與月報 Excel 產出。
- **排除：** 報表原始資料的產生（由 PMS 系統出具）、維修工單的派工與結案。

## RACI Matrix
| Step | Responsible | Accountable | Consulted | Informed |
|------|------------|-------------|-----------|----------|
| 1. 取得報表 PDF | 處理人員 | 房務主管 | — | — |
| 2. 執行分類 | 處理人員 | 房務主管 | 工程組（未分類項目） | — |
| 3. 建立歷史檔 | 處理人員 | 房務主管 | — | — |
| 4. 核對與異常處理 | 處理人員 | 房務主管 | 工程組、前檯 | 房務經理 |

## Process Flow
```
房務組寄出信件（主旨：轉寄: MMMDD OOO）
        ↓
取得 T114 PDF 附件 → 報表日期 = 主旨日期 − 1 天
        ↓
classify_ooo.py 解析與分類 → ooo_result.json
        ↓
build_history.py 建立當日檔與月檔
        ↓
核對摘要輸出 ──→ 有未分類項目? ──是──→ 人工判定 → 補關鍵字 → 重跑
        ↓否
歸檔（ooo/history/YYYY-MM/）
```

## Detailed Steps

### Step 1: 取得報表
- **Who**：處理人員
- **When**：每日房務組信件到達後
- **How**：下載 PDF 附件，確認主旨日期。報表日期為主旨日期的前一天。
- **Output**：T114 PDF 檔

### Step 2: 解析與分類
- **Who**：處理人員
- **When**：Step 1 完成後
- **How**：執行 `python3 ooo/classify_ooo.py <報表.pdf> --json <結果.json>`。程式以 `pdftotext -layout` 讀取文字層，需先確認系統已安裝 pdftotext。原因依備註文字分為：維修/工程（含子類）、預關/預進、內部使用、清潔保養、晚退、活動佈置、未分類。
- **Output**：ooo_result.json

### Step 3: 建立歷史檔
- **Who**：處理人員
- **When**：Step 2 完成後
- **How**：執行 `python3 -I ooo/build_history.py <結果.json>`。程式會自動比對前一份報表，並產出當日明細、差異、JSON、月摘要與月 Excel。
- **Output**：`ooo/history/YYYY-MM/` 內各檔案

### Step 4: 核對摘要
- **Who**：處理人員
- **When**：Step 3 輸出後
- **How**：檢查終端機輸出的一行摘要：OOO 數、未來預排數、新增／解除／持續房數。與現場或工程組的記錄做抽樣比對。若有「未分類」，依備註人工判定，必要時請工程組確認。
- **Output**：核對紀錄（格式待確認）

### Step 5: 歸檔與分享
- **Who**：處理人員
- **When**：Step 4 通過後
- **How**：確認當月 `summary.csv` 與 `OOO_YYYY-MM.xlsx` 已更新。提交至 repo 的時機與方式待確認。
- **Output**：當月 Excel 與摘要

## Exceptions and Edge Cases
| Scenario | What to Do |
|----------|-----------|
| 備註含「未發霉」等否定詞 | 程式會先移除否定詞再分類，不誤判為霉味 |
| 備註同時含維修與狀態字眼（如「預關」「晚退」） | 歸為狀態類別，維修不計 |
| 多項目備註（1. 2. 編號） | 逐項判斷，取第一個命中的維修子類 |
| 未來預排（起始日晚於報表日） | 計入「未來預排」，不計入當日 OOO |
| 前一份報表不是前一天（中間有缺漏） | 連續天數依日曆天數推算，首日無基準時記為 1 |
| 出現「未分類」 | 人工判定，並補充分類關鍵字到 classify_ooo.py 後重跑 |
| 同一房號多筆記錄 | 優先採用當日生效的記錄；備註合併顯示 |

## Metrics
| Metric | Target | How to Measure |
|--------|--------|----------------|
| 未分類筆數 | 0 | 摘要輸出或月摘要「未分類」欄 |
| 當日報表處理完成時間 | 待確認 | 信件到歸檔的時間差 |
| 每日 OOO 總計與前日差異的核對通過率 | 待確認 | 抽樣核對紀錄 |

## Related Documents
- `ooo/README.md`（歷史報表格式說明）
- `ooo/classify_ooo.py`（分類關鍵字定義）
- `ooo/build_history.py`（歷史檔產出邏輯）

## Open Items（待確認）
1. 流程負責人（審閱週期已確認為每月部門檢視會議）。
2. 處理人員與工程組的參與方式。
3. 歷史檔是否提交至 repo。
4. Step 4 核對紀錄的格式與目標值。

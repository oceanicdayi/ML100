# ML100

機器學習學習紀錄與練習專案。

## 目前狀態

此倉庫目前為**初始狀態**，尚未放入程式碼或每日練習檔案。  
現有內容僅有本 README，適合作為後續 ML 學習筆記、作業與實驗的起點。

| 項目 | 說明 |
|------|------|
| 倉庫名稱 | `ML100` |
| 遠端位置 | [github.com/oceanicdayi/ML100](https://github.com/oceanicdayi/ML100) |
| 主要分支 | `main` |
| 現有檔案 | `README.md` |

## 專案定位

`ML100` 通常對應 **機器學習百日馬拉松** 類型的學習路徑：以約 100 天為單位，系統練習資料處理、特徵工程、傳統機器學習與深度學習。

本專案預期用途：

- 存放每日／每週練習（如 Jupyter Notebook）
- 整理資料前處理與特徵工程筆記
- 記錄模型實驗結果與心得

## 建議學習模組（參考）

若依常見 ML100 課程架構，可大致分為：

1. **資料清理與前處理** — 缺值、異常值、資料型態轉換  
2. **特徵工程** — 編碼、標準化、特徵篩選與組合  
3. **監督式學習基礎** — 回歸、分類、評估指標、訓練／測試切分  
4. **進階模型** — 決策樹、隨機森林、梯度提升等  
5. **非監督式學習** — 分群、降維  
6. **深度學習入門** — 神經網路基礎與實作（如 Keras / PyTorch）

## 建議目錄結構

之後開始練習時，可採用類似結構：

```text
ML100/
├── README.md
├── requirements.txt          # Python 依賴
├── notebooks/                # 每日／主題練習
│   ├── day001_xxx.ipynb
│   └── ...
├── data/                     # 資料集（大型檔案建議用 .gitignore）
├── src/                      # 可重用的函式與工具
└── notes/                    # 文字筆記與心得
```

## 建議技術棧

| 類別 | 常見工具 |
|------|----------|
| 語言 | Python 3 |
| 資料處理 | NumPy、Pandas |
| 視覺化 | Matplotlib、Seaborn |
| 機器學習 | scikit-learn |
| 深度學習 | Keras / TensorFlow 或 PyTorch |
| 環境 | Jupyter Notebook / JupyterLab |

安裝依賴範例（待新增 `requirements.txt` 後）：

```bash
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

## 如何開始使用

1. Clone 本倉庫  
2. 建立虛擬環境並安裝套件  
3. 在 `notebooks/` 依主題或日期新增練習  
4. 將大型資料放在 `data/`，並避免 commit 敏感或過大的檔案  

```bash
git clone https://github.com/oceanicdayi/ML100.git
cd ML100
```

## 後續可補充

當專案開始累積內容後，建議在 README 持續更新：

- [ ] 實際使用的 Python 版本與套件清單  
- [ ] 已完成的天數／主題進度表  
- [ ] 重要 notebook 的目錄連結  
- [ ] 資料來源與授權說明  

---

> **說明：** 本 README 依倉庫名稱與目前空白狀態整理，方便快速了解專案用途與建議方向。實際進度會隨你加入的練習檔案而演進。

# ML100

機器學習百日馬拉松學習倉庫——用來記錄、整理與練習 **100 天機器學習** 相關的筆記、程式與專案。

> **目前狀態**：此 repo 剛建立，尚無課程程式或筆記內容；本文件說明專案定位與建議結構，方便後續逐步補齊。

## 專案是什麼？

`ML100` 對應常見的「機器學習百日馬拉松」自學路線：以約 100 天為節奏，從資料科學基礎走到經典機器學習，再到非監督式學習與深度學習實作。

本倉庫的用途是：

- 存放每日／每階段的練習程式（多半為 Jupyter Notebook）
- 整理學習筆記與重點摘要
- 管理作業、小專案與 Kaggle 相關實驗
- 作為個人學習進度的版本紀錄

## 建議學習範圍（參考）

依常見百日馬拉松里程碑，可大致分為：

| 階段 | 主題 | 重點 |
|------|------|------|
| 1 | 資料清理與前處理 | 缺失值、異常值、資料型態轉換 |
| 2 | 特徵工程 | 編碼、縮放、特徵組合與選取 |
| 3 | 經典機器學習模型 | 迴歸、分類、集成方法 |
| 4 | 模型調參 | 交叉驗證、超參數搜尋 |
| 5 | 非監督式學習 | 分群、降維 |
| 6 | 深度學習基礎 | 神經網路概念與實作入門 |
| 7 | Keras / 深度學習應用 | MLP、CNN 等實作 |

實際進度與目錄可依你的課程版本調整。

## 建議目錄結構

專案成長後，建議可採用類似結構：

```text
ML100/
├── README.md                 # 專案說明（本檔）
├── notes/                    # 文字筆記、重點整理
├── notebooks/                # 每日／每單元練習
│   ├── 01-data-cleaning/
│   ├── 02-feature-engineering/
│   ├── 03-ml-models/
│   └── ...
├── projects/                 # 較完整的小專案或期末實作
├── data/                     # 本機資料（通常不提交大型原始資料）
└── requirements.txt          # Python 依賴（建立後再補）
```

## 環境建議

開始寫程式前，建議準備：

- Python 3.10+
- Jupyter Notebook / JupyterLab（或 VS Code / Cursor 的 notebook 支援）
- 常見套件：`numpy`、`pandas`、`matplotlib`、`scikit-learn`；深度學習階段再加 `tensorflow` / `keras` 或 `pytorch`

建立虛擬環境範例：

```bash
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -U pip
# 之後再依 requirements.txt 安裝
```

## 目前倉庫內容

| 項目 | 說明 |
|------|------|
| `README.md` | 專案說明（目前唯一檔案） |
| 程式碼 / 筆記 | 尚未加入 |

## 接下來可以做什麼？

1. 依學習進度建立 `notebooks/`、`notes/` 等資料夾  
2. 補上 `requirements.txt`（或 `environment.yml`）  
3. 把每日練習與作業 commit 進來，用 PR／分支管理較大的單元  
4. 在本 README 更新「進度總覽」與各階段連結  

## 授權與用途

此倉庫預設作為個人學習與練習用途。若之後要公開分享筆記或作業解答，請留意課程／資料集的授權與使用條款。

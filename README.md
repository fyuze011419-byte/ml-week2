# 資料分析與降維：EDA、PCA、t-SNE、UMAP

課堂練習。先學會認識資料，再用三種降維方法把看不見的高維資料畫成 2D 圖。

> 教材 notebook 由授課老師提供，參數修改、實驗與下方觀察為我的練習內容。

| 檔案 | 資料 | 我改了什麼 |
|---|---|---|
| `00_warmup_stock_charts.ipynb` | Yahoo Finance 股價 | 照教材執行（Tesla、Nvidia） |
| `00_EDA_intro_penguins.ipynb` | 企鵝 344 隻 | 照教材執行 |
| `01_PCA_intro_penguins.ipynb` | 企鵝，4 個測量值 | 加做「不標準化」的比較 |
| `02_tSNE_breast_cancer.ipynb` | 乳癌腫瘤 569 筆，30 個特徵 | perplexity 改 50、random_state 改 7 |
| `03_UMAP_and_comparison_digits.ipynb` | 手寫數字 1797 張，64 個像素 | min_dist 改 0.5；比較圖拿掉顏色 |

## 暖身：用程式畫股價圖

### Tesla 和 Nvidia，誰漲得多？

<img src="results/stock_compare.png" alt="Tesla與Nvidia股價比較" width="600">

把第一天都當成 100，價位不同的股票就能公平比較。2026-11-23 到 12-21，Tesla 上漲約 1.6%，Nvidia 下跌約 14%。Tesla 單日漲最多的是 11-27，漲 5.2%。

圖上最後一天（12-22）是美股剛開盤時抓的，還不是收盤價，所以沒有拿來計算。

## 一、EDA：先認識資料

### 三種企鵝的體重

<img src="results/eda_boxplot.png" alt="三種企鵝的體重盒鬚圖" width="500">

刪掉 11 筆有缺值的資料後剩 333 隻。Gentoo 明顯比另外兩種重；另外，Chinstrap 只出現在 Dream 島，Gentoo 只出現在 Biscoe 島。

## 二、PCA：標準化很重要

### 有標準化（左）和沒標準化（右）

<img src="results/pca_standardize.png" alt="標準化與不標準化的PCA比較" width="850">

| | PC1 | PC2 | 兩者合計 |
|---|---|---|---|
| 有標準化 | 68.8% | 19.3% | 88.2% |
| 沒標準化 | 99.99% | 0.01% | 100% |

沒標準化看起來保留了 100% 的資訊，其實是假象：體重的數字比其他欄位大很多，PC1 幾乎就等於體重（權重 1.00），其他三個測量值都被忽略。結果 Adelie 和 Chinstrap 混在一起；標準化後三種企鵝分得比較開，但 Adelie 和 Chinstrap 的交界還是有些重疊。

## 三、t-SNE：圖會隨參數改變

### 同一份資料，三種 perplexity

<img src="results/tsne_perplexity.png" alt="不同perplexity的t-SNE比較" width="850">

橘色是良性、藍色是惡性。形狀和鬆緊會隨 perplexity 改變，但良性和惡性大致分成兩區這件事沒有變。還是有少數藍點混在橘色裡，所以不能只看圖下診斷。

## 四、UMAP：把 64 維的手寫數字畫出來

### UMAP（顏色是真正的數字）

<img src="results/umap_digits.png" alt="UMAP手寫數字" width="600">

大多數數字各自成群，但不是完美的 10 群：數字 1 分成好幾塊，9 也有一部分離開主群。

### 拿掉顏色後，還看得出分群嗎？

<img src="results/no_color_compare.png" alt="PCA、t-SNE、UMAP不上色比較" width="850">

這張圖故意不用顏色，圖上方「colors = digit」是教材原本的標題。PCA 幾乎看不出分群，t-SNE 和 UMAP 不用答案也看得出一塊一塊的結構。

## 三種方法比較

| | PCA | t-SNE | UMAP |
|---|---|---|---|
| 類型 | 線性 | 非線性 | 非線性 |
| 適合 | 看整體結構、前處理 | 看分群 | 看分群、資料量大 |
| 每次結果 | 相同 | 會因種子改變 | 會因種子改變 |
| 要小心 | 單位不同要先標準化 | 群的大小和距離不能解讀 | 距離只能參考 |

## 如何執行
用 Google Colab 開啟，由上往下執行。股價是即時抓取，不同日期執行的結果會不同。

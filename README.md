Word → R Markdown 練習文件
================

**練習目標**：將 Word 的標題、粗體、編號、表格與 R 程式碼轉成可執行的
`.Rmd`

## 使用說明

請先直接在這份 Word
文件中練習修改文字、粗體、編號與程式碼。完成後，將文件另存為
`.docx`，再交給 ChatGPT 協助轉換成 R Markdown。

## 1. 研究目的

本練習示範如何使用 R 語言進行簡單的基因表現資料整理與視覺化。

**主要目的**：比較 **Control** 與 **Treatment**
兩組樣本的基因表現量，並產生圖表與摘要表格。

## 2. 分析流程

1.  載入 R 套件與示範資料。
2.  檢查資料欄位與缺失值。
3.  計算每個基因在兩組中的平均表現量。
4.  繪製基因表現長條圖。
5.  輸出摘要表格。

## 3. 示範資料

下表為虛構的基因表現資料。每一列代表一個基因，每一組包含三個樣本。

| Gene  | Control_1 | Control_2 | Control_3 | Treat_1 | Treat_2 | Treat_3 |
|:------|:---------:|:---------:|:---------:|:-------:|:-------:|:-------:|
| TP53  |    8.2    |    8.5    |    8.1    |   9.1   |   9.4   |   9.2   |
| BRCA1 |    7.4    |    7.6    |    7.5    |   8.0   |   8.2   |   8.1   |
| MKI67 |    5.1    |    5.3    |    5.2    |   7.2   |   7.5   |   7.4   |
| ESR1  |    9.0    |    8.8    |    9.1    |   6.8   |   6.9   |   6.7   |
| EGFR  |    4.5    |    4.7    |    4.6    |   6.0   |   6.2   |   6.1   |

## 4. R 程式碼

以下程式碼依照原文件邏輯整理為可執行的 R Code Chunks。執行前請確認已安裝
`ggplot2`、`dplyr`、`tidyr`、`knitr` 與 `rmarkdown` 套件。

### 4.1 載入套件與建立示範資料

``` r
# Load packages
library(ggplot2)
library(dplyr)
library(tidyr)

# Create example data
expr <- data.frame(
  Gene = c("TP53", "BRCA1", "MKI67", "ESR1", "EGFR"),
  Control_1 = c(8.2, 7.4, 5.1, 9.0, 4.5),
  Control_2 = c(8.5, 7.6, 5.3, 8.8, 4.7),
  Control_3 = c(8.1, 7.5, 5.2, 9.1, 4.6),
  Treat_1   = c(9.1, 8.0, 7.2, 6.8, 6.0),
  Treat_2   = c(9.4, 8.2, 7.5, 6.9, 6.2),
  Treat_3   = c(9.2, 8.1, 7.4, 6.7, 6.1)
)
```

### 4.2 檢查資料欄位與缺失值

原 Word 程式碼未包含缺失值檢查指令，此處依分析流程第 2
點補充欄位結構與缺失值確認，不影響原始計算邏輯：

``` r
str(expr)
```

    ## 'data.frame':    5 obs. of  7 variables:
    ##  $ Gene     : chr  "TP53" "BRCA1" "MKI67" "ESR1" ...
    ##  $ Control_1: num  8.2 7.4 5.1 9 4.5
    ##  $ Control_2: num  8.5 7.6 5.3 8.8 4.7
    ##  $ Control_3: num  8.1 7.5 5.2 9.1 4.6
    ##  $ Treat_1  : num  9.1 8 7.2 6.8 6
    ##  $ Treat_2  : num  9.4 8.2 7.5 6.9 6.2
    ##  $ Treat_3  : num  9.2 8.1 7.4 6.7 6.1

``` r
colSums(is.na(expr))
```

    ##      Gene Control_1 Control_2 Control_3   Treat_1   Treat_2   Treat_3 
    ##         0         0         0         0         0         0         0

### 4.3 資料重塑與計算各組平均表現量及標準差

將寬表格轉換為長表格，依樣本名稱開頭分組（`Control` 與
`Treatment`），並計算各基因在兩組中的平均表現量（`Mean_Expression`）與標準差（`SD`）：

``` r
# Reshape data and calculate group means
long_data <- expr %>%
  pivot_longer(
    cols = -Gene,
    names_to = "Sample",
    values_to = "Expression"
  ) %>%
  mutate(
    Group = ifelse(grepl("^Control", Sample), "Control", "Treatment")
  )

summary_data <- long_data %>%
  group_by(Gene, Group) %>%
  summarise(
    Mean_Expression = mean(Expression),
    SD = sd(Expression),
    .groups = "drop"
  )

print(summary_data)
```

    ## # A tibble: 10 × 4
    ##    Gene  Group     Mean_Expression     SD
    ##    <chr> <chr>               <dbl>  <dbl>
    ##  1 BRCA1 Control              7.5  0.1000
    ##  2 BRCA1 Treatment            8.1  0.1000
    ##  3 EGFR  Control              4.6  0.100 
    ##  4 EGFR  Treatment            6.1  0.100 
    ##  5 ESR1  Control              8.97 0.153 
    ##  6 ESR1  Treatment            6.8  0.100 
    ##  7 MKI67 Control              5.2  0.100 
    ##  8 MKI67 Treatment            7.37 0.153 
    ##  9 TP53  Control              8.27 0.208 
    ## 10 TP53  Treatment            9.23 0.153

### 4.4 輸出摘要表格

使用 `knitr::kable()` 將 `summary_data` 格式化為適合 GitHub Markdown
報告閱讀的摘要表格：

``` r
knitr::kable(
  summary_data,
  digits = 2,
  caption = "各基因在 Control 與 Treatment 組的平均表現量與標準差摘要表"
)
```

| Gene  | Group     | Mean_Expression |   SD |
|:------|:----------|----------------:|-----:|
| BRCA1 | Control   |            7.50 | 0.10 |
| BRCA1 | Treatment |            8.10 | 0.10 |
| EGFR  | Control   |            4.60 | 0.10 |
| EGFR  | Treatment |            6.10 | 0.10 |
| ESR1  | Control   |            8.97 | 0.15 |
| ESR1  | Treatment |            6.80 | 0.10 |
| MKI67 | Control   |            5.20 | 0.10 |
| MKI67 | Treatment |            7.37 | 0.15 |
| TP53  | Control   |            8.27 | 0.21 |
| TP53  | Treatment |            9.23 | 0.15 |

各基因在 Control 與 Treatment 組的平均表現量與標準差摘要表

### 4.5 繪製基因表現長條圖

繪製五個基因在 `Control` 與 `Treatment` 兩組的平均表現量並排長條圖：

``` r
# Plot gene expression
ggplot(summary_data,
       aes(x = Gene, y = Mean_Expression, fill = Group)) +
  geom_col(position = "dodge") +
  theme_bw() +
  labs(
    title = "Mean Gene Expression",
    x = "Gene",
    y = "Mean expression"
  )
```

![](Word_to_RMarkdown_Practice_2_files/figure-gfm/plot-expression-1.png)<!-- -->

## 5. 預期輸出與環境說明

當 R 程式成功執行並完成 Knit 後，報告中將呈現：

- 一張比較五個基因在 **Control** 與 **Treatment** 組平均表現量的長條圖。
- 一張包含 **Gene**、**Group**、**Mean_Expression** 與 **SD**
  欄位的摘要表格。
- 程式碼執行結果與對應文字說明。

**注意事項**：此 `.Rmd`
檔案已在結構與語法上完成檢查，但目前雲端轉換環境未內建 R / `Rscript`
執行引擎，尚未在此實際執行 Knit。請下載後於本機 RStudio 開啟並點擊
**Knit**（需先安裝
`rmarkdown`、`knitr`、`ggplot2`、`dplyr`、`tidyr`），即可生成完整的
GitHub Markdown（`.md`）報告與圖表檔案。

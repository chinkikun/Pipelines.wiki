# 1. 下載Raw data

```
mkdir Raw
cd Raw

wget https://s3-us-west-2.amazonaws.com/10x.files/samples/cell-exp/2.1.0/pbmc4k/pbmc4k_fastqs.tar
wget https://cf.10xgenomics.com/supp/cell-exp/refdata-gex-GRCh38-2024-A.tar.gz

tar -xvf pbmc4k_fastqs.tar
tar -xzvf refdata-gex-GRCh38-2024-A.tar.gz
```

pbmc4k_fastqs.tar為scRNA‐seq FASTQ檔，來源：[4k PBMCs from a Healthy Donor](https://www.10xgenomics.com/datasets/4-k-pbm-cs-from-a-healthy-donor-2-standard-2-1-0)。

refdata-gex-GRCh38-2024-A.tar.gz為Human reference (GRCh38/Ensembl/10x) dataset，由10x Genomics提供。其他Reference可於此處下載[https://www.10xgenomics.com/support/software/cell-ranger/downloads](https://www.10xgenomics.com/support/software/cell-ranger/downloads)。

解壓縮後共55.9 GB

# 2. 使用Cell Ranger處理Raw data

## 2.1 安裝Cell Ranger

```
cd ..

wget -O cellranger-10.1.0.tar.gz "https://cf.10xgenomics.com/releases/cell-exp/cellranger-10.1.0.tar.gz?Expires=1787003899&Key-Pair-Id=APKAI7S6A5RYOXBWRPDA&Signature=e9X4eeaTAXMvsxYG~8qrOwkhrDkbi3yCEWLK~7FWZ-QbPuBQCIZfP8eX--~VsNzSYM6wp0R6vYL4zvf1iZfyzOo40TpWFzmvJVjPSL249EUH14q3UAe2HNFpeSDxUUxlnHLZ-tcNNB7FLhB9cI4oqJQCKSUUNOChEfpjepzYnBEBOiXLhXzx~loWGGqguwyJDBlZf22caa9cKeFVGrQGBWSH33ObHFtzLXG~NGLziUo-UCE5W-z~-Poyt0Ip59KrmSNJZfsjWSsjl5WVryyyxA3iyZNJxWng60z6WY2w5WTY-uiNQlULi1qcKTmrmpvpCNCb8hoAxYouy~HT2wRvPw__"

tar -xzvf cellranger-x.y.z.tar.gz
```


## 2.2 執行count功能解析檔案

```
./cellranger-10.1.0/cellranger count --id=pbmc4k \
   --create-bam false \
   --fastqs=Raw/pbmc4k_fastqs/fastqs \
   --sample=pbmc4k \
   --transcriptome=Raw/refdata-gex-GRCh38-2024-A \
   --localmem 10 \
   --localcores 16
```

--id後面為自訂名稱。cellranger count會建立此名稱的資料夾放結果。

--fastqs為放FASTQ檔案的資料夾位置。

--sample為樣本名稱。程式會取命名為[SampleName]\_S1_L00[LaneNumber]\_[ReadType]_001.fastq.gz的檔案做計算。

--transcriptome為reference資料夾的路徑。

--localmem為限制job能用的RAM量。Dataset大到超出電腦負荷時用，單位為GB。若不使用此參數，當需求高於電腦設備時，會卡住跑不下去。

--localcores為job能用的core量。

此步驟耗時344m24.535s。

輸出結果位於pbmc4k/outs資料夾，細節可看web_summary.html。

***

另外，在Nano4上操作[Human PBMC from a Healthy Donor, 10k cells - multi (v2)](https://www.10xgenomics.com/datasets/human-pbmc-from-a-healthy-donor-10-k-cells-multi-v-2-2-standard-5-0-0) dataset，此資料含約10k顆細胞，比pbmc4k的4k顆細胞還要多，在使用--localmem 490 --localcores 62的情況下，僅需約半小時可跑完。

***


# 3. 使用Seurat v5分析Cell Ranger的輸出檔

Seurat v5是用來分析single-cell RNA-seq data的R package


## 3.1 安裝

僅支援R 4.0或以上的版本。若沒問題，在R內執行：

```
install.packages('Seurat')
```

若R版本太舊，請先做：

```
sudo apt update
sudo apt-get install r-base-dev
```

若出現`fatal error`錯誤，則在R外執行：

```
sudo apt install libcurl4-openssl-dev
sudo apt install libssl-dev
```


## 3.2 建立分析環境，導入數據

*由此步驟開始，取用的範例是Human PBMC from a Healthy Donor, 10k cells - multi (v2) dataset。

進入sc5p10k/outs資料夾，叫出R，引入要用的packages:

```
library(dplyr)
library(Seurat)
library(patchwork)
library(ggplot2)
```

取Cell Ranger的輸出檔，放入pbmc.data內。
接著篩選資料，在少於3個細胞中出現的feature（基因），以及基因數少於200的細胞將被排除，其餘資料放入pbmc。

```
pbmc.data <- Read10X(data.dir = "filtered_feature_bc_matrix")

pbmc <- CreateSeuratObject(counts = pbmc.data, project = "sc5p10k", min.cells = 3, min.features = 200)
pbmc
```

結果為：

```
An object of class Seurat 
24172 features across 10608 samples within 1 assay 
Active assay: RNA (24172 features, 0 variable features)
 1 layer present: counts
```

## 3.3 QC

判斷[MT-]開頭的基因來源為粒線體，將其歸在[percent.mt]內，再畫圖檢視細胞內序列資料。

```
pbmc[["percent.mt"]] <- PercentageFeatureSet(pbmc, pattern = "^MT-")

VlnPlot(pbmc, features = c("nFeature_RNA", "nCount_RNA", "percent.mt"), ncol = 3)
```

<img width="1220" height="781" alt="image" src="https://github.com/user-attachments/assets/63546e04-65ee-419a-8840-0ba9f497ab52" />

nFeature_RNA：每個細胞的獨特基因數量。

nCount_RNA：每個細胞的UMI count。在PCR前，每一條RNA分子都會被隨機接上一段UMI序列，所以有同UMI序列的reads都屬於同一個UMI。

percent.mt：每個細胞內粒線體基因的reads百分比。

Identity：專案名，x軸位置不同單純只是為了將資料攤開顯示。

判斷同細胞內兩數值資料分佈：

```
plot1 <- FeatureScatter(pbmc, feature1 = "nCount_RNA", feature2 = "percent.mt")
plot2 <- FeatureScatter(pbmc, feature1 = "nCount_RNA", feature2 = "nFeature_RNA")
plot1 + plot2
```

<img width="1220" height="781" alt="image" src="https://github.com/user-attachments/assets/519913fc-2abf-4ba5-9a6d-d9dd2b338248" />

篩選資料，只留下基因數> 200，RNA 分子數量< 2500，粒線體比例少於5%的細胞。

```
pbmc <- subset(pbmc, subset = nFeature_RNA > 200 & nFeature_RNA < 2500 & percent.mt < 5)

# 檢查目前剩餘的細胞數量
ncol(pbmc)
```

nFeature_RNA < 2500是為了過濾掉雙細胞或多細胞資料。

原細胞數：10608。

篩除基因數> 200細胞時，細胞數：10608。

篩除RNA 分子數量< 2500細胞時，細胞數：7425。

篩除粒線體比例少於5%細胞時，細胞數：9579。

三個條件完整篩選完後，細胞數：6523。


## 3.4 Normalization

用LogNormalize做Normalization：（每個細胞的feature表現量/總表現量）*scale factor(預設為10,000）。

```
pbmc <- NormalizeData(pbmc, normalization.method = "LogNormalize", scale.factor = 10000)
```
*此方法假設每個細胞最初包含相同數量的RNA分子。


## 3.5 辨識高變異性特徵

找出在某些細胞中高表達，但在其他細胞中低表達的基因：

```
pbmc <- FindVariableFeatures(pbmc, selection.method = "vst", nfeatures = 2000)

top10 <- head(VariableFeatures(pbmc), 10)

plot1 <- VariableFeaturePlot(pbmc)
plot2 <- LabelPoints(plot = plot1, points = top10, repel = TRUE)
plot2
```

<img width="855" height="781" alt="image" src="https://github.com/user-attachments/assets/b81f92e3-42a9-4a53-a121-9084ba3cddab" />

以均值-方差關係檢視資料，挑出前2000筆差異最大的基因，並挑出前10個做lable。


## 3.6 重調數據尺規，再做線性降維(PCA)

使基因表現量在細胞間的平均值為0，在細胞間的變異數為1。

```
all.genes <- rownames(pbmc)
pbmc <- ScaleData(pbmc, features = all.genes)
pbmc <- RunPCA(pbmc, features = VariableFeatures(object = pbmc))
```

*此步驟需要至少50顆細胞做計算，若細胞數過低，可用npcs = [int]縮小限制。

檢視第1到第5個主成分中，前5個正與負相關的基因：

```
print(pbmc[["pca"]], dims = 1:5, nfeatures = 5)
```

輸出：

```
PC_ 1 
Positive:  LYZ, S100A9, FCN1, VCAN, S100A8 
Negative:  IFITM1, CD3E, LTB, IL32, LDHB 
PC_ 2 
Positive:  IFITM1, IL32, HCST, CD3E, CD7 
Negative:  MS4A1, BANK1, CD79A, HLA-DQA1, LINC00926 
PC_ 3 
Positive:  MPIG6B, CAVIN2, GNG11, PF4, TUBB1 
Negative:  RPS12, VIM, LEF1, RPS18, TCF7 
PC_ 4 
Positive:  PRKAR2B, GNG11, CAVIN2, TUBB1, PF4 
Negative:  NKG7, CST7, GNLY, GZMB, GZMA 
PC_ 5 
Positive:  ACTB, GZMK, SLC4A10, SH3BGRL3, RPS12 
Negative:  FOXP1, MAML2, PRKCA, FHIT, BACH2
```

檢視第1及第2個主成分的基因貢獻度絕對值：

```
VizDimLoadings(pbmc, dims = 1:2, reduction = "pca", balanced = TRUE)
```
*補參數balanced = TRUE就可以看正負值。

<img width="888" height="781" alt="image" src="https://github.com/user-attachments/assets/4d2d9130-d006-4a54-a037-0101c88d8c1a" />

將所有細胞繪製在 PCA 二維散點圖：

```
DimPlot(pbmc, reduction = "pca") + NoLegend()
```

<img width="888" height="781" alt="image" src="https://github.com/user-attachments/assets/34f4615a-4fe1-43f2-af0d-3e4677465f17" />

檢視第1個主成分的Heatmap：

```
DimHeatmap(
  object = pbmc, dims = 1, balanced = TRUE, 
  fast = FALSE  # 關鍵：必須關閉快速模式才能用 theme 調整圖示。
) & theme(
  # t=上, r=右, b=下, l=左。數值為留白空間。
  plot.margin = margin(t = 10, r = 10, b = 10, l = 10, unit = "pt")
)
```

<img width="888" height="781" alt="image" src="https://github.com/user-attachments/assets/2317b0a5-a8bd-43a9-be48-bd25e1a6db4d" />

*細胞數量多時，可用cells = 500限制只看前500顆細胞。

*dims = 1可改成dims = 1:15看第1到第15個主成分。

檢視每個PCA的變異數百分比，確認資料主要被壓縮在前幾個PCA：

```
ElbowPlot(pbmc)
```
<img width="888" height="781" alt="image" src="https://github.com/user-attachments/assets/e4e2b547-a473-405c-a9bd-753ccc03d542" />


## 3.7 將細胞分類

使用K-nearest neighbor (KNN)的概念，利用PCA空間將細胞分群：

```
pbmc <- FindNeighbors(pbmc, dims = 1:10) 
pbmc <- FindClusters(pbmc, resolution = 0.4)
```
此步驟使用前10個PCA空間，以解析度0.4做分析。細胞數量越高，解析度可調越高。

輸出：

```
Computing nearest neighbor graph
Computing SNN
Modularity Optimizer version 1.3.0 by Ludo Waltman and Nees Jan van Eck

Number of nodes: 6523
Number of edges: 221650

Running Louvain algorithm...
0%   10   20   30   40   50   60   70   80   90   100%
[----|----|----|----|----|----|----|----|----|----|
**************************************************|
Maximum modularity in 10 random starts: 0.9278
Number of communities: 11
Elapsed time: 0 seconds

```

可嘗試測試不同resolution，看Maximum modularity in 10 random starts和Number of communities數值，搭配指令：

```
pbmc.markers.all <- FindAllMarkers(
  pbmc,
  only.pos = TRUE,
  min.pct = 0.25,
  logfc.threshold = 0.25
)

top10 <- pbmc.markers.all %>%
  group_by(cluster) %>%
  slice_max(order_by = avg_log2FC, n = 10, with_ties = FALSE) %>%
  summarise(
    top10_genes = paste(gene, collapse = ", ")
  )

top10
```

查詢分群後的Top 10 biomarkers為何，去判斷分群結果的是否合理。

FindAllMarkers中：

only.pos = FALSE表示正、負 marker 都保留。

min.pct為至少在多少百分比內的細胞有表現。

logfc.threshold為log2 fold change門檻。

接著用avg_log2FC去排序marker genes，列出每個cluster的top 10 biomarkers。


## 3.8 取得非線性降維結果（UMAP）

```
pbmc <- RunUMAP(pbmc, dims = 1:10)
DimPlot(pbmc, reduction = "umap")
```

<img width="1233" height="781" alt="image" src="https://github.com/user-attachments/assets/b43647ba-408f-4183-829b-9e27f8af1380" />

可檢視細胞分群結果。從此處開始，identity分為0-10，表示不同分群細胞。


## 3.9 分析biomarkers

檢視能區分cluster 5和cluster 0 + cluster 3的biomarkers：

```
cluster5.markers <- FindMarkers(pbmc, ident.1 = 5, ident.2 = c(0, 3))
head(cluster5.markers, n = 5)
```

輸出：

```
          p_val avg_log2FC pct.1 pct.2 p_val_adj
MS4A1         0   9.010192 0.990 0.008         0
CD79A         0   7.714064 0.990 0.016         0
HLA-DQA1      0   6.575791 0.986 0.037         0
BANK1         0   7.512621 0.965 0.022         0
LINC00926     0   7.992750 0.929 0.008         0
```

找出代表每個cluster的Top 3 biomarkers，依avg_log2FC去排序：

```
pbmc.markers <- FindAllMarkers(pbmc, only.pos = TRUE)
marker_table <- pbmc.markers %>%
  group_by(cluster) %>%
  filter(avg_log2FC > 1) %>%
  arrange(desc(avg_log2FC)) %>%
  slice_head(n = 3) %>%
  mutate(rank = row_number()) %>%
  ungroup()

print(marker_table, n = 33)
```

slice_head(n = 3) %>%表示檢視Top 3 biomarkers。

輸出：

```
# A tibble: 33 × 8
       p_val avg_log2FC pct.1 pct.2 p_val_adj cluster gene             rank
       <dbl>      <dbl> <dbl> <dbl>     <dbl> <fct>   <chr>           <int>
 1 2.04e-185      11.3  0.156 0     4.94e-181 0       WLS                 1
 2 4.36e-175      11.2  0.148 0     1.05e-170 0       APOBEC3A            2
 3 1.16e-166      11.1  0.141 0     2.81e-162 0       IL1RN               3
 4 1.53e- 10       3.26 0.014 0.001 3.71e-  6 1       LINC02752           1
 5 1.10e-  8       2.76 0.015 0.002 2.66e-  4 1       ENSG00000225689     2
 6 3.93e- 23       2.67 0.047 0.008 9.50e- 19 1       ENSG00000286020     3
 7 5.18e-  5       2.45 0.01  0.002 1   e+  0 2       STOX1               1
 8 4.72e-  3       2.32 0.015 0.006 1   e+  0 2       TRBV5-5             2
 9 1.43e-  8       2.25 0.022 0.005 3.46e-  4 2       KRT72               3
10 1.82e-201       6.32 0.18  0.003 4.41e-197 3       CCR4                1
11 5.06e-218       5.69 0.2   0.004 1.22e-213 3       IATPR               2
12 7.69e- 45       5.41 0.042 0.001 1.86e- 40 3       AIRE                3
13 6.06e- 54       6.20 0.046 0.001 1.47e- 49 4       PRDM5               1
14 1.57e-161       5.81 0.148 0.003 3.80e-157 4       SFRP5               2
15 0               5.59 0.286 0.004 0         4       PTPRK-AS1           3
16 2.95e- 83      14.2  0.062 0     7.13e- 79 5       IGHV1-2             1
17 5.92e- 47      13.7  0.035 0     1.43e- 42 5       IGKV1-8             2
18 1.82e- 17      13.2  0.012 0     4.39e- 13 5       IGKV1-27            3
19 0              12.3  0.237 0     0         6       ENSG00000289193     1
20 0              11.0  0.75  0.001 0         6       SH2D1B              2
21 1.12e-143      10.8  0.104 0     2.70e-139 6       LIM2                3
22 3.64e- 26       8.16 0.018 0     8.81e- 22 7       LINC03057           1
23 2.51e- 16       7.33 0.011 0     6.07e- 12 7       YWHAEP7             2
24 2.51e- 16       7.27 0.011 0     6.07e- 12 7       PROKR2              3
25 0               8.97 0.247 0.001 0         8       IL23R               1
26 0               8.85 0.758 0.003 0         8       SLC4A10             2
27 1.68e-287       8.84 0.22  0     4.06e-283 8       ENSG00000228033     3
28 3.42e- 43       9.85 0.029 0     8.28e- 39 9       TRAJ55              1
29 2.01e- 22       9.68 0.015 0     4.85e- 18 9       ENSG00000288845     2
30 3.42e- 43       9.25 0.029 0     8.28e- 39 9       ENSG00000259797     3
31 0              15.8  0.737 0     0         10      ENSG00000236304     1
32 0              15.2  0.605 0     0         10      LY6G6F              2
33 0              14.8  0.842 0     0         10      DDX11L16.1          3

```

各別檢視基因在各clusters的表現：

```
VlnPlot(pbmc, features = c("MS4A1", "GNLY", "CD3E"), layer = "data", log = TRUE)
```

layer = "counts"表示使用原始counts，layer = "data"表示使用normalization 後的資料，log = TRUE表示圖示用log轉換。

<img width="1233" height="781" alt="image" src="https://github.com/user-attachments/assets/3375222b-be44-40f5-9594-1661de0c63ec" />

```
FeaturePlot(pbmc, features = c("MS4A1", "GNLY", "CD3E", "CD14", "FCER1A", "FCGR3A", "LYZ", "PPBP",
    "CD8A"))
```

<img width="1233" height="781" alt="image" src="https://github.com/user-attachments/assets/868fbf9f-2c5e-406a-9796-fcb52176ab12" />

檢視Top 3 biomarkers在各cluster中細胞內的表現量：

```
pbmc.markers %>%
    group_by(cluster) %>%
    dplyr::filter(avg_log2FC > 1) %>%
    slice_head(n = 3) %>%
    ungroup() -> top3

Idents(pbmc) <- "seurat_clusters"
cells_use <- unlist(
  lapply(
    levels(Idents(pbmc)),
    function(x) {
      cells <- WhichCells(pbmc, idents = x)
      sample(cells, size = min(100, length(cells)))
    }
  )
)
DoHeatmap(
  pbmc,
  features = top3$gene,
  cells = cells_use,
  group.by = "seurat_clusters"
) 
```

<img width="1233" height="924" alt="image" src="https://github.com/user-attachments/assets/2a66222e-ebaf-48d9-ba09-3e3aba499243" />

sample(cells, size = min(100, length(cells)))表示每cluster抽100顆細胞當代表。


## 3.10 將細胞分類併入clusters分析

讀取Cell Ranger的細胞分類結果：

```
cell_types <- read.csv(
  "cell_types/Azimuth/cell_types.csv",
  stringsAsFactors = FALSE
)

#檢視讀取表格
head(cell_types)

#檢視barcode是否能和pbmc資料對上
sum(colnames(pbmc) %in% cell_types$barcode)
```

將細胞分類表格中的barcode對應到pbmc資料中，取得每個細胞的細胞分類結果：

```
cell_types_pbmc <- cell_types[
  match(colnames(pbmc), cell_types$barcode),
]

pbmc$fine_cell_type <- cell_types_pbmc$fine_cell_type

#檢視各細胞分類有多少顆細胞
table(pbmc$fine_cell_type)

#檢視每個cluster內各細胞分類的細胞數
cluster_annotation <- table(
  pbmc$seurat_clusters,
  pbmc$fine_cell_type
)

cluster_annotation

#檢視每個cluster內佔比最大的細胞分類
cluster_majority <- apply(
  cluster_annotation,
  1,
  function(x) names(which.max(x))
)

cluster_max_count <- apply(
  cluster_annotation,
  1,
  max
)

cluster_total <- rowSums(cluster_annotation)

cluster_majority_pct <- cluster_max_count / cluster_total * 100

cluster_summary <- data.frame(
  cluster = rownames(cluster_annotation),
  cell_type = cluster_majority,
  count = cluster_max_count,
  percentage = cluster_majority_pct
)

cluster_summary
```

由於有些cluster的代表細胞分類佔比低於70％，所以針對此類cluster，標出第一第二細胞分類做代表：

```
cluster_summary <- as.data.frame(
  table(
    cluster = pbmc$seurat_clusters,
    cell_type = pbmc$fine_cell_type
  )
) %>%
  group_by(cluster) %>%
  mutate(
    percentage = Freq / sum(Freq) * 100
  ) %>%
  arrange(cluster, desc(percentage)) %>%
  mutate(rank = row_number()) %>%
  ungroup()
cluster_ids <- cluster_summary %>%
  group_by(cluster) %>%
  summarise(
    annotation = if (percentage[1] >= 70) {
      paste0(
        cell_type[1],
        " (", round(percentage[1], 1), "%)"
      )
    } else {
      paste0(
        cell_type[1],
        " (", round(percentage[1], 1), "%) / ",
        cell_type[2],
        " (", round(percentage[2], 1), "%)"
      )
    }
  )
cluster_ids
```

可以改if (percentage[1] >= 70)調整70％的設定。

建立各cluster的細胞分類註解，並在圖示上顯示：

```
pbmc$cell_type <- cluster_ids$annotation[
  match(pbmc$seurat_clusters, cluster_ids$cluster)
]

pbmc$cell_type_label <- paste0(
  pbmc$seurat_clusters,
  ": ",
  gsub(
    "\\s*\\([0-9]+\\.?[0-9]*%\\)",
    "",
    pbmc$cell_type
  )
)

DimPlot(
  pbmc,
  group.by = "cell_type_label",
  reduction = "umap",
  label = TRUE,
  pt.size = 0.5
) + NoLegend()
```

<img width="1546" height="737" alt="image" src="https://github.com/user-attachments/assets/7cfb55f3-67c3-48ac-993d-ac86431fb8f4" />

可以看到cluster 1和2屬於同細胞，而cluster 7含兩類細胞。

檢視cluster 1和2的前3代表biomaker：

```
markers_1 <- FindMarkers(
  pbmc,
  ident.1 = "1",
  only.pos = TRUE,
  min.pct = 0.25,
  logfc.threshold = 0.25
) %>%
  tibble::rownames_to_column("gene") %>%
  arrange(desc(avg_log2FC))

markers_2 <- FindMarkers(
  pbmc,
  ident.1 = "2",
  only.pos = TRUE,
  min.pct = 0.25,
  logfc.threshold = 0.25
) %>%
  tibble::rownames_to_column("gene") %>%
  arrange(desc(avg_log2FC))

head(markers_1, 3)
head(markers_2, 3)
```

取其基因名畫圖：

```
VlnPlot(
  pbmc,
  features = c("ADTRP", "LEF1-AS1", "NOG", "CD40LG", "C20orf204", "EPHX2"),
  idents = c("1", "2")
)
```

<img width="1029" height="797" alt="image" src="https://github.com/user-attachments/assets/73544ab2-3fe5-45d4-b946-c487787b1017" />

顯示其差異確實不大。

若要把cluster 7拆開，只改`FindClusters(pbmc, resolution = 0.4)`的`resolution`是做不到的，要針對cluster 7單獨拆：

```
cells_7 <- WhichCells(
  pbmc,
  idents = "7"
)

pbmc_7 <- subset(
  pbmc,
  cells = cells_7
)

pbmc_7 <- NormalizeData(pbmc_7)

pbmc_7 <- FindVariableFeatures(
  pbmc_7,
  nfeatures = 2000
)

pbmc_7 <- ScaleData(pbmc_7)

pbmc_7 <- RunPCA(
  pbmc_7
)

pbmc_7 <- FindNeighbors(
  pbmc_7,
  dims = 1:10
)

pbmc_7 <- FindClusters(
  pbmc_7,
  resolution = 0.4
)
```

檢查拆分後細胞分類：

```
cell_types_7 <- cell_types[
  match(colnames(pbmc_7), cell_types$barcode),
]

pbmc_7$fine_cell_type <- cell_types_7$fine_cell_type

cluster_summary <- as.data.frame(
  table(
    cluster = pbmc_7$seurat_clusters,
    cell_type = pbmc_7$fine_cell_type
  )
) %>%
  group_by(cluster) %>%
  mutate(
    percentage = Freq / sum(Freq) * 100
  ) %>%
  arrange(cluster, desc(percentage)) %>%
  mutate(rank = row_number()) %>%
  ungroup()
cluster_ids <- cluster_summary %>%
  group_by(cluster) %>%
  summarise(
    annotation = if (percentage[1] >= 70) {
      paste0(
        cell_type[1],
        " (", round(percentage[1], 1), "%)"
      )
    } else {
      paste0(
        cell_type[1],
        " (", round(percentage[1], 1), "%) / ",
        cell_type[2],
        " (", round(percentage[2], 1), "%)"
      )
    }
  )
cluster_ids
```

輸出為：

```
1 0       Naive CD8 T cell (55.8%) / GZMK CD8 T cell (18.2%)
2 1       GZMK CD8 T cell (68.8%) / GZMB CD8 T cell (20.8%) 
```

顯示拆分有效，如此便可重新畫圖：

```
for (i in levels(pbmc_7$seurat_clusters)) {
  
  cells <- colnames(pbmc_7)[pbmc_7$seurat_clusters == i]
  
  az_type <- cell_types$fine_cell_type[
    match(cells, cell_types$barcode)
  ]
  
  main_type <- names(which.max(table(az_type)))
  
  pbmc$cell_type_label[cells] <-
    paste0("7-", i, ": ", main_type)
}

DimPlot(
  pbmc,
  group.by = "cell_type_label",
  label = TRUE,
  repel = TRUE
) + NoLegend()

```

<img width="1538" height="880" alt="image" src="https://github.com/user-attachments/assets/fab1ad36-41e6-453d-b43d-80f249a46bfd" />


***
參考資料：
Cell Ranger官網教學：[Running Cell Ranger count](https://www.10xgenomics.com/support/software/cell-ranger/latest/tutorials/cr-tutorial-ct?utm_source=chatgpt.com)

*版本有更新，所以參數需修正。


Seurat v5官網教學：[Seurat - Guided Clustering Tutorial](https://satijalab.org/seurat/articles/pbmc3k_tutorial)

*搭配其他指令協助優化輸出。

*版本有更新，所以參數需修正。

# 1. 下載Raw data

```
mkdir Raw
cd Raw

wget https://cf.10xgenomics.com/samples/cell-exp/1.0.0/pbmc3k/pbmc3k_fastqs.tar
wget https://cf.10xgenomics.com/supp/cell-exp/refdata-gex-GRCh38-2024-A.tar.gz

tar -xzvf pbmc3k_fastqs.tar
tar -xzvf refdata-gex-GRCh38-2024-A.tar.gz
```

pbmc3k_fastqs.tar為scRNA‐seq FASTQ檔，來源：[3k PBMCs from a Healthy Donor](https://www.10xgenomics.com/datasets/3-k-pbm-cs-from-a-healthy-donor-1-standard-1-0-0)。

refdata-gex-GRCh38-2024-A.tar.gz為Human reference (GRCh38/Ensembl/10x) dataset，由10x Genomics提供。


# 2. 使用Cell Ranger處理Raw data

## 2.1 安裝Cell Ranger

```
mkdir ../CellRanger
cd ../CellRanger

wget -O cellranger-10.1.0.tar.gz "https://cf.10xgenomics.com/releases/cell-exp/cellranger-10.1.0.tar.gz?Expires=1787003899&Key-Pair-Id=APKAI7S6A5RYOXBWRPDA&Signature=e9X4eeaTAXMvsxYG~8qrOwkhrDkbi3yCEWLK~7FWZ-QbPuBQCIZfP8eX--~VsNzSYM6wp0R6vYL4zvf1iZfyzOo40TpWFzmvJVjPSL249EUH14q3UAe2HNFpeSDxUUxlnHLZ-tcNNB7FLhB9cI4oqJQCKSUUNOChEfpjepzYnBEBOiXLhXzx~loWGGqguwyJDBlZf22caa9cKeFVGrQGBWSH33ObHFtzLXG~NGLziUo-UCE5W-z~-Poyt0Ip59KrmSNJZfsjWSsjl5WVryyyxA3iyZNJxWng60z6WY2w5WTY-uiNQlULi1qcKTmrmpvpCNCb8hoAxYouy~HT2wRvPw__"

tar -xzvf cellranger-x.y.z.tar.gz

```


***

Seurat v5是用來分析single-cell RNA-seq data的R package

# 1. 安裝

在R內

```
install.packages('Seurat')
```

# 2. 下載測試檔




***
參考資料：
Cell Ranger官網教學：
[Running Cell Ranger count](https://www.10xgenomics.com/support/software/cell-ranger/latest/tutorials/cr-tutorial-ct?utm_source=chatgpt.com)
Seurat v5官網教學：
[Seurat - Guided Clustering Tutorial](https://satijalab.org/seurat/articles/pbmc3k_tutorial)

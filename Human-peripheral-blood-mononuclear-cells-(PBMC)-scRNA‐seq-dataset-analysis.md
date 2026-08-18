# 1. 下載Raw data

```
mkdir Raw
cd Raw

wget https://cf.10xgenomics.com/samples/cell-exp/3.0.0/pbmc_1k_v3/pbmc_1k_v3_fastqs.tar
wget https://cf.10xgenomics.com/supp/cell-exp/refdata-gex-GRCh38-2024-A.tar.gz

tar -xvf pbmc_1k_v3_fastqs.tar
tar -xzvf refdata-gex-GRCh38-2024-A.tar.gz
```

pbmc_1k_v3_fastqs.tar為scRNA‐seq FASTQ檔，來源：[1k PBMCs from a Healthy Donor (v3 chemistry)](https://www.10xgenomics.com/datasets/1-k-pbm-cs-from-a-healthy-donor-v-3-chemistry-3-standard-3-0-0)。

refdata-gex-GRCh38-2024-A.tar.gz為Human reference (GRCh38/Ensembl/10x) dataset，由10x Genomics提供。其他Reference可於此處下載[https://www.10xgenomics.com/support/software/cell-ranger/downloads](https://www.10xgenomics.com/support/software/cell-ranger/downloads)。

解壓縮後共22.4 GB


# 2. 使用Cell Ranger處理Raw data

## 2.1 安裝Cell Ranger

```
cd ..

wget -O cellranger-10.1.0.tar.gz "https://cf.10xgenomics.com/releases/cell-exp/cellranger-10.1.0.tar.gz?Expires=1787003899&Key-Pair-Id=APKAI7S6A5RYOXBWRPDA&Signature=e9X4eeaTAXMvsxYG~8qrOwkhrDkbi3yCEWLK~7FWZ-QbPuBQCIZfP8eX--~VsNzSYM6wp0R6vYL4zvf1iZfyzOo40TpWFzmvJVjPSL249EUH14q3UAe2HNFpeSDxUUxlnHLZ-tcNNB7FLhB9cI4oqJQCKSUUNOChEfpjepzYnBEBOiXLhXzx~loWGGqguwyJDBlZf22caa9cKeFVGrQGBWSH33ObHFtzLXG~NGLziUo-UCE5W-z~-Poyt0Ip59KrmSNJZfsjWSsjl5WVryyyxA3iyZNJxWng60z6WY2w5WTY-uiNQlULi1qcKTmrmpvpCNCb8hoAxYouy~HT2wRvPw__"

tar -xzvf cellranger-x.y.z.tar.gz
```


## 2.2 執行count功能

```
./cellranger-10.1.0/cellranger count --id=run_count_1kpbmcs \
   --create-bam true \
   --fastqs=Raw/pbmc_1k_v3_fastqs \
   --sample=pbmc_1k_v3 \
   --transcriptome=Raw/refdata-gex-GRCh38-2024-A
```

--id後面為自訂名稱。cellranger count會建立此名稱的資料夾放結果。

--fastqs為放FASTQ檔案的資料夾位置。

--sample為樣本名稱。程式會取命名為[SampleName]\_S1_L00[LaneNumber]\_[ReadType]_001.fastq.gz的檔案做計算。

--transcriptome為reference資料夾的路徑。

此步驟耗時。

輸出結果位於run_count_1kpbmcs/outs資料夾：

analysis

cloupe.cloupe

filtered_feature_bc_matrix

filtered_feature_bc_matrix.h5

metrics_summary.csv

molecule_info.h5

possorted_genome_bam.bam

possorted_genome_bam.bam.bai

raw_feature_bc_matrix

raw_feature_bc_matrix.h5

web_summary.html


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


## 3.2 




***
參考資料：
Cell Ranger官網教學：
[Running Cell Ranger count](https://www.10xgenomics.com/support/software/cell-ranger/latest/tutorials/cr-tutorial-ct?utm_source=chatgpt.com)

*版本有更新，所以參數需修正。


Seurat v5官網教學：
[Seurat - Guided Clustering Tutorial](https://satijalab.org/seurat/articles/pbmc3k_tutorial)

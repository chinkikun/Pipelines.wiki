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

進入run_count_1kpbmcs/outs資料夾，叫出R，引入要用的packages:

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

pbmc <- CreateSeuratObject(counts = pbmc.data, project = "pbmc3k", min.cells = 3, min.features = 200)
pbmc
```

## 3.3 QC

判斷[MT-]開頭的基因來源為粒線體，將其歸在[percent.mt]內，再畫圖檢視細胞內序列資料。

```
pbmc[["percent.mt"]] <- PercentageFeatureSet(pbmc, pattern = "^MT-")

VlnPlot(pbmc, features = c("nFeature_RNA", "nCount_RNA", "percent.mt"), ncol = 3)
```

<img width="887" height="822" alt="image" src="https://github.com/user-attachments/assets/50496eb9-b66d-4c0c-befe-68cc394ff68e" />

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
篩選資料，只留下基因數> 200，RNA 分子數量< 2500，粒線體比例少於5%的細胞。

```
pbmc <- subset(pbmc, subset = nFeature_RNA > 200 & nFeature_RNA < 2500 & percent.mt < 5)
```
nFeature_RNA < 2500是為了過濾掉雙細胞或多細胞資料。

原細胞數：1195。

篩除基因數> 200細胞時，細胞數：1195。

篩除RNA 分子數量< 2500細胞時，細胞數：167。

篩除粒線體比例少於5%細胞時，細胞數：156。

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

<img width="1032" height="891" alt="image" src="https://github.com/user-attachments/assets/e295666c-89cc-47bd-90af-ddf194fd641c" />

以均值-方差關係檢視資料，挑出前2000筆差異最大的基因，並挑出前10個做lable。


## 3.6 重調數據尺規，再做線性降維(PCA)

使基因表現量在細胞間的平均值為0，在細胞間的變異數為1。

```
all.genes <- rownames(pbmc)
pbmc <- ScaleData(pbmc, features = all.genes)
pbmc <- RunPCA(pbmc, features = VariableFeatures(object = pbmc), npcs = 20)
```

由於QC篩選掉過多細胞，導致只剩下27顆細胞的資料，而PCA要求要50顆細胞以上的資料，所以用npcs = 20縮小限制。

可用以下指令確認資料資訊：

```
# 1. 檢查目前剩餘的細胞數量
ncol(pbmc)

# 2. 檢查高變異基因的數量
length(VariableFeatures(pbmc))
```

檢視第1到第5個主成分中，前5個正與負相關的基因：

```
print(pbmc[["pca"]], dims = 1:5, nfeatures = 5)
```

檢視第1及第2個主成分的基因貢獻度絕對值：

```
VizDimLoadings(pbmc, dims = 1:2, reduction = "pca")
```
*補參數balanced = TRUE就可以看正負值。

將所有細胞繪製在 PCA 二維散點圖：

```
DimPlot(pbmc, reduction = "pca") + NoLegend()
```

<img width="1032" height="891" alt="image" src="https://github.com/user-attachments/assets/2c73aa19-c06a-4c02-ad2f-2002ae3a75ec" />

檢視第1個主成分的Heatmap：

```
DimHeatmap(pbmc, dims = 1, balanced = TRUE)
```
*細胞數量多時，可用cells = 500限制只看前500顆細胞。

*dims = 1可改成dims = 1:15看第1到第15個主成分。

檢視每個PCA的變異數百分比，確認資料主要被壓縮在前幾個PCA：

```
ElbowPlot(pbmc)
```


## 4.3 將細胞分類


***
參考資料：
Cell Ranger官網教學：
[Running Cell Ranger count](https://www.10xgenomics.com/support/software/cell-ranger/latest/tutorials/cr-tutorial-ct?utm_source=chatgpt.com)

*版本有更新，所以參數需修正。


Seurat v5官網教學：
[Seurat - Guided Clustering Tutorial](https://satijalab.org/seurat/articles/pbmc3k_tutorial)



***


# 3. 使用NANO4上的nf-core/scrnaseq處理Raw data 

*1+2和3擇一做即可。

進入NANO4的目標資料夾：

## 3.1 下載FASTQ

```
mkdir Raw
cd Raw
wget https://s3-us-west-2.amazonaws.com/10x.files/samples/cell-vdj/5.0.0/sc5p_v2_hs_PBMC_10k_multi_5gex_5fb_b_t/sc5p_v2_hs_PBMC_10k_multi_5gex_5fb_b_t_fastqs.tar

tar -xvf sc5p_v2_hs_PBMC_10k_multi_5gex_5fb_b_t_fastqs.tar
```


```
mkdir Raw
cd Raw
wget https://s3-us-west-2.amazonaws.com/10x.files/samples/cell-arc/2.0.0/pbmc_unsorted_10k/pbmc_unsorted_10k_fastqs.tar

tar -xvf pbmc_unsorted_10k_fastqs.tar
```
pbmc_unsorted_10k_fastqs.tar為scRNA‐seq FASTQ檔，來源：[PBMC from a Healthy Donor - No Cell Sorting (10k)](https://www.10xgenomics.com/datasets/pbmc-from-a-healthy-donor-no-cell-sorting-10-k-1-standard-2-0-0)。
*此資料含約10k顆細胞，比1+2的4k顆細胞還要多


## 3.2 建立執行檔

建立run.conf

```
# ============================================================================
# nf-core/scrnaseq —— 執行設定(★ user 自己填;run_rnaseq.sh 會讀本檔)
# ----------------------------------------------------------------------------
# 這是「執行設定」:決定跑哪個 samplesheet、哪個 genome、用哪個帳號、落點在哪。
# ============================================================================

# --- 輸入 ---
# samplesheet.csv(★ user 自建;欄位 sample,fastq_1,fastq_2,strandedness)。
INPUT="<samplesheet.csv路徑>"

# --- 參考 / pipeline ---
GENOME="GRCh38"                               # iGenomes key
PIPELINE_MODULE="biology/nf-core-scrnaseq"      # 不釘版=最新
IGENOMES_MODULE="biology/igenomes"

# --- SLURM ---
ACCOUNT=<計畫編號>                           # ★ nano4 的 ngs* partition 只允許此 account;留空=用 SLURM 預設

# --- 落點(留空=預設:家目錄 $HOME/nfcore_test/rnaseq、/work/$USER/nfcore_test/rnaseq)---
HOME_BASE=""                                  # log 側根(留空=$HOME/nfcore_test)
WORK_BASE="<工作目錄>"     # 結果+中間檔根(留空=/work/$USER/nfcore_test)

# --- 覆蓋 nextflow.config 的 params 檔 ---
# 留空 = 用【預設】
# 有填就以最後一個 -c 疊加、優先序最高,取代預設那份。

# --- 其他 ---
EXTRA=""                                      # 額外傳給 nextflow 的參數(如 "-profile test")
```

建立run_scrnaseq.sh

```
#!/usr/bin/env bash
# ============================================================================
# run_scrnaseq.sh —— 跑 nf-core/scrnaseq
# ----------------------------------------------------------------------------
# 每個 pipeline 一個【自足資料夾】,runner 與「每次測試要改的 config」都在裡面:
#   run_scrnaseq.sh       ← 本檔
#   run.conf              ← 執行設定(samplesheet/genome/account/落點…;user 自己填)
#   scrnaseq.config       ← 覆蓋 nextflow.config 的 params(選用;見 run.conf 的 OVERRIDE_CONFIG)
#   samplesheet.csv       ← user 自建(或在 run.conf 設 INPUT 指到別處)
#   save_and_clean.sh     ← 上層共用(afterok 存檔+清理)
#
# 用法:  bash scrnaseq.sh
# ============================================================================
set -euo pipefail
PDIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"   # 本 pipeline 資料夾(= 本檔所在)
ROOT="$(dirname "$PDIR")"                               # nfcore_test 根(save_and_clean.sh 在此)

PIPELINE="scrnaseq"                       # ★ 複製整個資料夾支援新 pipeline 時,只改這行

die(){ echo "❌ $*" >&2; exit 1; }
CONF="$PDIR/run.conf"
[[ -f "$CONF" ]] || die "缺執行設定:$CONF(見 run.conf 範本)"

# ---- 預設(run.conf 內同名變數會覆寫)----
INPUT="" GENOME="GRCh38"
PIPELINE_MODULE="biology/nf-core-${PIPELINE}" IGENOMES_MODULE="biology/igenomes"
ACCOUNT="${SLURM_ACCOUNT:-<計畫代號>}"
HOME_BASE="" WORK_BASE="" OVERRIDE_CONFIG="" EXTRA=""
# shellcheck disable=SC1090
source "$CONF"

# ---- 解析落點與檔案 ----
HOME_BASE="${HOME_BASE:-$HOME/nfcore_test}"
WORK_BASE="${WORK_BASE:-/work/$USER/nfcore_test}"
OUTDIR="${WORK_BASE}/${PIPELINE}/results"      # 結果(/work,永久保留)
RUNDIR="${WORK_BASE}/${PIPELINE}/work"         # 中間檔 work-dir(成功後清空)
LOGDIR="${HOME_BASE}/${PIPELINE}/logs"         # .nextflow.log / 歷史 / head slurm log
INPUT="${INPUT:-$PDIR/samplesheet.csv}"        # 留空=用資料夾內的 samplesheet.csv
SAVER="$ROOT/save_and_clean.sh"                # 上層共用

[[ -f "$INPUT" ]] || die "找不到 samplesheet:$INPUT
   ★ 請自建 samplesheet.csv(欄位 sample,fastq_1,fastq_2,strandedness)放到 $PDIR/,或於 run.conf 設 INPUT。
   格式:https://nf-co.re/rnaseq/docs/usage"

# 組選項陣列(空值不帶)
ACCT_SUBMIT=(); [[ -n "$ACCOUNT" ]] && ACCT_SUBMIT=(--account "$ACCOUNT")
ACCT_SBATCH=(); [[ -n "$ACCOUNT" ]] && ACCT_SBATCH=(--account="$ACCOUNT")
# 覆蓋 config:OVERRIDE_CONFIG 留空 → 不傳 → nfcore-submit 用【預設】~/nfcore_configs/<pipeline>.config;
# run.conf 有填(如 rnaseq.config,相對路徑相對本資料夾)→ 傳 --user-config 改用你給的這份。
UCFG_OPT=()
if [[ -n "$OVERRIDE_CONFIG" ]]; then
  [[ "$OVERRIDE_CONFIG" = /* ]] || OVERRIDE_CONFIG="$PDIR/$OVERRIDE_CONFIG"
  [[ -f "$OVERRIDE_CONFIG" ]] || die "run.conf 的 OVERRIDE_CONFIG 指定檔不存在:$OVERRIDE_CONFIG"
  UCFG_OPT=(--user-config "$OVERRIDE_CONFIG")
fi
EXTRA_OPT=(); [[ -n "$EXTRA" ]] && EXTRA_OPT=(--extra "$EXTRA")

# ---- 載入 module ----
module purge
module load "$PIPELINE_MODULE"
module load "$IGENOMES_MODULE"
mkdir -p "$OUTDIR" "$RUNDIR" "$LOGDIR" "$HOME/.apptainer_tmp"
command -v nfcore-submit >/dev/null || die "nfcore-submit 不在 PATH(module 沒載到?)"

echo "=== 提交 nf-core/${PIPELINE} $(date '+%F %T') ==="
echo "  執行設定 : $CONF"
echo "  input    : $INPUT"
echo "  override : ${OVERRIDE_CONFIG:-<預設 ~/nfcore_configs/${PIPELINE}.config>}"
echo "  outdir   : $OUTDIR"
echo "  run-dir  : $RUNDIR(成功後清空)   log-dir: $LOGDIR"
echo "  genome   : $GENOME   account: ${ACCOUNT:-<SLURM 預設>}   module: $PIPELINE_MODULE"

# ---- 提交(末行為 job_id)----
JOB_ID="$(nfcore-submit \
  --pipeline "$PIPELINE" \
  --input   "$INPUT" \
  --outdir  "$OUTDIR" \
  --genome  "$GENOME" \
  --run-dir "$RUNDIR" \
  --log-dir "$LOGDIR" \
  "${ACCT_SUBMIT[@]}" "${UCFG_OPT[@]}" "${EXTRA_OPT[@]}" | tail -n 1)"
[[ "$JOB_ID" =~ ^[0-9]+$ ]] || die "取不到 job_id(見上方 nfcore-submit 訊息)"
echo "→ 已提交 pipeline job_id=$JOB_ID"

# ---- 成功後 存檔+清理(afterok = 僅 pipeline 成功才觸發)----
if [[ -f "$SAVER" ]]; then
  CLEAN_ID="$(sbatch --parsable \
    --dependency=afterok:"$JOB_ID" \
    "${ACCT_SBATCH[@]}" \
    --partition=ngsconsole --job-name=nf_saveclean --cpus-per-task=1 --mem=1G \
    --output="$OUTDIR/saveclean-%j.out" \
    --wrap "bash '$SAVER' '$RUNDIR' '$OUTDIR'")"
  echo "→ 已排定 存檔+清理 job_id=$CLEAN_ID(afterok:$JOB_ID)"
fi

echo ""
echo "=== 即時彙整 ==="
echo "  head 事件總帳 : tail -f $LOGDIR/.nextflow.log"
echo "  head console  : tail -f $LOGDIR/slurm-$JOB_ID.out"
echo "  sub-job 即時表: tail -f $OUTDIR/pipeline_info/execution_trace_*.txt"
echo "  各 sub-job partition: squeue -u \$USER"
echo "查 head 狀態 : sacct -j $JOB_ID"
[[ -n "${CLEAN_ID:-}" ]] && echo "存檔清理 job : sacct -j $CLEAN_ID   log:$OUTDIR/saveclean-$CLEAN_ID.out"
```

建立samplesheet.csv

```
sample,fastq_1,fastq_2,expected_cells
<樣品代號>,<資料夾路徑>/Raw/pbmc8k_S1_L007_R1_001.fastq.gz,<資料夾路徑>/Raw/pbmc8k_S1_L007_R2_001.fastq.gz,12000
```
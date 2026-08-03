# 1. 安裝

## 1.1 在有Conda的Linux機器上執行安裝指令

```
conda update conda
conda env create \
  --name rachis-qiime2-2026.7 \
  --file https://raw.githubusercontent.com/qiime2/distributions/refs/heads/dev/2026.7/qiime2/released/rachis-qiime2-linux-64-conda.yml
```

## 1.2 測試是否安裝成功

```
conda deactivate
conda activate rachis-qiime2-2026.7
qiime info
```


# 2. 取得測試用metadata資料內容

## 2.1 下載樣本資料

```
wget \
  -O 'sample-metadata.tsv' \
  'https://docs.qiime2.org/jupyterbooks/cancer-microbiome-intervention-tutorial/data/020-tutorial-upstream/020-metadata/sample-metadata.tsv'
```
檔案可以直接用Excel類軟體開啟。

## 2.2 用[QIIME 2 View](https://view.qiime2.org/)檢視檔案

先在QIIME 2上轉檔：

```
qiime metadata tabulate \
  --m-input-file sample-metadata.tsv \
  --o-visualization metadata-summ-1.qzv
```

將產生的metadata-summ-1.qzv拉進QIIME 2 View即可檢視資料內容。

[View metadata-summ-1.qzv](https://view.qiime2.org/?src=https%3A%2F%2Fdocs.qiime2.org%2Fjupyterbooks%2Fcancer-microbiome-intervention-tutorial%2Fdata%2F020-tutorial-upstream%2F020-metadata%2Fmetadata-summ-1.qzv)


# 3. 取得測試用metadata FASTQ （Cancer Microbiome Intervention）

## 3.1 下載並解壓縮FASTQ檔案

```
wget \
  -O 'data_to_import.zip' \
  'https://docs.qiime2.org/jupyterbooks/cancer-microbiome-intervention-tutorial/data/020-tutorial-upstream/030-importing/data_to_import.zip'

unzip -d data_to_import data_to_import.zip
```
解壓縮檔：242.6 MB

## 3.2 取得供QIIME 2 View瀏覽的檔案

```
qiime tools import \
  --type 'SampleData[PairedEndSequencesWithQuality]' \
  --input-format CasavaOneEightSingleLanePerSampleDirFmt \
  --input-path data_to_import \
  --output-path demultiplexed-sequences.qza
```
[View demultiplexed-sequences.qza](https://view.qiime2.org/?src=https%3A%2F%2Fdocs.qiime2.org%2Fjupyterbooks%2Fcancer-microbiome-intervention-tutorial%2Fdata%2F020-tutorial-upstream%2F030-importing%2Fdemultiplexed-sequences.qza)

```
qiime demux summarize \
  --i-data demultiplexed-sequences.qza \
  --o-visualization demultiplexed-sequences-summ.qzv
```
[View demultiplexed-sequences-summ.qzv](https://view.qiime2.org/?src=https%3A%2F%2Fdocs.qiime2.org%2Fjupyterbooks%2Fcancer-microbiome-intervention-tutorial%2Fdata%2F020-tutorial-upstream%2F030-importing%2Fdemultiplexed-sequences-summ.qzv)


# 4. 利用DADA2插件清理序列資料

## 4.1 使用q2-dada2 plugin清理序列資料

```
qiime dada2 denoise-paired \
    --i-demultiplexed-seqs demultiplexed-sequences.qza \
    --p-trunc-len-f 204 \
    --p-trunc-len-r 205 \
    --o-representative-sequences asv-sequences-0.qza \
    --o-table feature-table-0.qza \
    --o-denoising-stats dada2-stats.qza \
    --o-base-transition-stats base-transition-stats.qza
```
參數：
--p-trunc-len-f 204
--p-trunc-len-r 205
204和205是依照Paired-end sequencing data analysis結果訂的。

此步驟耗時8m16.691s。

[View asv-sequences-0.qza](https://view.qiime2.org/?src=https%3A%2F%2Fdocs.qiime2.org%2Fjupyterbooks%2Fcancer-microbiome-intervention-tutorial%2Fdata%2F020-tutorial-upstream%2F040-denoising%2Fasv-sequences-0.qza)

[View feature-table-0.qza](https://view.qiime2.org/?src=https%3A%2F%2Fdocs.qiime2.org%2Fjupyterbooks%2Fcancer-microbiome-intervention-tutorial%2Fdata%2F020-tutorial-upstream%2F040-denoising%2Ffeature-table-0.qza)

[View dada2-stats.qza](https://view.qiime2.org/?src=https%3A%2F%2Fdocs.qiime2.org%2Fjupyterbooks%2Fcancer-microbiome-intervention-tutorial%2Fdata%2F020-tutorial-upstream%2F040-denoising%2Fdada2-stats.qza)

## 4.2 產生QIIME 2 View瀏覽檔

檢視篩選結果

```
qiime metadata tabulate \
--m-input-file dada2-stats.qza \
--o-visualization dada2-stats-summ.qzv
```

[View dada2-stats-summ.qzv](https://view.qiime2.org/?src=https%3A%2F%2Fdocs.qiime2.org%2Fjupyterbooks%2Fcancer-microbiome-intervention-tutorial%2Fdata%2F020-tutorial-upstream%2F040-denoising%2Fdada2-stats-summ.qzv)

## 4.3 檢視去噪後的metadata資料成份分析

```
qiime feature-table summarize \
    --i-table feature-table-0.qza \
    --o-feature-frequencies feature-frequencies.qza \
    --o-sample-frequencies sample-frequencies.qza \
    --o-summary feature-table-0-summ.qzv
```

[View feature-table-0-summ.qzv](https://view.qiime2.org/?src=https%3A%2F%2Fdocs.qiime2.org%2Fjupyterbooks%2Fcancer-microbiome-intervention-tutorial%2Fdata%2F020-tutorial-upstream%2F040-denoising%2Ffeature-table-0-summ.qzv)


```
qiime feature-table tabulate-seqs \
  --i-data asv-sequences-0.qza \
  --o-visualization asv-sequences-0-summ.qzv
```

[View asv-sequences-0-summ.qzv](https://view.qiime2.org/?src=https%3A%2F%2Fdocs.qiime2.org%2Fjupyterbooks%2Fcancer-microbiome-intervention-tutorial%2Fdata%2F020-tutorial-upstream%2F040-denoising%2Fasv-sequences-0-summ.qzv)


# 5. 篩選樣本資料

此前為了縮短練習時間，使用的metadata並不完整，所以要額外下載完整的輸出檔往下分析。下方兩個檔案均為步驟4：q2-dada2 plugin輸出檔

## 5.1 下載完整輸出檔

```
wget \
  -O 'feature-table.qza' \
  'https://docs.qiime2.org/jupyterbooks/cancer-microbiome-intervention-tutorial/data/030-tutorial-downstream/010-filtering/feature-table.qza'
```

[View feature-table.qza](https://view.qiime2.org/?src=https%3A%2F%2Fdocs.qiime2.org%2Fjupyterbooks%2Fcancer-microbiome-intervention-tutorial%2Fdata%2F030-tutorial-downstream%2F010-filtering%2Ffeature-table.qza)

```
wget \
  -O 'rep-seqs.qza' \
  'https://docs.qiime2.org/jupyterbooks/cancer-microbiome-intervention-tutorial/data/030-tutorial-downstream/010-filtering/rep-seqs.qza'
```

[View rep-seqs.qza](https://view.qiime2.org/?src=https%3A%2F%2Fdocs.qiime2.org%2Fjupyterbooks%2Fcancer-microbiome-intervention-tutorial%2Fdata%2F030-tutorial-downstream%2F010-filtering%2Frep-seqs.qza)

## 5.2 產生QIIME 2 View瀏覽檔

```
qiime feature-table summarize \
    --i-table feature-table.qza \
    --o-feature-frequencies feature-frequencies.qza \
    --o-sample-frequencies sample-frequencies.qza \
    --o-summary table.qzv
```
[View table.qzv](https://view.qiime2.org/?src=https%3A%2F%2Fdocs.qiime2.org%2Fjupyterbooks%2Fcancer-microbiome-intervention-tutorial%2Fdata%2F030-tutorial-downstream%2F010-filtering%2Ftable.qzv)

```
qiime feature-table tabulate-seqs \
  --i-data rep-seqs.qza \
  --o-visualization rep-seqs.qzv
```
[View rep-seqs.qzv](https://view.qiime2.org/?src=https%3A%2F%2Fdocs.qiime2.org%2Fjupyterbooks%2Fcancer-microbiome-intervention-tutorial%2Fdata%2F030-tutorial-downstream%2F010-filtering%2Frep-seqs.qzv)

## 5.3 取得autoFMT(自體糞便微生物群移植)樣本資料
篩選出autoFmtGroup欄位不為空白的樣本。

```
wget \
  -O 'sample-metadata.tsv' \
  'https://docs.qiime2.org/jupyterbooks/cancer-microbiome-intervention-tutorial/data/020-tutorial-upstream/020-metadata/sample-metadata.tsv'
  
qiime feature-table filter-samples \
  --i-table feature-table.qza \
  --m-metadata-file sample-metadata.tsv \
  --p-where 'autoFmtGroup IS NOT NULL' \
  --o-filtered-table autofmt-table.qza
```

[View autofmt-table.qza](https://view.qiime2.org/?src=https%3A%2F%2Fdocs.qiime2.org%2Fjupyterbooks%2Fcancer-microbiome-intervention-tutorial%2Fdata%2F030-tutorial-downstream%2F010-filtering%2Fautofmt-table.qza)

## 5.4 檢視autoFMT資料成份分析

```
qiime feature-table summarize \
    --i-table autofmt-table.qza \
    --o-feature-frequencies feature-frequencies.qza \
    --o-sample-frequencies sample-frequencies.qza \
    --o-summary autofmt-table-summ.qzv
```

## 5.5 針對細胞移植前十天到移植後七十天的資料進行分析
此資訊放在DayRelativeToNearestHCT欄裡

```
qiime feature-table filter-samples \
  --i-table autofmt-table.qza \
  --m-metadata-file sample-metadata.tsv \
  --p-where 'DayRelativeToNearestHCT BETWEEN -10 AND 70' \
  --o-filtered-table filtered-table-1.qza
```

[View filtered-table-1.qza](https://view.qiime2.org/?src=https%3A%2F%2Fdocs.qiime2.org%2Fjupyterbooks%2Fcancer-microbiome-intervention-tutorial%2Fdata%2F030-tutorial-downstream%2F010-filtering%2Ffiltered-table-1.qza)


## 5.6 若某特徵並未出現在至少兩個樣本中，則移除資料
（此步驟非必要，只是為了縮短運行時間）

```
qiime feature-table filter-features \
  --i-table filtered-table-1.qza \
  --p-min-samples 2 \
  --o-filtered-table filtered-table-2.qza
```

[View filtered-table-2.qza](https://view.qiime2.org/?src=https%3A%2F%2Fdocs.qiime2.org%2Fjupyterbooks%2Fcancer-microbiome-intervention-tutorial%2Fdata%2F030-tutorial-downstream%2F010-filtering%2Ffiltered-table-2.qza)

## 5.7 利用篩選後的資料表篩選序列資料

```
qiime feature-table filter-seqs \
  --i-data rep-seqs.qza \
  --i-table filtered-table-2.qza \
  --o-filtered-data filtered-sequences-1.qza
```

[View filtered-sequences-1.qza](https://view.qiime2.org/?src=https%3A%2F%2Fdocs.qiime2.org%2Fjupyterbooks%2Fcancer-microbiome-intervention-tutorial%2Fdata%2F030-tutorial-downstream%2F010-filtering%2Ffiltered-sequences-1.qza)


# 6. 針對515F / 806R primers間區域(16S rRNA 基因的 V4 變異區)訓練分類器

由於QIIME 2版本升級，但官網供下載的預訓練分類器並沒有同步升級，因此分類器需要自己產生。

## 6.1 下載NR99 (相似度99%以下)的SSU Reference

```
qiime rescript get-silva-data \
    --p-version '138.2' \
    --p-target 'SSURef_NR99' \
    --o-silva-sequences silva-138.2-ssu-nr99-rna-seqs.qza \
    --o-silva-taxonomy silva-138.2-ssu-nr99-tax.qza
```
此步驟耗時2m51.258s，依網速會有變動。

## 6.2 使用cull-seqs去除低品質序列
去除含>=5個的不確定序列及含有長度>=8的homopolymers。

```
qiime rescript cull-seqs \
    --i-sequences silva-138.2-ssu-nr99-rna-seqs.qza \
    --o-clean-sequences silva-138.2-ssu-nr99-seqs-cleaned.qza
```
此步驟耗時3m50.358s。

## 6.3 移除不符合以下標準的rRNA基因序列
條件：古菌(16S)>= 900 bp，細菌(16S)>= 1200 bp，以及真核生物(18S)>= 1400 bp。

```
qiime rescript filter-seqs-length-by-taxon \
    --i-sequences silva-138.2-ssu-nr99-seqs-cleaned.qza \
    --i-taxonomy silva-138.2-ssu-nr99-tax.qza \
    --p-labels Archaea Bacteria Eukaryota \
    --p-min-lens 900 1200 1400 \
    --o-filtered-seqs silva-138.2-ssu-nr99-seqs-filt.qza \
    --o-discarded-seqs silva-138.2-ssu-nr99-seqs-discard.qza 
```
此步驟耗時2m20.507s。

## 6.4 留下相似度97%以下的序列
此步驟不一定要做，只是示範用。

```
qiime rescript dereplicate \
    --i-sequences silva-138.2-ssu-nr99-seqs-filt.qza \
    --i-taxa silva-138.2-ssu-nr99-tax.qza \
    --p-perc-identity 0.97 \
    --p-mode 'lca' \
    --o-dereplicated-sequences silva-138.2-ssu-c97-seqs-derep-lca.qza \
    --o-dereplicated-taxa silva-138.2-ssu-c97-tax-derep-lca.qza
```
此步驟耗時104m57.927s。

下方步驟依舊使用NR99序列進行操作。

## 6.5 紀錄序列相同但分類不同的資料

```
qiime rescript dereplicate \
    --i-sequences silva-138.2-ssu-nr99-seqs-filt.qza  \
    --i-taxa silva-138.2-ssu-nr99-tax.qza \
    --p-mode 'uniq' \
    --o-dereplicated-sequences silva-138.2-ssu-nr99-seqs-derep-uniq.qza \
    --o-dereplicated-taxa silva-138.2-ssu-nr99-tax-derep-uniq.qza
```
此步驟耗時2m7.982s。

## 6.6 利用515F / 806R primers篩選序列

```
qiime feature-classifier extract-reads \
    --i-sequences silva-138.2-ssu-nr99-seqs-derep-uniq.qza \
    --p-f-primer GTGYCAGCMGCCGCGGTAA \
    --p-r-primer GGACTACNVGGGTWTCTAAT \
    --p-n-jobs 2 \
    --p-read-orientation 'forward' \
    --o-reads silva-138.2-ssu-nr99-seqs-515f-806r.qza \
    --o-read-extraction-stats silva-138.2-ssu-nr99-seqs-515f-806r_stats.qza
```
此步驟耗時2m46.385s。

## 6.7 篩除相同序列
由於此步驟處理的是515F / 806R間序列，因此有些序列雖然全長有差異，但此區域序列或許會相同。

```
qiime rescript dereplicate \
    --i-sequences silva-138.2-ssu-nr99-seqs-515f-806r.qza \
    --i-taxa silva-138.2-ssu-nr99-tax-derep-uniq.qza \
    --p-mode 'uniq' \
    --o-dereplicated-sequences silva-138.2-ssu-nr99-seqs-515f-806r-uniq.qza \
    --o-dereplicated-taxa  silva-138.2-ssu-nr99-tax-515f-806r-derep-uniq.qza
```
此步驟耗時1m3.195s。

## 6.8 針對處理好的515F / 806R間序列，使用Naive Bayes做分類器

```
qiime feature-classifier fit-classifier-naive-bayes \
    --i-reference-reads silva-138.2-ssu-nr99-seqs-515f-806r-uniq.qza \
    --i-reference-taxonomy silva-138.2-ssu-nr99-tax-515f-806r-derep-uniq.qza \
    --o-classifier silva-138.2-ssu-nr99-515f-806r-classifier.qza
```
此步驟耗時7m49.715s。


# 7. 針對篩選後樣本做Taxonomic annotation（物種分類）

## 7.1 用做好的NR99 16S V4分類器評估篩選後樣本
因為用的是新建的分類器，資料量較足，所以和官網結果比起來，有更多樣品得到更細節的分類，所以從此步驟之後，連結中的官網檔案僅供參考，會和實作結果有落差。

```
qiime feature-classifier classify-sklearn \
  --i-classifier silva-138.2-ssu-nr99-515f-806r-classifier.qza \
  --i-reads filtered-sequences-1.qza \
  --o-classification taxonomy.qza
```
[View taxonomy.qza](https://view.qiime2.org/?src=https%3A%2F%2Fdocs.qiime2.org%2Fjupyterbooks%2Fcancer-microbiome-intervention-tutorial%2Fdata%2F030-tutorial-downstream%2F020-taxonomy%2Ftaxonomy.qza)

## 7.2 產生數據統整檔

```
qiime metadata tabulate \
  --m-input-file taxonomy.qza \
  --o-visualization taxonomy.qzv
```
[View taxonomy.qzv](https://view.qiime2.org/?src=https%3A%2F%2Fdocs.qiime2.org%2Fjupyterbooks%2Fcancer-microbiome-intervention-tutorial%2Fdata%2F030-tutorial-downstream%2F020-taxonomy%2Ftaxonomy.qzv)

## 7.3 依分類結果篩選序列
條件：不含p__（代表沒有分到類）及屬於葉綠體或粒線體的序列會被剔除。

```
qiime taxa filter-table \
  --i-table filtered-table-2.qza \
  --i-taxonomy taxonomy.qza \
  --p-mode contains \
  --p-include p__ \
  --p-exclude 'p__;,Chloroplast,Mitochondria' \
  --o-filtered-table filtered-table-3.qza
```
[View filtered-table-3.qza](https://view.qiime2.org/?src=https%3A%2F%2Fdocs.qiime2.org%2Fjupyterbooks%2Fcancer-microbiome-intervention-tutorial%2Fdata%2F030-tutorial-downstream%2F020-taxonomy%2Ffiltered-table-3.qza)

## 7.4 刪除序列數太少的樣本
移除序列數<10,000的樣本。

```
qiime feature-table filter-samples \
  --i-table filtered-table-3.qza \
  --p-min-frequency 10000 \
  --o-filtered-table filtered-table-4.qza
```
[View filtered-table-4.qza](https://view.qiime2.org/?src=https%3A%2F%2Fdocs.qiime2.org%2Fjupyterbooks%2Fcancer-microbiome-intervention-tutorial%2Fdata%2F030-tutorial-downstream%2F020-taxonomy%2Ffiltered-table-4.qza)

## 7.5 依篩選結果清理序列檔

```
qiime feature-table filter-seqs \
  --i-data rep-seqs.qza \
  --i-table filtered-table-4.qza \
  --o-filtered-data filtered-sequences-2.qza
```
[View filtered-sequences-2.qza](https://view.qiime2.org/?src=https%3A%2F%2Fdocs.qiime2.org%2Fjupyterbooks%2Fcancer-microbiome-intervention-tutorial%2Fdata%2F030-tutorial-downstream%2F020-taxonomy%2Ffiltered-sequences-2.qza)

## 7.6 產生分類結果分析圖

```
qiime taxa barplot \
  --i-table filtered-table-4.qza \
  --i-taxonomy taxonomy.qza \
  --m-metadata-file sample-metadata.tsv \
  --o-visualization taxa-bar-plots-1.qzv
```
[View taxa-bar-plots-1.qzv](https://view.qiime2.org/?src=https%3A%2F%2Fdocs.qiime2.org%2Fjupyterbooks%2Fcancer-microbiome-intervention-tutorial%2Fdata%2F030-tutorial-downstream%2F020-taxonomy%2Ftaxa-bar-plots-1.qzv)

## 7.7 用清理後的序列建演化樹

```
qiime phylogeny align-to-tree-mafft-fasttree \
  --i-sequences filtered-sequences-2.qza \
  --output-dir phylogeny-align-to-tree-mafft-fasttree
```
結果在phylogeny-align-to-tree-mafft-fasttree資料夾內。

[View alignment.qza](https://view.qiime2.org/?src=https%3A%2F%2Fdocs.qiime2.org%2Fjupyterbooks%2Fcancer-microbiome-intervention-tutorial%2Fdata%2F030-tutorial-downstream%2F030-phylogeny%2Fphylogeny-align-to-tree-mafft-fasttree%2Falignment.qza)

[View masked_alignment.qza](https://view.qiime2.org/?src=https%3A%2F%2Fdocs.qiime2.org%2Fjupyterbooks%2Fcancer-microbiome-intervention-tutorial%2Fdata%2F030-tutorial-downstream%2F030-phylogeny%2Fphylogeny-align-to-tree-mafft-fasttree%2Fmasked_alignment.qza)

[View tree.qza](https://view.qiime2.org/?src=https%3A%2F%2Fdocs.qiime2.org%2Fjupyterbooks%2Fcancer-microbiome-intervention-tutorial%2Fdata%2F030-tutorial-downstream%2F030-phylogeny%2Fphylogeny-align-to-tree-mafft-fasttree%2Ftree.qza)

[View rooted_tree.qza](https://view.qiime2.org/?src=https%3A%2F%2Fdocs.qiime2.org%2Fjupyterbooks%2Fcancer-microbiome-intervention-tutorial%2Fdata%2F030-tutorial-downstream%2F030-phylogeny%2Fphylogeny-align-to-tree-mafft-fasttree%2Frooted_tree.qza)

此步驟產生的是文字檔，QIIME 2並未提供圖形化工具，可用[iTOL](https://itol.embl.de/)畫樹。
<img width="870" height="866" alt="image" src="https://github.com/user-attachments/assets/02eae0f4-782b-44ff-af9f-de7a1084844c" />

# 8. 多樣性分析

## 8.1 產生篩選後結果的統整檔

```
qiime feature-table summarize \
    --i-table filtered-table-4.qza \
    --o-feature-frequencies feature-frequencies.qza \
    --o-sample-frequencies sample-frequencies.qza \
    --o-summary filtered-table-4-summ.qzv
```
[View filtered-table-4-summ.qzv](https://view.qiime2.org/?src=https%3A%2F%2Fdocs.qiime2.org%2Fjupyterbooks%2Fcancer-microbiome-intervention-tutorial%2Fdata%2F030-tutorial-downstream%2F040-even-sampling%2Ffiltered-table-4-summ.qzv)

## 8.2 設定sampling depth
檢視不同sampling depth（分析用樣本的序列數，會設固定值，並針對每個樣本取指定數量不重複的子樣本做分析。數量不足的樣本會被捨棄）的Alpha diversity（單一地點、單一群落或單一樣本內的物種多樣性），可依此結果評估選用多少的sampling depth較合理。

```
qiime diversity alpha-rarefaction \
  --i-table filtered-table-4.qza \
  --p-metrics shannon \
  --m-metadata-file sample-metadata.tsv \
  --p-max-depth 33000 \
  --o-visualization shannon-rarefaction-plot.qzv
```
[View shannon-rarefaction-plot.qzv](https://view.qiime2.org/?src=https%3A%2F%2Fdocs.qiime2.org%2Fjupyterbooks%2Fcancer-microbiome-intervention-tutorial%2Fdata%2F030-tutorial-downstream%2F040-even-sampling%2Fshannon-rarefaction-plot.qzv)

## 8.3 基本Beta diversity分析
檢視在指定sampling depth（10,000）下的Beta diversity(衡量不同地點、棲息地或樣本之間的物種多樣性)。

```
qiime diversity beta-rarefaction \
  --i-table filtered-table-4.qza \
  --p-metric braycurtis \
  --p-clustering-method nj \
  --p-sampling-depth 10000 \
  --m-metadata-file sample-metadata.tsv \
  --o-visualization braycurtis-rarefaction-plot.qzv
```
[View braycurtis-rarefaction-plot.qzv](https://view.qiime2.org/?src=https%3A%2F%2Fdocs.qiime2.org%2Fjupyterbooks%2Fcancer-microbiome-intervention-tutorial%2Fdata%2F030-tutorial-downstream%2F040-even-sampling%2Fbraycurtis-rarefaction-plot.qzv)

## 8.4 計算Core phylogenetic diversity metrics

```
qiime diversity core-metrics-phylogenetic \
  --i-phylogeny phylogeny-align-to-tree-mafft-fasttree/rooted_tree.qza \
  --i-table filtered-table-4.qza \
  --p-sampling-depth 10000 \
  --m-metadata-file sample-metadata.tsv \
  --output-dir diversity-core-metrics-phylogenetic
```
結果在diversity-core-metrics-phylogenetic資料夾內。

[View rarefied_table.qza](https://view.qiime2.org/?src=https%3A%2F%2Fdocs.qiime2.org%2Fjupyterbooks%2Fcancer-microbiome-intervention-tutorial%2Fdata%2F030-tutorial-downstream%2F050-core-metrics%2Fdiversity-core-metrics-phylogenetic%2Frarefied_table.qza)

[View faith_pd_vector.qza](https://view.qiime2.org/?src=https%3A%2F%2Fdocs.qiime2.org%2Fjupyterbooks%2Fcancer-microbiome-intervention-tutorial%2Fdata%2F030-tutorial-downstream%2F050-core-metrics%2Fdiversity-core-metrics-phylogenetic%2Ffaith_pd_vector.qza)

[View observed_features_vector.qza](https://view.qiime2.org/?src=https%3A%2F%2Fdocs.qiime2.org%2Fjupyterbooks%2Fcancer-microbiome-intervention-tutorial%2Fdata%2F030-tutorial-downstream%2F050-core-metrics%2Fdiversity-core-metrics-phylogenetic%2Fobserved_features_vector.qza)

[View shannon_vector.qza](https://view.qiime2.org/?src=https%3A%2F%2Fdocs.qiime2.org%2Fjupyterbooks%2Fcancer-microbiome-intervention-tutorial%2Fdata%2F030-tutorial-downstream%2F050-core-metrics%2Fdiversity-core-metrics-phylogenetic%2Fshannon_vector.qza)

[View evenness_vector.qza](https://view.qiime2.org/?src=https%3A%2F%2Fdocs.qiime2.org%2Fjupyterbooks%2Fcancer-microbiome-intervention-tutorial%2Fdata%2F030-tutorial-downstream%2F050-core-metrics%2Fdiversity-core-metrics-phylogenetic%2Fevenness_vector.qza)

[View unweighted_unifrac_distance_matrix.qza](https://view.qiime2.org/?src=https%3A%2F%2Fdocs.qiime2.org%2Fjupyterbooks%2Fcancer-microbiome-intervention-tutorial%2Fdata%2F030-tutorial-downstream%2F050-core-metrics%2Fdiversity-core-metrics-phylogenetic%2Funweighted_unifrac_distance_matrix.qza)

[View weighted_unifrac_distance_matrix.qza](https://view.qiime2.org/?src=https%3A%2F%2Fdocs.qiime2.org%2Fjupyterbooks%2Fcancer-microbiome-intervention-tutorial%2Fdata%2F030-tutorial-downstream%2F050-core-metrics%2Fdiversity-core-metrics-phylogenetic%2Fweighted_unifrac_distance_matrix.qza)

[View jaccard_distance_matrix.qza](https://view.qiime2.org/?src=https%3A%2F%2Fdocs.qiime2.org%2Fjupyterbooks%2Fcancer-microbiome-intervention-tutorial%2Fdata%2F030-tutorial-downstream%2F050-core-metrics%2Fdiversity-core-metrics-phylogenetic%2Fjaccard_distance_matrix.qza)

[View bray_curtis_distance_matrix.qza](https://view.qiime2.org/?src=https%3A%2F%2Fdocs.qiime2.org%2Fjupyterbooks%2Fcancer-microbiome-intervention-tutorial%2Fdata%2F030-tutorial-downstream%2F050-core-metrics%2Fdiversity-core-metrics-phylogenetic%2Fbray_curtis_distance_matrix.qza)

[View unweighted_unifrac_pcoa_results.qza](https://view.qiime2.org/?src=https%3A%2F%2Fdocs.qiime2.org%2Fjupyterbooks%2Fcancer-microbiome-intervention-tutorial%2Fdata%2F030-tutorial-downstream%2F050-core-metrics%2Fdiversity-core-metrics-phylogenetic%2Funweighted_unifrac_pcoa_results.qza)

[View weighted_unifrac_pcoa_results.qza](https://view.qiime2.org/?src=https%3A%2F%2Fdocs.qiime2.org%2Fjupyterbooks%2Fcancer-microbiome-intervention-tutorial%2Fdata%2F030-tutorial-downstream%2F050-core-metrics%2Fdiversity-core-metrics-phylogenetic%2Fweighted_unifrac_pcoa_results.qza)

[View jaccard_pcoa_results.qza](https://view.qiime2.org/?src=https%3A%2F%2Fdocs.qiime2.org%2Fjupyterbooks%2Fcancer-microbiome-intervention-tutorial%2Fdata%2F030-tutorial-downstream%2F050-core-metrics%2Fdiversity-core-metrics-phylogenetic%2Fjaccard_pcoa_results.qza)

[View bray_curtis_pcoa_results.qza](https://view.qiime2.org/?src=https%3A%2F%2Fdocs.qiime2.org%2Fjupyterbooks%2Fcancer-microbiome-intervention-tutorial%2Fdata%2F030-tutorial-downstream%2F050-core-metrics%2Fdiversity-core-metrics-phylogenetic%2Fbray_curtis_pcoa_results.qza)

[View unweighted_unifrac_emperor.qzv](https://view.qiime2.org/?src=https%3A%2F%2Fdocs.qiime2.org%2Fjupyterbooks%2Fcancer-microbiome-intervention-tutorial%2Fdata%2F030-tutorial-downstream%2F050-core-metrics%2Fdiversity-core-metrics-phylogenetic%2Funweighted_unifrac_emperor.qzv)

[View weighted_unifrac_emperor.qzv](https://view.qiime2.org/?src=https%3A%2F%2Fdocs.qiime2.org%2Fjupyterbooks%2Fcancer-microbiome-intervention-tutorial%2Fdata%2F030-tutorial-downstream%2F050-core-metrics%2Fdiversity-core-metrics-phylogenetic%2Fweighted_unifrac_emperor.qzv)

[View jaccard_emperor.qzv](https://view.qiime2.org/?src=https%3A%2F%2Fdocs.qiime2.org%2Fjupyterbooks%2Fcancer-microbiome-intervention-tutorial%2Fdata%2F030-tutorial-downstream%2F050-core-metrics%2Fdiversity-core-metrics-phylogenetic%2Fjaccard_emperor.qzv)

[View bray_curtis_emperor.qzv](https://view.qiime2.org/?src=https%3A%2F%2Fdocs.qiime2.org%2Fjupyterbooks%2Fcancer-microbiome-intervention-tutorial%2Fdata%2F030-tutorial-downstream%2F050-core-metrics%2Fdiversity-core-metrics-phylogenetic%2Fbray_curtis_emperor.qzv)

## 8.5 Alpha diversity

### 8.5.1 基本分析
利用Core phylogenetic diversity metrics產生的Observed features（樣本內物種數）結果進一步分析Alpha diversity。

```
qiime diversity alpha-group-significance \
  --i-alpha-diversity diversity-core-metrics-phylogenetic/observed_features_vector.qza \
  --m-metadata-file sample-metadata.tsv \
  --o-visualization alpha-group-sig-obs-feats.qzv
```
[View alpha-group-sig-obs-feats.qzv](https://view.qiime2.org/?src=https%3A%2F%2Fdocs.qiime2.org%2Fjupyterbooks%2Fcancer-microbiome-intervention-tutorial%2Fdata%2F030-tutorial-downstream%2F060-alpha-diversity%2Falpha-group-sig-obs-feats.qzv)

### 8.5.2 建立Linear Mixed Effects
此步驟為分析有重複測量的資料用。在此範例中，取Observed features和day-relative-to-fmt（糞便微生物移植的天數）為X及Y軸，以PatientID做random effect，以autoFmtGroup做分群。

```
qiime longitudinal linear-mixed-effects \
  --m-metadata-file sample-metadata.tsv diversity-core-metrics-phylogenetic/observed_features_vector.qza \
  --p-state-column day-relative-to-fmt \
  --p-group-columns autoFmtGroup \
  --p-individual-id-column PatientID \
  --p-metric observed_features \
  --o-visualization lme-obs-features-treatmentVScontrol.qzv
```
[View lme-obs-features-treatmentVScontrol.qzv](https://view.qiime2.org/?src=https%3A%2F%2Fdocs.qiime2.org%2Fjupyterbooks%2Fcancer-microbiome-intervention-tutorial%2Fdata%2F030-tutorial-downstream%2F060-alpha-diversity%2Flme-obs-features-treatmentVScontrol.qzv)

## 8.6 Beta diversity

### 8.6.1 建立UMAP
利用Core phylogenetic diversity metrics產生的UniFrac distance matrices（不同環境樣本之間群落結構差異）結果進一步分析Beta diversity。
使用Unweighted UniFrac（僅考慮物種有無）做分析。另有Weighted UniFrac，其會考慮相對豐度（該物種佔比）可用。

```
qiime diversity umap \
  --i-distance-matrix diversity-core-metrics-phylogenetic/unweighted_unifrac_distance_matrix.qza \
  --o-umap uu-umap.qza
```
[View uu-umap.qza](https://view.qiime2.org/?src=https%3A%2F%2Fdocs.qiime2.org%2Fjupyterbooks%2Fcancer-microbiome-intervention-tutorial%2Fdata%2F030-tutorial-downstream%2F070-beta-diversity%2Fuu-umap.qza)

### 8.6.2 整合Unweighted UniFrac及其他Core phylogenetic diversity metrics

```
qiime metadata tabulate \
  --m-input-file sample-metadata.tsv uu-umap.qza diversity-core-metrics-phylogenetic/faith_pd_vector.qza diversity-core-metrics-phylogenetic/evenness_vector.qza diversity-core-metrics-phylogenetic/shannon_vector.qza \
  --o-visualization expanded-metadata-summ.qzv
```
[View expanded-metadata-summ.qzv](https://view.qiime2.org/?src=https%3A%2F%2Fdocs.qiime2.org%2Fjupyterbooks%2Fcancer-microbiome-intervention-tutorial%2Fdata%2F030-tutorial-downstream%2F070-beta-diversity%2Fexpanded-metadata-summ.qzv)

### 8.6.3 產生物種分佈結果

```
qiime taxa barplot \
  --i-table filtered-table-4.qza \
  --i-taxonomy taxonomy.qza \
  --m-metadata-file sample-metadata.tsv uu-umap.qza diversity-core-metrics-phylogenetic/faith_pd_vector.qza diversity-core-metrics-phylogenetic/evenness_vector.qza diversity-core-metrics-phylogenetic/shannon_vector.qza \
  --o-visualization taxa-bar-plots-2.qzv
```
[View taxa-bar-plots-2.qzv](https://view.qiime2.org/?src=https%3A%2F%2Fdocs.qiime2.org%2Fjupyterbooks%2Fcancer-microbiome-intervention-tutorial%2Fdata%2F030-tutorial-downstream%2F070-beta-diversity%2Ftaxa-bar-plots-2.qzv)

### 8.6.4 在分析中併入造血幹細胞移植週數進行分析

```
qiime emperor plot \
  --i-pcoa uu-umap.qza \
  --m-metadata-file sample-metadata.tsv uu-umap.qza diversity-core-metrics-phylogenetic/faith_pd_vector.qza diversity-core-metrics-phylogenetic/evenness_vector.qza diversity-core-metrics-phylogenetic/shannon_vector.qza \
  --p-custom-axes week-relative-to-hct \
  --o-visualization uu-umap-emperor-w-time.qzv
  
qiime emperor plot \
  --i-pcoa diversity-core-metrics-phylogenetic/unweighted_unifrac_pcoa_results.qza \
  --m-metadata-file sample-metadata.tsv uu-umap.qza diversity-core-metrics-phylogenetic/faith_pd_vector.qza diversity-core-metrics-phylogenetic/evenness_vector.qza diversity-core-metrics-phylogenetic/shannon_vector.qza \
  --p-custom-axes week-relative-to-hct \
  --o-visualization uu-pcoa-emperor-w-time.qzv
```
[View uu-umap-emperor-w-time.qzv](https://view.qiime2.org/?src=https%3A%2F%2Fdocs.qiime2.org%2Fjupyterbooks%2Fcancer-microbiome-intervention-tutorial%2Fdata%2F030-tutorial-downstream%2F070-beta-diversity%2Fuu-umap-emperor-w-time.qzv)
[View uu-pcoa-emperor-w-time.qzv](https://view.qiime2.org/?src=https%3A%2F%2Fdocs.qiime2.org%2Fjupyterbooks%2Fcancer-microbiome-intervention-tutorial%2Fdata%2F030-tutorial-downstream%2F070-beta-diversity%2Fuu-pcoa-emperor-w-time.qzv)


# 9. Longitudinal microbiome analysis（縱向微生物相分析）

## 9.1 建立longitudinal analysis的feature table

```
qiime taxa collapse \
  --i-table filtered-table-4.qza \
  --i-taxonomy taxonomy.qza \
  --p-level 6 \
  --o-collapsed-table genus-table.qza
```
[View genus-table.qza](https://view.qiime2.org/?src=https%3A%2F%2Fdocs.qiime2.org%2Fjupyterbooks%2Fcancer-microbiome-intervention-tutorial%2Fdata%2F030-tutorial-downstream%2F080-longitudinal%2Fgenus-table.qza)

## 9.2 篩選資料，使每個屬的豐度在至少10%的樣本中至少達到1%

```
qiime feature-table filter-features-conditionally \
  --i-table genus-table.qza \
  --p-prevalence 0.1 \
  --p-abundance 0.01 \
  --o-filtered-table filtered-genus-table.qza
```
[View filtered-genus-table.qza](https://view.qiime2.org/?src=https%3A%2F%2Fdocs.qiime2.org%2Fjupyterbooks%2Fcancer-microbiome-intervention-tutorial%2Fdata%2F030-tutorial-downstream%2F080-longitudinal%2Ffiltered-genus-table.qza)

## 9.3 將特徵表中的計數轉換為相對頻率

```
qiime feature-table relative-frequency \
  --i-table filtered-genus-table.qza \
  --o-relative-frequency-table genus-rf-table.qza
```

## 9.4 產生波動率圖
基於造血幹細胞移植週數製圖

```
qiime longitudinal volatility \
  --i-table genus-rf-table.qza \
  --p-state-column week-relative-to-hct \
  --m-metadata-file sample-metadata.tsv uu-umap.qza diversity-core-metrics-phylogenetic/faith_pd_vector.qza diversity-core-metrics-phylogenetic/evenness_vector.qza diversity-core-metrics-phylogenetic/shannon_vector.qza \
  --p-individual-id-column PatientID \
  --p-default-group-column autoFmtGroup \
  --o-visualization volatility-plot-1.qzv
```
[View volatility-plot-1.qzv](https://view.qiime2.org/?src=https%3A%2F%2Fdocs.qiime2.org%2Fjupyterbooks%2Fcancer-microbiome-intervention-tutorial%2Fdata%2F030-tutorial-downstream%2F080-longitudinal%2Fvolatility-plot-1.qzv)

## 9.5 特徵波動性
利用supervised regression，識別和造血幹細胞移植週數最相關的特徵

```
qiime longitudinal feature-volatility \
  --i-table filtered-genus-table.qza \
  --m-metadata-file sample-metadata.tsv uu-umap.qza diversity-core-metrics-phylogenetic/faith_pd_vector.qza diversity-core-metrics-phylogenetic/evenness_vector.qza diversity-core-metrics-phylogenetic/shannon_vector.qza \
  --p-state-column week-relative-to-hct \
  --p-individual-id-column PatientID \
  --output-dir longitudinal-feature-volatility
```
輸出結果位於longitudinal-feature-volatility資料夾中。

[View filtered_table.qza](https://view.qiime2.org/?src=https%3A%2F%2Fdocs.qiime2.org%2Fjupyterbooks%2Fcancer-microbiome-intervention-tutorial%2Fdata%2F030-tutorial-downstream%2F080-longitudinal%2Flongitudinal-feature-volatility%2Ffiltered_table.qza)

[View feature_importance.qza](https://view.qiime2.org/?src=https%3A%2F%2Fdocs.qiime2.org%2Fjupyterbooks%2Fcancer-microbiome-intervention-tutorial%2Fdata%2F030-tutorial-downstream%2F080-longitudinal%2Flongitudinal-feature-volatility%2Ffeature_importance.qza)

[View volatility_plot.qzv](https://view.qiime2.org/?src=https%3A%2F%2Fdocs.qiime2.org%2Fjupyterbooks%2Fcancer-microbiome-intervention-tutorial%2Fdata%2F030-tutorial-downstream%2F080-longitudinal%2Flongitudinal-feature-volatility%2Fvolatility_plot.qzv)

[View accuracy_results.qzv](https://view.qiime2.org/?src=https%3A%2F%2Fdocs.qiime2.org%2Fjupyterbooks%2Fcancer-microbiome-intervention-tutorial%2Fdata%2F030-tutorial-downstream%2F080-longitudinal%2Flongitudinal-feature-volatility%2Faccuracy_results.qzv)

[View sample_estimator.qza](https://view.qiime2.org/?src=https%3A%2F%2Fdocs.qiime2.org%2Fjupyterbooks%2Fcancer-microbiome-intervention-tutorial%2Fdata%2F030-tutorial-downstream%2F080-longitudinal%2Flongitudinal-feature-volatility%2Fsample_estimator.qza)


---

原始資料來源：https://docs.qiime2.org/jupyterbooks/cancer-microbiome-intervention-tutorial/index.html
此版本非最新版，有些指令需調整後才能正確執行。

# 1. 安裝

在有Conda的Linux機器上：
```
`conda update conda`
`conda env create \`
  `--name rachis-qiime2-2026.7 \`
  `--file https://raw.githubusercontent.com/qiime2/distributions/refs/heads/dev/2026.7/qiime2/released/rachis-qiime2-linux-64-conda.yml`
```

測試是否安裝成功:
`conda deactivate`
`conda activate rachis-qiime2-2026.7`
`qiime info`

# 2. 取得測試用metadata資料內容

`wget \`
  `-O 'sample-metadata.tsv' \`
  `'https://docs.qiime2.org/jupyterbooks/cancer-microbiome-intervention-tutorial/data/020-tutorial-upstream/020-metadata/sample-metadata.tsv'`

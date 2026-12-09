# 1. 建立環境

## 1.1. 安裝OpenMM

OpenMM可以用Conda或pip安裝。安裝時有分基礎版和CUDA版，而CUDA有多個版本，依操作電腦的CUDA驅動版本決定要裝哪個。

首先，若顯卡為NVIDIA，則確認電腦的CUDA驅動版本：
```
nvidia-smi
```

若驅動為13開頭，則安裝指令如下：

Conda版安裝指令：
```
conda install -c conda-forge openmm cuda-version=13
```

pip版安裝指令：
```
pip install openmm[cuda13]
```

若驅動為12開頭，把13改為12即可。

另外，若顯卡為AMD，則安裝指令為：
```
pip install openmm[hip7]
```

依驅動版本決定是否要安裝hip6。


## 1.2. 安裝PDBFixer

由於蛋白質結構檔有時會有缺失，影響模擬運算，所以要裝PDBFixer補足結構。

安裝指令：
```
pip install pdbfixer
```


# 2. 建立蛋白質模擬檔

## 2.1. 使用PDBFixer修復蛋白質結構

先到PDB下載7GAG.cif。

程式及註解：

```
#載入PDBFixer。
from pdbfixer import PDBFixer

#載入OpenMM。
from openmm.app import PDBxFile

#載入PDB的mmCIF檔案。
fixer = PDBFixer(filename='7GAG.cif')

#找出缺失的結構資料。
fixer.findMissingResidues()

#找出非標準化胺基酸，並用標準化胺基酸取代。
fixer.findNonstandardResidues()
fixer.replaceNonstandardResidues()

#移除異質分子
fixer.removeHeterogens(True)

#找出並補充缺失原子。
fixer.findMissingAtoms()
fixer.addMissingAtoms()

#輸出修復好的的mmCIF檔案。
PDBxFile.writeFile(fixer.topology, fixer.positions, open('7GAG_S1.cif', 'w'))
```

## 2.2. 使用OpenMM內建的Modeller加入人體體液環境
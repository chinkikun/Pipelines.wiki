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


# 2. 建立蛋白質模擬環境檔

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

#移除包含水的異質分子
pdb.removeHeterogens(False)

#找出並補充缺失原子。
fixer.findMissingAtoms()
fixer.addMissingAtoms()

#輸出修復好的的mmCIF檔案。
PDBxFile.writeFile(fixer.topology, fixer.positions, open('7GAG_S1.cif', 'w'))
```

## 2.2. 使用OpenMM內建的Modeller加入人體體液環境

程式及註解：

```
#載入OpenMM。
from openmm.app import *
from openmm import *
from openmm.unit import *

#載入PDBFixer修復後的的mmCIF檔案。
pdb = PDBxFile('7GAG_S1.cif')

#載入charmm36m力場和CHARMM修改版TIP3P水模式，其中力場敘述了分子能量和結構之間的關係，水模式則針對水設定分子力場。
#使用前需確認配套關係。
forcefield = ForceField('charmm36_2024.xml', 'charmm36_2024/water.xml')

#為蛋白質開一個Modeller物件供處理。
modeller = Modeller(pdb.topology, pdb.positions)

#依力場、水模式及PH值設定加氫，7.4是人體PH值，但程式預設為7。
modeller.addHydrogens(forcefield, pH=7.4)

#依力場和水模式設定加水盒，用model指定水模式，用padding設定水盒要比蛋白質大多少，目前設定是一側多1.2nm，用boxShape指定水盒形狀，十二面體可以用最少的水包住蛋白質，減少角落純水的運算浪費，並用ionicStrength指定預設NaCl的濃度，0.154M和人體體液等張。
modeller.addSolvent(forcefield, model='tip3p', padding=2.4*nanometer, boxShape='dodecahedron', ionicStrength=0.154*molar, positiveIon='Na+', negativeIon='Cl-', neutralize=True)

PDBxFile.writeFile(modeller.topology, modeller.positions, open('7GAG_waterBox.cif', 'w'))
```


# 3. 進行蛋白質模擬

## 3.1. 能量最小化

程式及註解：

```
#載入OpenMM。
from openmm.app import *
from openmm import *
from openmm.unit import *

#載入PDB的mmCIF檔案。
pdb = PDBFixer(filename='7GAG_waterBox.cif')

#載入charmm36m力場和TIP3P水模式。
forcefield = ForceField('charmm36_2024.xml', 'charmm36_2024/water.xml')

#利用設定的forcefield和載入的蛋白質，以PME(particle mesh Ewald)算長程靜電交互作用，交互作用設定1.2nm的截斷距離，並從1nm開始套用Potential-switch，且對所有包含氫原子的鍵結長度進行約束。
system = forcefield.createSystem(modeller.topology, nonbondedMethod=PME, nonbondedCutoff=1.2*nanometer, switchDistance=1*nanometer, constraints=HBonds)

#利用Nosé-Hoover Integrator，在310K，collision frequency1 ps⁻¹以及步長1fs的條件下模擬。
integrator = NoseHooverIntegrator(310*kelvin, 1/picosecond, 1*femtosecond)

#採用中等精確度模式運算
properties = {'CudaPrecision': 'mixed'}

#利用設定的system和integrator對輸入蛋白質在CUDA下進行模擬，結果放到simulation。
simulation = Simulation(modeller.topology, system, integrator, platform, properties)

#設定初始原子位置。
simulation.context.setPositions(modeller.positions)

#執行局部能量最小化，最多跑100,000步後停止。
simulation.minimizeEnergy(maxIterations=100000)

#輸出能量最小化結果到'7GAG_minimize.cif'
state = simulation.context.getState(getPositions=True, getEnergy=True)
PDBxFile.writeFile(simulation.topology, state.getPositions(), open('7GAG_minimize.cif', 'w'))
```


## 3.2. NVT+NPT模擬

於上述程式下接程式及註解：

```
#將平衡結果輸出到'7GAG_Equilibration.dcd'，每經過1000個時間步長（time steps）就寫入一次結構。
simulation.reporters.append(DCDReporter('7GAG_Equilibration.dcd', 1000))

#每經過1000個時間步長就將目前的消耗時間(s)、步數、系統的位能（potential energy）、溫度、體積和密度輸出到'7GAG_Equilibration_Report.txt'。
simulation.reporters.append(StateDataReporter('7GAG_Equilibration_Report.txt', 1000, elapsedTime=True, step=True, potentialEnergy=True, temperature=True, volume=True, density=True))

#進行1ns的NVT模擬
simulation.step(1000000)

#轉NPT平衡1ns
#增加壓力設定
system.addForce(MonteCarloBarostat(1*bar, 310*kelvin))

#保留座標和速度
simulation.context.reinitialize(preserveState=True)            

#進行1ns的NPT模擬
simulation.step(1000000)

#輸出平衡最終結果到'7GAG_Equilibration.cif'
state = simulation.context.getState(getPositions=True, getEnergy=True)
PDBxFile.writeFile(simulation.topology, state.getPositions(), open('7GAG_Equilibration.cif', 'w'))

#清除報告
simulation.reporters.clear() 
```


## 3.3.產出模擬結果

於上述程式下接程式及註解：

```
#進行200ns的模擬產出
#改成一步2fs
integrator.setStepSize(2*femtosecond)

#產出模擬輸出
simulation.reporters.append(DCDReporter('7GAG_Production.dcd', 50000))
simulation.reporters.append(StateDataReporter('7GAG_Production_Report.txt', 50000, step=True, potentialEnergy=True, temperature=True))
simulation.step(100000000)
```


***
上述設定參考以下資料：

[OpenMM設定](https://docs.openmm.org/latest/userguide/index.html)

[PDBFixer設定](https://htmlpreview.github.io/?https://github.com/openmm/pdbfixer/blob/master/Manual.html)

[MD人體體液環境參數參考文獻](https://pmc.ncbi.nlm.nih.gov/articles/PMC11590544/#Sec2)

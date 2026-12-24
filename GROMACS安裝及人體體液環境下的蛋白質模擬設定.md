# 1. GROMACS安裝

## 1.1. 下載GROMACS

下載連結：[https://ftp.gromacs.org/gromacs/gromacs-2026.4.tar.gz](https://ftp.gromacs.org/gromacs/gromacs-2026.4.tar.gz)

將檔案下載到目標資料夾後，移至該資料夾內進行安裝。

## 1.2. 安裝GROMACS

先解壓縮，進入資料夾，建立build資料夾後，進入build資料夾進行操作。

```
tar xfz gromacs-2026.4.tar.gz
cd gromacs-2026.4
mkdir build
cd build
```

官網提供的指令僅供安裝CPU版本GROMACS，但為了更好執行，需依以下指令安裝CUDA及MPI版本，供GPU及單機多卡／多核或跨節點叢集運算：

```
cmake .. -DGMX_BUILD_OWN_FFTW=ON -DREGRESSIONTEST_DOWNLOAD=ON -DGMX_GPU=CUDA -DCUDAToolkit_ROOT=/usr/local/cuda-13.1 -DGMX_MPI=ON
make
make check
sudo make install
```

之後則可利用source指定執行指令：

```
source /usr/local/gromacs/bin/GMXRC
```


# 


***

上述設定參考以下資料：

[GROMACS官方安裝教學](https://manual.gromacs.org/documentation/current/install-guide/index.html)



# 1 简介
Gromacs从5.1版本首次加入了对OpenCL的支持，并在其后的版本不断完善。目前最新的稳定版本为Gromacs2018系列，能够运行在基于GCN架构的AMD GPU以及Nvidia CUDA GPU上。通过OpenCL目前只能加速粒子间近程非成键作用的计算，2019版本中即将加入PME部分的OpenCL实现，现在Gromacs官网上已经可以下载2019系列的beta版本。
本文使用Gromacs 2018.4版本进行安装测试，简介源码编译安装过程以及两个简单算例的构建方法。#
# 2 编译安装

## 2.1 Gromacs源码简介
Gromacs源代码可以从ftp://ftp.gromacs.org/pub/gromacs/gromacs-2018.4.tar.gz 下载，其程序源码文件都位于解压目录下的src目录中。src/gromacs/目录下是主要的程序文件，这些文件将被编译为一个单独的库libgromacs。src/programs/目录下的文件将被编译为该程序的可执行文件gmx（编译mpi版本时为gmx_mpi）。src/external/包含Gromacs使用的一些其他的库和组件的源码文件，它们被编译进libgromacs库或者一些测试用的可执行文件。src/contrib/中，fftw目录下是下载安装fftw源代码的编译文件，除此之外，contrib目录下的其他文件不会被编译。src目录下的其他目录为测试相关代码，在此从略。
## 2.2 安装工具
Gromacs推荐使用GNU编译器，最低版本要求为4.8.1。OpenCL最低版本要求为1.1，使用cmake作为工程构建工具，最低版本要求为3.4.3，如果使用MPI，推荐使用OpenMPI1.6以上或MPICH1.4.1以上。Gromacs还会用到一些数学库，如fftw，blas以及lapack，可以分别下载相关库的源代码自行编译，或者使用Intel MKL。本文使用的编译工具及函数库如下表：
### 名称	版本
### GNU Compiler	8.1.0
### OpenCL	2.0
### OpenMPI	3.1.0
### fftw	3.3.8
### blas	3.8.0
### lapack	3.8.0


## 2.3 编译安装
解压Gromacs源码包，在源码包顶层目录下创建build目录，所有安装将在这个目录中进行。进入build目录，首先使用cmake进行configure过程：`cmake -DCMAKE_C_COMPILER=gcc -DCMAKE_CXX_COMPILER=g++ -DGMX_MPI=on -DGMX_GPU=on  -DGMX_USE_OPENCL=ON -DOPENCL_LIBRARY=/opt/rocm/opencl/lib/x86_64/libOpenCL.so -DOPENCL_INCLUDE_DIR=/opt/rocm/opencl/include -DGMX_SIMD=auto -DCMAKE_INSTALL_PREFIX=/work/home/zhangyz/gromacs-2018.3-install -DGMX_FFT_LIBRARY=fftw3 -DFFTWF_LIBRARY=/work/home/zhangyz/fftw-3.3.8/build/lib/libfftw3f.so -DFFTWF_INCLUDE_DIR=/work/home/zhangyz/fftw-3.3.8/build/include -DBLAS_LIBRARIES=/work/home/zhangyz/lapack-release-lapack-3.8.0/librefblas.so -DLAPACK_LIBRARIES=/work/home/zhangyz/lapack-release-lapack-3.8.0/liblapack.so -DREGRESSIONTEST_DOWNLOAD=OFF -DCMAKE_PREFIX_PATH=/work/home/zhangyz/lapack-release-lapack-3.8.0:/work/home/zhangyz/fftw-3.3.8/build ..`
cmake使用-DXXX的格式添加配置及编译参数，例如本文使用-DGMX_GPU=on -DGMX_USE_OPENCL=ON指定通过OpenCL来使用GPU（Nvidia或AMD GPU均可），并通过-DOPENCL_LIBRARY和-DOPENCL_INCLUDE_DIR指定OpenCL的库文件和头文件所在目录。-DGMX_SIMD=auto可以自动识别和使用CPU所支持的最高版本并行指令集，充分利用CPU端的性能。-DCMAKE_INSTALL_PREFIX指定gromacs的安装目录。最后的两个点号指定了顶层CMakeLists.txt文件所在目录，本例中即build目录的上层目录。
在命令行中执行上述命令进行cmake configure过程，完成以后执行make和make install。可以使用make -j N进行多核并行编译，加快编译速度。



# 3 算例准备
编译安装完成后，Gromacs安装目录的bin目录下会有主可执行程序gmx（或gmx_mpi）和几个环境变量配置文件，source GMXRC可以自动根据所用的shell类型进行环境变量的配置，之后可以正常使用gmx程序。
本文使用的测试算例为一个随机生成的水分子盒子waterbox，不包含蛋白质分子。可以通过调节模拟盒子大小，生成不同大小的测试算例。本节记录了waterbox算例构建方法，供后续生成新算例参考。算例只需构建一次，后续性能评估测试使用生成的.tpr文件即可。  
## 3.1 water构建步骤：  
1）拷贝一个空的结构文件conf.gro，文件内部包含模拟盒子大小，本体系为 12x12x12 nm；
 
2）拷贝一个合适的力场文件topol.top，删除[ molecules ]行后面的内容；

3）在模拟盒子中随机生成水分子：  

`gmx solvate -cp conf.gro -cs spc216.gro -o conf2.gro -p topol.top  `

4）拷贝能量最小化配置文件em.mdp，并生成能量最小化输入：

`gmx grompp -f em.mdp -p topol.top -c conf2.gro -o em.tpr  `

5）进行能量最小化弛豫  

`gmx mdrun -v -ntmpi 1 -ntomp 4 -gpu_id 0 -deffnm em  `

6）拷贝nvt弛豫文件，并生成算例输入：

`gmx grompp -f nvt.mdp -p topol.top -c em.gro -o nvt.tpr  `

7）进行nvt弛豫：  

`gmx mdrun -v -ntmpi 1 -ntomp 4 -gpu_id 0 -deffnm nvt  `

经过以上步骤之后，即可构建一个合理的算例。算例包括以下文件：  

nvt.gro  分子位置坐标  

topol.top  拓扑文件  

后续可以选取合适的分子动力学配置文件，进行实际的算例测试。  

Gromacs中配置文件为 .mdp文件，所有配置选项都在此文件中。  

## 3.2 构建waterbox PME算例：

1）拷贝配置文件md_pme.mdp  

2）生成算例输入：  

`gmx grompp -f md_pme.mdp -p topol.top -c nvt.gro -o md_pme.tpr  `

3）算例测试： 

`gmx mdrun -v -ntmpi 1 -ntomp 4 -gpu_id 0 -deffnm md_pme  `

## 3.3 构建waterbox cutoff算例(关闭PME)： 

1）拷贝配置文件md_cutoff.mdp  

2）生成算例输入  

`gmx grompp -f md_cutoff.mdp -p topol.top -c nvt.gro -o md_cutoff.tpr `

3）算例测试：

`gmx mdrun -v -ntmpi 1 -ntomp 4 -gpu_id 0 -deffnm md_cutoff  `

## 3.4 算例修改

分子动力模拟是显式积分求解过程，每步积分的时间都是固定的。积分步长在 .mdp配置文件中。 
 
如果想延长或缩短算例测试时间，可以修改相应的积分步长，方法如下：  

1）编辑相应的 .mdp文件，nsteps参数为积分步，修改此参数  

`nsteps                  = 50000  `

2）注意，修改 .mdp文件后一定要重新生成算例输入 .tpr文件  

`gmx grompp -f md_cutoff.mdp -p topol.top -c nvt.gro -o md_cutoff.tpr  `

3）用新生成的 .tpr文件进行模拟测试：

`gmx mdrun -v -ntmpi 1 -ntomp 4 -gpu_id 0 -deffnm md_cutoff  `














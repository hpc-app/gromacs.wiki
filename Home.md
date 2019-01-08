
# 1 简介
Gromacs从5.1版本首次加入了对OpenCL的支持，并在其后的版本不断完善。目前最新的稳定版本为Gromacs2018系列，能够运行在基于GCN架构的AMD GPU以及Nvidia CUDA GPU上。通过OpenCL目前只能加速粒子间近程非成键作用的计算，2019版本中即将加入PME部分的OpenCL实现，现在Gromacs官网上已经可以下载2019系列的beta版本。
本文使用Gromacs 2018.4版本进行安装测试，首先简介源码编译安装过程，随后介绍两个简单算例的测试结果。#
# 2 编译安装

## 2.1 Gromacs源码简介
Gromacs源代码可以从ftp://ftp.gromacs.org/pub/gromacs/gromacs-2018.4.tar.gz 下载，其程序源码文件都位于解压目录下的src目录中。src/gromacs/目录下是主要的程序文件，这些文件将被编译为一个单独的库libgromacs。src/programs/目录下的文件将被编译为该程序的可执行文件gmx（编译mpi版本时为gmx_mpi）。src/external/包含Gromacs使用的一些其他的库和组件的源码文件，它们被编译进libgromacs库或者一些测试用的可执行文件。src/contrib/中，fftw目录下是下载安装fftw源代码的编译文件，除此之外，contrib目录下的其他文件不会被编译。src目录下的其他目录为测试相关代码，在此从略。
## 2.2 安装工具
Gromacs推荐使用GNU编译器，最低版本要求为4.8.1。OpenCL最低版本要求为1.1，使用cmake作为工程构建工具，最低版本要求为3.4.3，如果使用MPI，推荐使用OpenMPI1.6以上或MPICH1.4.1以上。Gromacs还会用到一些数学库，如fftw，blas以及lapack，可以分别下载相关库的源代码自行编译，或者使用Intel MKL。本文使用的编译工具及函数库如下表：
名称	版本
GNU Compiler	8.1.0
OpenCL	2.0
OpenMPI	3.1.0
fftw	3.3.8
blas	3.8.0
lapack	3.8.0

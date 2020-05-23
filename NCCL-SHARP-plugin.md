# Requirements
* Mellanox ConnectX 6 HCA and Mellanox Quantum switch with SHARP support 
* Nvidia CUDA Toolkit
* Mellanox OFED 5.0-1.0.0.0
    * Available at https://www.mellanox.com/products/infiniband-drivers/linux/mlnx_ofed
* NCCL 2.6 (https://github.com/nvidia/nccl).
* Mellanox HPC-X 2.6
    * Provides Mellanox SHARP library
    * Available at https://www.mellanox.com/products/hpc-x-toolkit
* GPUDirectRDMA driver (https://github.com/Mellanox/nv_peer_memory)
    * https://www.mellanox.com/products/GPUDirect-RDMA

# Build
Please make sure that all requirements are satisfied. 
1. Download and load HPC-X for your OS and MOFED versions
```shell
OS_DISTRO=ubuntu18.04-x86_64
MLNX_OFED=MLNX_OFED_LINUX-5.0-1.0.0.0
wget http://content.mellanox.com/hpc/hpc-x/v2.6/hpcx-v2.6.0-gcc-${MLNX_OFED}-${OS_DISTRO}.tbz -O hpcx.tbz
tar xjf hpcx.tbz
module use hpcx-v2.6.0-gcc-${MLNX_OFED}-${OS_DISTRO}/modulefiles
module load hpcx
```
2. Build NCCL-SHARP plugin
* With UCX support
```shell
% git clone https://github.com/Mellanox/nccl-rdma-sharp-plugins
% cd nccl-rdma-sharp-plugins
% ./autogen.sh
% ./configure --with-ucx=$UCX_DIR --with-sharp=$HPCX_SHARP_DIR
% make
% make install
```
Check wiki page on UCX support [[NCCL UCX plugin]]
* Without UCX support
```shell
% git clone https://github.com/Mellanox/nccl-rdma-sharp-plugins
% cd nccl-rdma-sharp-plugins
% ./autogen.sh
% ./configure --with-sharp=$HPCX_SHARP_DIR --without-ucx 
% make
% make install
```
# Run

# NCCL Tests benchmark example
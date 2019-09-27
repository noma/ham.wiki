# NEC SX-Aurora TSUBASA

HAM now has initial support for the NEC SX-Aurora TSUBASA platform, in the branch `devel_ve`.

### Prerequisites:

This document was written with code state from 2019-02-05, and tested with VEOS 2.1.3 and NEC C++ Compiler version 2.3.1.

**Dependencies**
- CMake (tested with 3.12.3)

### Checkout Code with NEC VE branch

```terminal
git clone --branch devel_ve https://github.com/noma/ham
```

Depending on your 

### Building

Assumption: you are on a terminal inside the folder of the just cloned HAM repository.

We need to create **two builds**:
- one for the Vector Host, i.e. our CPU, using the system's C++ compiler (e.g. GCC)
- one for the Vector Engine, i.e. the accelerator card, using the NEC C++ compiler

**Vector Host:**
```terminal
mkdir build_vh
cd build_vh
cmake -DCMAKE_BUILD_TYPE=Release ..

make -j inner_product_vedma_vh
make -j benchmark_vedma_vh
```

**Vector Engine:**
```terminal
mkdir build_ve
cd build_ve
CC=/opt/nec/ve/bin/ncc CXX=/opt/nec/ve/bin/nc++ cmake -DCMAKE_CXX_COMPILE_FEATURES='cxx_auto_type;cxx_range_for;cxx_variadic_templates' -DCMAKE_BUILD_TYPE=Release ..

make -j inner_product_vedma_ve
make -j benchmark_vedma_ve
```
# Runnnig

To run the inner-product example start the host executable as follows, passing the library image for the VE process as command line argument:

```terminal
build_vh/inner_product_vedma_vh --ham-process-count 2 --ham-veo-ve-nodes 0 --ham-veo-ve-lib build_ve/veorun_inner_product_vedma
```
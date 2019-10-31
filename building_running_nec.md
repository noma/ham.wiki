## Building and Running: NEC SX-Aurora TSUBASA (Vector Engine)

HAM now has initial support for the NEC SX-Aurora TSUBASA platform, in the branch `devel`.

## Prerequisites:

This document was written with code state from 2019-10-30, and tested with VEOS 2.1.3 and NEC C++ Compiler version 2.3.1.

**Dependencies**
- CMake (tested with 3.12.3)

## Checkout Code with NEC VE branch

```terminal
git clone --branch devel https://github.com/noma/ham
```

Depending on your 

## Building

Assumption: you are on a terminal inside the folder of the just cloned HAM repository.

We need to create **two builds**:
- one for the Vector Host (VH), i.e. our CPU, using the system's C++ compiler (e.g. GCC)
- one for the Vector Engine (VE), i.e. the accelerator card, using the NEC C++ compiler

**Vector Host:**
```terminal
mkdir build.devel.vh
cd build.devel.vh
cmake -DCMAKE_BUILD_TYPE=Release ../ham
make -j
cd ..
```

**Vector Engine:**
```terminal
mkdir build.devel.ve
cd build.devel.ve
CC=/opt/nec/ve/bin/ncc CXX=/opt/nec/ve/bin/nc++ cmake -DCMAKE_CXX_COMPILE_FEATURES='cxx_auto_type;cxx_range_for;cxx_variadic_templates' ../ham
make -j
cd ..
```

## Running

To run the inner-product example start the host executable as follows, passing the library image for the VE process as command line argument:

```terminal
./build.devel.vh/inner_product_vedma_vh --ham-cpu-affinity 0 --ham-process-count 2 --ham-veo-ve-nodes 0 --ham-veo-ve-lib ./build.devel.ve/veorun_inner_product_vedma
```

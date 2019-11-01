## Building and Running: NEC SX-Aurora TSUBASA (Vector Engine)

HAM-Offload has initial support for the NEC SX-Aurora TSUBASA platform since `v0.3`. 

This document was written with code state from 2019-10-30, and tested with VEOS 2.1.3 and NEC C++ Compiler version 2.3.1.

## Download

```terminal
git clone https://github.com/noma/ham

cd ham
```

## Building

Assumption: you are on a terminal inside the folder of the just cloned HAM repository.

We need to create **two builds**:
- one for the Vector Host (VH), i.e. our CPU, using the system's C++ compiler (e.g. GCC)
- one for the Vector Engine (VE), i.e. the accelerator card, using the NEC C++ compiler

**Vector Host:**
```terminal
mkdir build.vh
cd build.vh
cmake ../ham
make -j
cd ..
```

**Vector Engine:**
```terminal
mkdir build.ve
cd build.ve
CC=/opt/nec/ve/bin/ncc CXX=/opt/nec/ve/bin/nc++ cmake -DCMAKE_CXX_COMPILE_FEATURES='cxx_auto_type;cxx_range_for;cxx_variadic_templates' ../ham
make -j
cd ..
```
NOTE: the CMake support of the NEC compiler, which pretends to be a GCC, but then does not behave like one in CMake's compiler tests requires that cumbersome command line to work. Alternatively, there is an initial [CMake toolchain-file](https://github.com/SX-Aurora/CMake-toolchain-file) available, but the line above is currently sufficient.

## Running

To run the inner-product example start the host executable as follows, passing the library image for the VE process as command line argument:

```terminal
./build.vh/inner_product_vedma_vh --ham-cpu-affinity 0 --ham-process-count 2 --ham-veo-ve-nodes 0 --ham-veo-ve-lib ./build.ve/veorun_inner_product_vedma
```

## Debugging

The underlying NEC VEO and VEOS use log4c, which can be enabled by putting a `.log4crc` into the home directory. See the [VEO documentation](https://veos-sxarr-nec.github.io/veoffload/md_GettingStarted.html) for more details.

```xml
<?xml version="1.0" encoding="ISO-8859-1"?>
<!DOCTYPE log4c SYSTEM "">
<log4c>
        <config>
                <bufsize>1024</bufsize>
                <debug level="0"/>
                <nocleanup>0</nocleanup>
        </config>
        <category name="veos.veo" priority="DEBUG" appender="veo_appender" />
        <appender name="veo_appender" layout="ve" type="rollingfile" rollingpolicy="veo_rp" logdir="." prefix="veo.log"/>
        <rollingpolicy name="veo_rp" type="sizewin" maxsize="4194304" maxnum="10" />
        <layout name="ve" type="ve_layout"/>
</log4c>
```

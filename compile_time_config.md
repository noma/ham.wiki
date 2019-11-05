# Compile-Time Configuration 

Here is a list of compile time configuration values that can either be set to configure HAM and HAM-Offload, or used in application code.

Define              | Description
--------------------|-------------
`HAM_EXPLICIT`      | Switch to explicit mode, where `ham_init()` and `ham_finalise()` must be called in each process.
`HAM_DEBUG_ON`      | Enable (lots of) debug outputs.
`HAM_COMM_MPI`      | Enable the MPI communication back-end.
`HAM_COMM_SCIF`     | Enable the SCIF communication back-end.
`HAM_SCIF_RMA_CPU_THRESHOLD` | Threshold where 
`HAM_MESSAGE_SIZE`  | Maximum size of an active message.
`HAM_COMM_ONE_SIDED`| Set if the communication back-end uses one-sided communication.

**TODO: New list below, 2019-11-01:**

| Define                | Description |
|-----------------------|-------------|
| **Configurable:**     |  |
| `HAM_EXPLICIT`        | Switch to explicit mode, where `ham_init()` and `ham_finalise()` must be called explicitly in each process. Helpful in complex scenarios, sse [ham_offload_explicit.cpp](https://github.com/noma/ham/tree/master/ham/src/ham_offload_explicit.cpp) |
| `HAM_DEBUG_ON`        | Enable (lots of) debug output. Automatically enabled in in CMake Debug builds. |
| `HAM_LOG_NODE_PREFIX` | Prepend the HAM node ID before every log output. |
| `HAM_MESSAGE_SIZE`    | Internally used; maximum size of an active message used for a HAM RPC. Does not affect data transfers. |
| **Query-able**        |  |
| `HAM_COMM_ONE_SIDED`  | Internally used; defined if the communication back-end uses one-sided communication. |
| **MPI Backend:**      | |
| `HAM_COMM_MPI`        | Enables the MPI communication backend. |
| **NEC VE Backend:**   | |
| `HAM_COMM_VEO_STATIC` | Setup NEC VE backend, for use with statically linked VE binary (otherwise a dynamic library is assumed), passed via `--ham-veo-ve-lib` argument. |
| `HAM_COMM_VEO`        | Enable the NEC VE communication backend (based on NEC VEO). |
| `HAM_COMM_VE`         | Defined if the code is compiled for the NEC SX-Aurora TSUBASA Vector Engine (VE), i.e. the accelerator device. |
| `HAM_COMM_VH`         | Defined if the code is compiled for the NEC Vector Host (VH), i.e. the CPU. |
| **SCIF Backend:**     | |
| `HAM_COMM_SCIF`       | Enables the SCIF communication backend. |
| `HAM_SCIF_RMA_CPU`    | Enable size-dependent switching between CPU and DMA for RMA (remote memory access). |
| `HAM_SCIF_RMA_CPU_THRESHOLD` | If the above is defined, the CPU will be used instead of DMA for remote memory accesses with a data size below this value, i.e. `SCIF_RMA_USECPU` will be used in SCIF-calls. |


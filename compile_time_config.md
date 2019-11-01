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

| Define |  Explanation |
|--------|--------------|
| HAM_DEBUG_ON |  |
| HAM_EXPLICIT |  |
| HAM_LOG_NODE_PREFIX |  |
| | |
| HAM_EXPLICIT |  |
| HAM_LOG_NODE_PREFIX |  |
| HAM_MESSAGE_SIZE |  |
| | |
| HAM_OFFLOAD |  |
| | | |  |
| HAM_COMM_ONE_SIDED |  |
| | |
| HAM_COMM_MPI |  |
| | |
| HAM_COMM_VEO_STATIC |  |
| HAM_COMM_VEO |  |
| HAM_COMM_VE |  |
| HAM_COMM_VH |  |
| | |
| HAM_COMM_SCIF |  |
| HAM_SCIF_RMA_CPU_THRESHOLD |  |
| HAM_SCIF_RMA_CPU |  |

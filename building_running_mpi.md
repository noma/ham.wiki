## Building and Running: MPI

The MPI backend is the most generic communication backend supported by HAM-Offload. You can use it to target any hardware, heterogeneous or homogeneous, where an MPI job can be started. Rank 0 will typically be the process with the host-role, while all other ranks act as offload targets.

It is also the backend of choice for local testing and development. Just install an OpenMPI or MPICH package on your development machine and use `mpirun` to test your applications. It will start local processes that communicate through shared memory.

## Building

## Running


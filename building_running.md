# Building and Running HAM-Offload Applications

Building and running depends on the targeted system architecture(s) and the communication backend used. In general, each architecture requires their own build with possible the respective C++ compiler. Starting an application also differs.

- When **MPI** is used, programs are built as an MPI applications, adn started via `mpirun`. 
- The **NEC SX-Aurora TSUBASA** (Vector Engine) requires the device code to be built as a library using the NEC compiler, and then passing the generated library as a command line argument to the host executable, built with, e.g. GCC.
- The **SCIF** backend on the **Xeon Phi** requires executables built for the host and target, which can be started via `ssh` on the devices.

There is a separate guide for every communication backend:
- [Generic MPI](building_running_mpi)
- [NEC SX-Aurora TSUBASA (Vector Engine)](building_running_nec)
- [Intel Xeon Phi (MPSS/SCIF)](building_running_scif)

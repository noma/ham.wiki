## Building and Running: Intel Xeon Phi (MPSS/SCIF)

The Intel Xeon Phi accelerator was the first target for HAM-Offload. However the Xeon Phi product line has been discontinued by Intel in the meantime. **The SCIF backend is still supported** and part of the current version, but it has not been tested due to a lack of hardware. So please give it a try and let me know whether it works or not - I'd be happy to fix it or accept pull requests.

The last tested HAM-Offload release is **[v2.0](https://github.com/noma/ham/releases/tag/v0.2)** which was built using Boost.Build and had different dependencies. The build Process is described in the included `README.md`. It should work fine.

Also, the **MPI build** should work, but has a bit more overhead for purely local offloads, as compared with the SCIF backend (which lacks offload over fabric on the other hand).


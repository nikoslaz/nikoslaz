# Hi, I'm Nikos 👋

Computer Science graduate (University of Crete, 2025) working on **C++ and high-performance computing**:
parallel solvers, mesh generation and MPI process mapping.

**Open to** HPC, scientific computing and C++ roles: contract or full-time, remote or relocation.

**Tools:** C++17/20 · MPI · OpenMP · CUDA · oneTBB · pthreads · CMake · GoogleTest · GitHub Actions CI · ThreadSanitizer · Slurm · ParaView · Python
**Languages:** Greek (native) · English (C1)

<p>
  <img src="https://raw.githubusercontent.com/nikoslaz/mesh-kit/main/docs/images/plate_screenshot.png" height="200" alt="MeshKit: quality triangle mesh of a plate with a hole, coloured by minimum angle">
  <img src="https://raw.githubusercontent.com/nikoslaz/heat-equation-mpi/main/docs/images/heat.gif" height="200" alt="Heat spreading across a square plate">
</p>

## Thesis
- **[Optimizing Traffic Locality using Hilbert Curve Mapping](https://github.com/nikoslaz/hilbert-curve-mapping)**: B.Sc. thesis,
  University of Crete (2025), graded **9.5/10**, supervised by Polyvios Pratikakis and Fabien Chaix.
  A C++ tool that models 2D/3D torus networks and remaps ranks along a Hilbert curve, evaluated on NAS CG/SP, HPCG, HPL and miniAero traffic.
  It cuts traffic-weighted distance by **up to 44.6%** for CG-like patterns on a 2×8×16 torus, and shows where it fails: SP-like patterns get worse because they rely on the torus wrap-around links.

## Projects

### Mesh generation
- **[mesh-kit](https://github.com/nikoslaz/mesh-kit)**: C++20 toolkit for triangle and tetrahedral meshes.
  2D/3D Delaunay, Ruppert quality meshing, 3D Delaunay refinement, sliver removal with tet flips,
  and volume meshing of closed STL surfaces. OpenMP loops reach **3.0–5.4× on 10 threads** on meshes of
  1.35M tets, and 3D smoothing is parallelised with graph colouring.

### Parallel solvers
- **[heat-equation-mpi](https://github.com/nikoslaz/heat-equation-mpi)**: 2D heat equation in MPI, CUDA and MPI + CUDA.
  Overlapped halo exchange, shared-memory and temporal-blocking kernels, and CUDA streams.
  On a Tesla T4 it runs **32.9× faster than one CPU process**. 77 tests, and CI tests the CUDA code without a GPU through a CPU emulator.
- **[conjugate-gradient-mpi-omp](https://github.com/nikoslaz/conjugate-gradient-mpi-omp)**: Hybrid MPI + OpenMP
  Conjugate Gradient solver for 2D Poisson (10⁶ unknowns, CSR, halo exchange), with a roofline-style analysis:
  it reaches **~107 GB/s, close to the M4's 120 GB/s memory bandwidth**.

### HPC tooling
- **[topomap](https://github.com/nikoslaz/topomap)**: MPI rank-mapping optimiser, a follow-up to my thesis.
  Greedy, swap and random-restart strategies cut communication cost by **27%** on a stencil benchmark.
  An O(n) delta cost makes the swap search **31× faster** at 256 ranks.

### Other
- **[huffman-compressor](https://github.com/nikoslaz/huffman-compressor)**: Multithreaded Huffman file compressor in C++17,
  about **800 MB/s** on 8 threads, with output that is byte-identical for any thread count.
- **[A_language_compiler](https://github.com/nikoslaz/A_language_compiler)**: Compiler and virtual machine for the Alpha language, in C (Languages & Compilers, 10/10).
- **[barnes-hut](https://github.com/nikoslaz/barnes-hut)**: 2D Barnes-Hut N-body simulation, written twice: C++ with oneTBB and Java Fork/Join.

📫 [LinkedIn](https://www.linkedin.com/in/nikoslaz/)

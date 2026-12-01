# Hi, I'm Nikos 👋

Computer Science graduate (University of Crete, 2025) working on **C++ and high-performance computing**:
parallel solvers, mesh generation and MPI process mapping.

**Open to** HPC, scientific computing and C++ roles: contract or full-time, remote or relocation.

**Tools:** C++17/20 · MPI · OpenMP · CUDA · oneTBB · pthreads · CMake · GoogleTest · GitHub Actions CI · ThreadSanitizer · Slurm · ParaView · Python
**Languages:** Greek (native) · English (C1)

📫 [LinkedIn](https://www.linkedin.com/in/nikoslaz/)

---

## 🎓 Thesis: [Optimizing Traffic Locality using Hilbert Curve Mapping](https://github.com/nikoslaz/hilbert-curve-mapping)

B.Sc. thesis, University of Crete (2025), graded **9.5/10**, supervised by Polyvios Pratikakis and Fabien Chaix.

A C++ tool that models 2D/3D torus networks and remaps ranks along a Hilbert curve, evaluated on NAS CG/SP, HPCG, HPL
and miniAero traffic. It cuts traffic-weighted distance by **up to 44.6%** for CG-like patterns on a 2×8×16 torus,
and shows where it fails: SP-like patterns get worse because they rely on the torus wrap-around links.

| Hilbert path on a 2×8×16 torus | Hilbert path through the grid | Change in weighted distance per benchmark |
|---|---|---|
| <img src="https://raw.githubusercontent.com/nikoslaz/hilbert-curve-mapping/main/docs/images/hilbert_torus_2x8x16.png" width="260" alt="Hilbert curve path mapped onto a 2x8x16 torus network"> | <img src="https://raw.githubusercontent.com/nikoslaz/hilbert-curve-mapping/main/docs/images/hilbert_path_2x8x16.png" width="260" alt="Hilbert curve path through a 2x8x16 grid, coloured by order along the curve"> | <img src="https://raw.githubusercontent.com/nikoslaz/hilbert-curve-mapping/main/docs/images/change_total_distance.png" width="320" alt="Percentage change in traffic-weighted distance after Hilbert mapping, per benchmark"> |

---

## 🔺 Mesh generation

### [mesh-kit](https://github.com/nikoslaz/mesh-kit) · C++20, OpenMP

Toolkit for triangle and tetrahedral meshes: 2D/3D Delaunay, Ruppert quality meshing, 3D Delaunay refinement,
sliver removal with tet flips, and volume meshing of closed STL surfaces. OpenMP loops reach **3.0–5.4× on 10 threads**
on meshes of 1.35M tets, and 3D smoothing is parallelised with graph colouring.

| Boundary only (min angle 4.4°) | After Ruppert refinement (min angle 24.6°) | 3D Delaunay refinement |
|---|---|---|
| <img src="https://raw.githubusercontent.com/nikoslaz/mesh-kit/main/docs/images/plate_coarse_screenshot.png" width="260" alt="Coarse triangle mesh of a plate with a hole"> | <img src="https://raw.githubusercontent.com/nikoslaz/mesh-kit/main/docs/images/plate_screenshot.png" width="260" alt="Refined quality mesh of a plate with a hole, coloured by minimum angle"> | <img src="https://raw.githubusercontent.com/nikoslaz/mesh-kit/main/docs/images/refine_after.png" width="260" alt="Cut through a refined tetrahedral mesh of a cube, coloured by quality"> |

---

## ⚡ Parallel solvers

### [heat-equation-mpi](https://github.com/nikoslaz/heat-equation-mpi) · C++17, MPI, CUDA

2D heat equation in three versions: MPI, CUDA and MPI + CUDA. Overlapped halo exchange, shared-memory and
temporal-blocking kernels, and CUDA streams. On a Tesla T4 it runs **32.9× faster than one CPU process**.
77 tests, and CI tests the CUDA code without a GPU through a CPU emulator.

| Heat spreading from the top edge | Grid-point updates per second, CPU vs GPU |
|---|---|
| <img src="https://raw.githubusercontent.com/nikoslaz/heat-equation-mpi/main/docs/images/heat.gif" width="260" alt="Animation of heat spreading across a square plate"> | <img src="https://raw.githubusercontent.com/nikoslaz/heat-equation-mpi/main/docs/images/performance-light.png" width="480" alt="Bar chart of grid-point updates per second for CPU and GPU versions"> |

### [conjugate-gradient-mpi-omp](https://github.com/nikoslaz/conjugate-gradient-mpi-omp) · C++20, MPI, OpenMP

Hybrid MPI + OpenMP Conjugate Gradient solver for the 2D Poisson equation (10⁶ unknowns, CSR matrix, halo exchange),
with a roofline-style analysis: it reaches **~107 GB/s, close to the M4's 120 GB/s memory bandwidth**, which explains
why scaling stops after 4 cores.

---

## 🧭 HPC tooling

### [topomap](https://github.com/nikoslaz/topomap) · C++20

MPI rank-mapping optimiser, a follow-up to my thesis. Greedy, swap and random-restart strategies cut communication
cost by **27%** on a stencil benchmark. An O(n) delta cost makes the swap search **31× faster** at 256 ranks.

---

## 🧰 Other projects

### [huffman-compressor](https://github.com/nikoslaz/huffman-compressor) · C++17, threads

Multithreaded Huffman file compressor: about **800 MB/s** on 8 threads, with output that is byte-identical
for any thread count.

### [A_language_compiler](https://github.com/nikoslaz/A_language_compiler) · C

Compiler and virtual machine for the Alpha language (Languages & Compilers, 10/10).

### [barnes-hut](https://github.com/nikoslaz/barnes-hut) · C++ oneTBB, Java

2D Barnes-Hut N-body simulation, written twice: C++ with oneTBB and Java Fork/Join.

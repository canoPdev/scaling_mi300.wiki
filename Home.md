# canoP strong and weak scaling on MI300A (Adastra)

This campaign measures how canoP scales on the MI300A partition of Adastra, from 1 to 128 APUs (32 nodes).
It has one weak-scaling series and two strong-scaling series, all in a single canoP studio campaign.
The time integration is second order (RK2), and each APU carries close to the largest load that fits in memory: 101 M cells.
The campaign itself (ini files, physics, analysis) is in [the repository](https://github.com/canoPdev/scaling_mi300).
The timings below come from the `canoP.log` of each run, which is not versioned.
The same study on MI250X is in the [scaling_mi250 wiki](https://github.com/canoPdev/scaling_mi250/wiki).

**Status (2026-12-04):** all 19 runs are done.
An earlier version of this page reported first-order runs with 16.8 M cells per APU. Those runs have been removed, and that version is still in the history of this page.

![Parallel efficiency and time per step against the number of APUs](images/scaling_mi300_rk2.png)

## Summary

- **One APU**: 391 Mcell-updates/s, that is 2.56 ns per cell and per time step. The run has 101 M cells and uses 3D Euler, MUSCL, RK2. This is 3.4 times one MI250X GCD (116 Mcell-updates/s).
- **Weak scaling efficiency is 0.50 at 128 APUs.** Inside the first node it already drops to 0.77 on 4 APUs. The overhead per step grows steadily, from +35 ms on 2 APUs to +262 ms on 128, against +132 ms on 128 MI250X GCDs.
- **Strong scaling reaches a speedup of 11.1 on 128 APUs** for 101 M cells (S1), and 5.9 from 8 to 128 APUs for 806 M cells (S2). The time per step levels off at about 23 ms, about the same floor as on MI250X (25 ms).
- **The faster GPU exposes the overhead.** A full MI300A node gives 1.55 times the throughput of a full MI250X node (1211 against 780 Mcell-updates/s), but at 16 nodes the gain is only 1.12 (12 811 against 11 423). The cost per step outside of the cell computation does not shrink with a faster GPU, and on MI300A it is larger.
- **Filling the APU pays off.** With first-order runs at 16.8 M cells per APU, the weak efficiency was 0.35 at 64 APUs and the strong speedup stopped at 2.7.

## Setup

| | |
|---|---|
| Machine | Adastra, partition `mi300`: 4 MI300A APUs per node (24 cores and 128 GB HBM each, shared by the host and the GPU), Slingshot |
| Software | ROCm 6.4.3 (`GCC-GPU-6.0.0`), Cray MPICH 9.0.1 with GPU support (`MPICH_GPU_SUPPORT_ENABLED=1`, GTL `amd_gfx942`), Kokkos HIP backend |
| Build | `kokkos_arch_gpu = AMD_GFX942`, see the notes below about `AMD_GFX942_APU` |
| Versions | canoP `530f358`, kalypsso-core `a5070cb`, pykokkos `a1878c9`, physics `77c01df` (campaign repository) |
| Problem | `onephase` model, `blast` initial condition, periodic box, Euler 3D, `space_order = 2`, `time_order = 2`, CFL 0.5 |
| Mesh | uniform level 7 (`min_refine = max_refine = 7`, 128³ cells per tree), blocks of 8³ cells, 48 trees (101 M cells) per APU, the domain grows with the number of trees (`amr.ntree_x/y/z`) |
| Run | 1000 time steps, no output (`io.save_count = 0`), 1 MPI rank per APU, `--gpus-per-node=4`, no CPU binding |

### Load per APU

Short test runs (RK2, 30 steps, campaign `mem_mi300`, not published) set the load:

| Trees per APU | Cells per APU | 1 APU | 4 APUs (1 node) |
|---|---|---|---|
| 40 (5×4×2) | 84 M | runs, 388 Mcups | — |
| 48 (4×4×3) | 101 M | runs, 399 Mcups | runs |
| 56 (7×4×2) | 117 M | runs, 369 Mcups | out of memory (Slurm `OUT_OF_MEMORY`) |
| 64 (4×4×4) | 134 M | out of memory (HIP allocation of 3.6 GiB) | — |

The campaign uses 48 trees per APU. A full node holds less per APU than a single APU, because the 4 APUs share their memory with the host.

### Series

| Series | Cells | APUs N | Trees |
|---|---|---|---|
| Weak | 101 M × N | 1, 2, 4, …, 128 | 4×4×3 → 8×4×3 → 8×8×3 → 8×8×6 → 16×8×6 → 16×16×6 → 16×16×12 → 32×16×12 |
| Strong S1 | 101 M | 1, 2, 4, …, 128 | 4×4×3 |
| Strong S2 | 806 M | 8, 16, 32, 64, 128 | 8×8×6 |

### Measures

- **Time**: the `Kalypsso::ALL` timer. It covers the time loop and the conservation checks, not the mesh construction. With `save_count = 0`, it includes no I/O. No run compiled pykokkos kernels: they were in the cache of the build.
- **Throughput**: `Total number of Mcell-updates/s`, that is cells × steps / time.
- **Efficiency**: (Mcups / N) / (Mcups_ref / N_ref), where the reference is the run of the series with the fewest APUs. It is equal to T_ref N_ref / (T N) for strong scaling and to T_ref / T for weak scaling.
- **Overhead per step**: time per step minus the compute time of the cells of one APU at the throughput of one APU (2.56 ns per cell).

## Results

### Weak scaling: 101 M cells per APU

| N | Nodes | Cells | Time (s) | Mcups | Efficiency | ms/step | Overhead ms/step |
|---|---|---|---|---|---|---|---|
| 1 | 1 | 101 M | 257.2 | 391 | 1.00 | 257 | — |
| 2 | 1 | 201 M | 292.4 | 688 | 0.88 | 292 | +35 |
| 4 | 1 | 403 M | 332.5 | 1211 | 0.77 | 333 | +75 |
| 8 | 2 | 805 M | 388.3 | 2074 | 0.66 | 388 | +131 |
| 16 | 4 | 1.61 G | 426.8 | 3774 | 0.60 | 427 | +170 |
| 32 | 8 | 3.22 G | 476.3 | 6763 | 0.54 | 476 | +219 |
| 64 | 16 | 6.44 G | 502.9 | 12811 | 0.51 | 503 | +246 |
| 128 | 32 | 12.9 G | 519.5 | 24801 | 0.50 | 520 | +262 |

### Strong scaling S1: 101 M cells

| N | Nodes | Cells/APU | Time (s) | Speedup | Efficiency | ms/step | Overhead ms/step |
|---|---|---|---|---|---|---|---|
| 1 | 1 | 101 M | 257.2 | 1.00 | 1.00 | 257 | — |
| 2 | 1 | 50.3 M | 158.1 | 1.63 | 0.81 | 158 | +30 |
| 4 | 1 | 25.2 M | 101.2 | 2.54 | 0.64 | 101 | +37 |
| 8 | 2 | 12.6 M | 66.6 | 3.86 | 0.48 | 66.6 | +35 |
| 16 | 4 | 6.29 M | 56.3 | 4.57 | 0.29 | 56.3 | +40 |
| 32 | 8 | 3.15 M | 39.1 | 6.57 | 0.21 | 39.1 | +31 |
| 64 | 16 | 1.57 M | 27.9 | 9.22 | 0.14 | 27.9 | +24 |
| 128 | 32 | 786 k | 23.1 | 11.12 | 0.09 | 23.1 | +21 |

### Strong scaling S2: 806 M cells (reference N = 8)

| N | Nodes | Cells/APU | Time (s) | Speedup | Efficiency | ms/step | Overhead ms/step |
|---|---|---|---|---|---|---|---|
| 8 | 2 | 101 M | 388.3 | 1.00 | 1.00 | 388 | +131 |
| 16 | 4 | 50.3 M | 255.4 | 1.52 | 0.76 | 255 | +127 |
| 32 | 8 | 25.2 M | 156.8 | 2.48 | 0.62 | 157 | +92 |
| 64 | 16 | 12.6 M | 96.7 | 4.01 | 0.50 | 96.7 | +65 |
| 128 | 32 | 6.29 M | 65.5 | 5.93 | 0.37 | 65.5 | +49 |

Against the time of 806 M cells on a single APU, extrapolated as 8 × 257.2 s, the efficiency of S2 is 0.66 on 8 APUs and 0.25 on 128.

### Against MI250X

Both campaigns use canoP `530f358`, RK2, and close to the largest load that fits in memory: 50.3 M cells per MI250X GCD, 101 M cells per MI300A APU.

| | MI250X | MI300A | Ratio |
|---|---|---|---|
| One GPU (GCD or APU) | 116 Mcups | 391 Mcups | 3.4 |
| One full node, weak run | 780 Mcups (8 GCDs) | 1211 Mcups (4 APUs) | 1.55 |
| 16 nodes, weak run | 11 423 Mcups (128 GCDs) | 12 811 Mcups (64 APUs) | 1.12 |
| Weak efficiency, inside one node | 0.84 (8 GCDs) | 0.77 (4 APUs) | |
| Weak efficiency, 128 GPUs | 0.77 | 0.50 | |
| Overhead per step, 128 GPUs, weak | +132 ms | +262 ms | 2.0 |
| Strong-scaling floor of the time per step | about 25 ms | about 23 ms | |

## Notes from the setup runs

These runs were made before the campaign and are not in it. They were first-order runs with 16.8 M cells per APU.

- **CPU binding makes things worse.** With `--cpus-per-task=48` (`srun -c 48`) and `OMP_PROC_BIND=spread`, which gives one socket per rank, 4 APUs ran slower than without binding. On 16.8 M cells, the time went from 12.0 s to 17.8 s; on the 4-APU weak run, from 34.6 s to 37.6 s. The host work therefore matters, and it seems to benefit from more threads than one socket has.
- **canoP needs GPU-aware MPI.** With `MPICH_GPU_SUPPORT_ENABLED=0`, every multi-rank run aborts at its first ghost exchange (`MPICH ERROR … Internal error`): the ghost buffers are device views passed straight to `MPI_Isend`/`MPI_Irecv`.
- **`AMD_GFX942_APU` does not compile.** With unified memory, `Kokkos::create_mirror_view` returns the HIPSpace view itself, and `DataArray::create_host_mirror_view` (kalypsso-core, `DataArray.h:116`) assigns it to a HostSpace view. The build therefore uses `AMD_GFX942`. Kokkos then warns that it runs "kernels for MI300X (discrete GPU) on a MI300A (APU)".
- **Ranks and APUs.** With `--gpus-per-node=4`, every rank sees the 4 APUs, and Kokkos picks one by local rank. A full node runs 4 × 48 trees, which would not fit on one APU, so the ranks do use different APUs.

## To discuss

1. **Why is the overhead per step twice as large as on MI250X** (+262 against +132 ms in weak scaling at 128 GPUs)? Candidates are the build for a discrete GPU on an APU (copies and GPU-aware MPI through device paths that unified memory would not need), the host work on 24 cores per APU, and the network (one Slingshot NIC per APU). A Kokkos Tools profile like the one of the MI250X campaign would split it.
2. **The loss inside the first node** (0.88 on 2 APUs, 0.77 on 4) is larger than on MI250X. The 4 APUs share the node memory with the host, which also holds the MPI buffers.
3. **Unified memory.** Making kalypsso-core compile with `AMD_GFX942_APU`, by giving `create_mirror_view` an explicit `HostSpace()`, would remove the MI300X-on-MI300A warning and would tell whether it changes the overhead. It may also change the memory per cell, and so the load per APU.
4. **The ghost exchanges and their overlap with computation**, as for MI250X: canoP sends whole blocks with their ghost layers, synchronously.
5. **Larger blocks (`bx = 16`)** would reduce the ghost overhead in memory and in time, and would allow more cells per APU.

## Reproduce

In canoP studio:
1. Clone this repository into `_campaigns/` of canoP.
2. Build canoP `530f358` with the HIP backend and `kokkos_arch_gpu = AMD_GFX942`. In the environment, link the GTL of the MI300A: `export LDFLAGS="$PE_MPICH_GTL_DIR_amd_gfx942 $PE_MPICH_GTL_LIBS_amd_gfx942"`.
3. Use the Slurm lines `--constraint=MI300`, `gpu_request = gpus-per-node` with 4 GPUs.
4. Run one short run first, to compile the pykokkos kernels, then launch the prepared runs.

The Analyse tab of the campaign (`analysis.py`) reads the logs and draws the figure above. It shows first-order and second-order runs as separate series.

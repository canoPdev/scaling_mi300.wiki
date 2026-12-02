# canoP strong and weak scaling on MI300A (Adastra)

This campaign measures how canoP scales on the MI300A partition of Adastra, from 1 to 128 APUs (32 nodes).
It contains one weak-scaling series and two strong-scaling series in a single canoP studio campaign.
The campaign itself (ini files, physics, analysis) is in [the repository](https://github.com/canoPdev/scaling_mi300).
The timings below come from the `canoP.log` of each run, which is not versioned.

**Status (2026-12-02):** 16 of 19 runs are done, up to 64 APUs.
The three 128-APU runs (32 nodes) are still in the queue and will be added here when they are done.

![Parallel efficiency and time per step against the number of APUs](images/scaling_mi300.png)

## Summary

- **One APU**: 745 Mcell-updates/s, that is 1.34 ns per cell and per time step. The run has 16.8 M cells and uses 3D Euler, MUSCL order 2.
- **Strong scaling stops at about 8 ms per step.** With 16.8 M cells, the time per step does not go below 8.3 ms, whatever the number of APUs from 16 upwards (1 M down to 262 k cells per APU). The speedup stays at about 2.7.
- **Weak scaling efficiency drops to 0.35 at 64 APUs.** Each APU always computes 22.5 ms per step. The overhead on top of that grows from 6 ms per step on 2 APUs to 40 ms per step on 32 and 64 APUs. The largest jump is between 4 and 8 nodes (16 → 32 APUs).
- **The limit is the cost per step outside of the cell computation**: communication, synchronisation or host work. It is larger than the computation itself as soon as a strong-scaling run has fewer than about 4 M cells per APU.

## Setup

| | |
|---|---|
| Machine | Adastra, partition `mi300`: 4 MI300A APUs per node (24 cores and 128 GB HBM each), Slingshot |
| Software | ROCm 6.4.3, Cray MPICH 9.0.1 with GPU support (`MPICH_GPU_SUPPORT_ENABLED=1`), Kokkos HIP backend |
| Build | `kokkos_arch_gpu = AMD_GFX942`, see the notes below about `AMD_GFX942_APU` |
| Versions | canoP `530f358`, kalypsso-core `a5070cb`, pykokkos `a1878c9`, physics `77c01df` (campaign repository) |
| Problem | `onephase` model, `blast` initial condition, periodic box, Euler 3D, `space_order = 2`, `time_order = 1`, CFL 0.5 |
| Mesh | uniform level 7 (`min_refine = max_refine = 7`, 128³ cells per tree), blocks of 8³ cells, the domain grows with the number of trees (`amr.ntree_x/y/z`) |
| Run | 1000 time steps, no output (`io.save_count = 0`), 1 MPI rank per APU, `--gpus-per-node=4`, no CPU binding |

### Series

| Series | Cells | APUs N | Trees |
|---|---|---|---|
| Weak | 16.8 M × N | 1, 2, 4, …, 128 | 2×2×2 → 4×2×2 → 4×4×2 → 4×4×4 → 8×4×4 → 8×8×4 → 8×8×8 → 16×8×8 |
| Strong S1 | 16.8 M | 1, 2, 4, …, 128 | 2×2×2 |
| Strong S2 | 134 M | 8, 16, 32, 64, 128 | 4×4×4 |

### Measures

- **Time**: the `Kalypsso::ALL` timer. It covers the time loop and the conservation checks, not the mesh construction. With `save_count = 0`, it includes no I/O. The pykokkos kernels were compiled before these runs (cache of the build), and no run compiled any.
- **Throughput**: `Total number of Mcell-updates/s`, that is cells × steps / time.
- **Efficiency**: (Mcups / N) / (Mcups_ref / N_ref), where the reference is the run of the series with the fewest APUs. It is equal to T_ref N_ref / (T N) for strong scaling and to T_ref / T for weak scaling.
- **Overhead per step**: time per step minus the compute time of the cells of one APU at the throughput of one APU (1.34 ns per cell).

The fixed cost of a run is negligible. On 1 APU, 1000 steps take 22.4 s and 3000 steps take 73.1 s, that is 25 ms per step in both cases.

## Results

### Weak scaling: 16.8 M cells per APU

| N | Nodes | Cells | Time (s) | Mcups | Efficiency | ms/step | Overhead ms/step |
|---|---|---|---|---|---|---|---|
| 1 | 1 | 16.8 M | 22.5 | 745 | 1.00 | 22.5 | — |
| 2 | 1 | 33.6 M | 28.8 | 1165 | 0.78 | 28.8 | +6.3 |
| 4 | 1 | 67.1 M | 34.4 | 1949 | 0.65 | 34.4 | +11.9 |
| 8 | 2 | 134 M | 38.4 | 3491 | 0.59 | 38.4 | +15.9 |
| 16 | 4 | 268 M | 44.0 | 6094 | 0.51 | 44.0 | +21.5 |
| 32 | 8 | 537 M | 61.9 | 8675 | 0.36 | 61.9 | +39.4 |
| 64 | 16 | 1.07 G | 63.4 | 16925 | 0.35 | 63.4 | +40.9 |
| 128 | 32 | 2.15 G | *queued* | | | | |

### Strong scaling S1: 16.8 M cells

| N | Nodes | Cells/APU | Time (s) | Speedup | Efficiency | ms/step | Overhead ms/step |
|---|---|---|---|---|---|---|---|
| 1 | 1 | 16.8 M | 22.5 | 1.00 | 1.00 | 22.5 | — |
| 2 | 1 | 8.39 M | 16.6 | 1.35 | 0.68 | 16.6 | +5.4 |
| 4 | 1 | 4.19 M | 11.8 | 1.91 | 0.48 | 11.8 | +6.1 |
| 8 | 2 | 2.10 M | 9.5 | 2.37 | 0.30 | 9.5 | +6.7 |
| 16 | 4 | 1.05 M | 8.4 | 2.69 | 0.17 | 8.4 | +7.0 |
| 32 | 8 | 524 k | 8.3 | 2.72 | 0.09 | 8.3 | +7.6 |
| 64 | 16 | 262 k | 8.3 | 2.70 | 0.04 | 8.3 | +8.0 |
| 128 | 32 | 131 k | *queued* | | | | |

### Strong scaling S2: 134 M cells (reference N = 8)

| N | Nodes | Cells/APU | Time (s) | Speedup | Efficiency | ms/step | Overhead ms/step |
|---|---|---|---|---|---|---|---|
| 8 | 2 | 16.8 M | 38.4 | 1.00 | 1.00 | 38.4 | +15.9 |
| 16 | 4 | 8.39 M | 34.7 | 1.11 | 0.55 | 34.7 | +23.5 |
| 32 | 8 | 4.19 M | 23.1 | 1.66 | 0.42 | 23.1 | +17.5 |
| 64 | 16 | 2.10 M | 18.0 | 2.14 | 0.27 | 18.0 | +15.1 |
| 128 | 32 | 1.05 M | *queued* | | | | |

Against the time of 134 M cells on a single APU, extrapolated as 8 × 22.5 s = 180 s, the efficiency of S2 is 0.59 on 8 APUs and 0.16 on 64.

## Notes from the setup runs

These runs were made before the campaign and are not in it.

- **CPU binding makes things worse.** With `--cpus-per-task=48` (`srun -c 48`) and `OMP_PROC_BIND=spread`, which gives one socket per rank, 4 APUs ran slower than without binding. On 16.8 M cells, the time went from 12.0 s to 17.8 s; on the 4-APU weak run, from 34.6 s to 37.6 s. The host work therefore matters, and it seems to benefit from more threads than one socket has.
- **canoP needs GPU-aware MPI.** With `MPICH_GPU_SUPPORT_ENABLED=0`, every multi-rank run aborts at its first ghost exchange (`MPICH ERROR … Internal error`): the ghost buffers are device views passed straight to `MPI_Isend`/`MPI_Irecv`.
- **`AMD_GFX942_APU` does not compile.** With unified memory, `Kokkos::create_mirror_view` returns the HIPSpace view itself, and `DataArray::create_host_mirror_view` (kalypsso-core, `DataArray.h:116`) assigns it to a HostSpace view. The build therefore uses `AMD_GFX942`. Kokkos then warns that it runs "kernels for MI300X (discrete GPU) on a MI300A (APU)".
- **Ranks and APUs.** With `--gpus-per-node=4`, every rank sees the 4 APUs, and Kokkos picks one by local rank. The throughput of 2 and 4 ranks (up to 1949 Mcups) is well above that of one APU (745), so the ranks do use different APUs.

## To discuss

1. **Where do the ~8 ms per step of the strong-scaling floor go?** Candidates are the ghost exchange (latency of GPU-aware MPI between APUs), the global reduction of the time step, the synchronisations between kernels, and the launch of the pykokkos kernels from Python. The next step is a Kokkos Tools kernel-timer profile on 1 node (4 APUs) and on 8 nodes.
2. **Why does the weak-scaling overhead double between 16 and 32 APUs** (21 → 39 ms per step), and then stay flat at 64? Candidates are the network topology (Slingshot groups) and global operations that grow with the number of ranks.
3. **Unified memory.** Making kalypsso-core compile with `AMD_GFX942_APU`, by giving `create_mirror_view` an explicit `HostSpace()`, would remove the MI300X-on-MI300A warning. It would also tell whether host↔device copies cost anything on the APU.
4. **Host threads.** Is the host work parallel (Kokkos OpenMP)? Then one socket per rank should be enough, and the slowdown with binding needs an explanation.
5. **Load per APU.** At 16.8 M cells, an APU computes for 22.5 ms per step, and the overhead is of the same order from 16 APUs on. Larger loads, up to about 100 M cells in 128 GB, would show the best case of weak scaling.

## Reproduce

In canoP studio:
1. Clone this repository into `_campaigns/` of canoP.
2. Build canoP `530f358` with the HIP backend and `kokkos_arch_gpu = AMD_GFX942`.
3. Use the Slurm lines `--constraint=MI300`, `gpu_request = gpus-per-node` with 4 GPUs.
4. Launch the prepared runs.

The Analyse tab of the campaign (`analysis.py`) reads the logs and draws the figure above.

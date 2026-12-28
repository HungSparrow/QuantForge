# Track GPU — GPU Compute & GPU Handler (~30 weeks: 14 core + 16 advanced/expert)

> Directories: `libs/gpu/` (handler), `ml-platform/` (training/inference) · Back to [master roadmap](../ROADMAP.md)

Goal: understand CUDA from first principles, build a reusable **GPU handler** (resource management + job submission) in C++, and use it where GPUs actually pay off in quant work: simulation, parameter sweeps, feature computation, training and batched inference.

**Prerequisites:** STL weeks 4 (`unique_ptr`/RAII), 17 (`function`), 20 (allocators), 23 (concurrency). Linux or WSL2 with an NVIDIA GPU.

**Levels:** Core (GPU-1..GPU-4) → Advanced (GPU-5..GPU-11) → Expert (GPU-12..GPU-16). Core + GPU-5 are required for the capstone.

## Target metrics

| Area | Target |
|------|--------|
| Reduction / scan kernels | ≥ 80% of peak device memory bandwidth (measured with Nsight Compute) |
| Tiled SGEMM (your own) | ≥ 50% of cuBLAS on 4096² FP32; WMMA FP16 version ≥ 60% of cuBLAS FP16 |
| GPU handler overhead | Submit → kernel-start overhead < 10 µs p99 (excluding kernel time) for small jobs; < 2 µs with CUDA Graphs |
| Handler throughput | ≥ 100k small jobs/s submitted from 4 producer threads without deadlock or leak |
| Copy/compute overlap | ≥ 90% of H2D/D2H time hidden behind compute on pipelined workloads |
| Memory pool | Steady-state `cudaMalloc` calls = 0 after warm-up |
| Monte Carlo pricer | ≥ 50× faster than single-threaded optimised CPU at 10⁷ paths; error vs analytic Black–Scholes < 1e-3 |
| Parameter sweep | 10k backtest configurations on one day of bars in < 60 s |
| Batched inference | ≥ 50k samples/s (DeepLOB-size, FP16); p99 < 2 ms at batch 64 |
| Reliability | Fault-injection suite: 100% of injected CUDA errors surfaced as `expected` errors, zero crashes, zero leaks (compute-sanitizer clean) |

---

## GPU-1 — CUDA fundamentals [Core] (~2 weeks)

**Concepts**
- GPU vs CPU design: throughput vs latency; SMs, warps (32 threads), SIMT, warp divergence
- Thread hierarchy: grid → block → thread; indexing; grid-stride loops
- Memory hierarchy: registers, shared memory, L1/L2, global, constant, texture
- Host/device model, kernel launch asynchrony, implicit synchronisation points

**Build**
- [ ] WSL2 + CUDA toolkit setup notes in `docs/`; `nvidia-smi`, `deviceQuery`
- [ ] CMake `enable_language(CUDA)`, `CMAKE_CUDA_ARCHITECTURES`, separate compilation
- [ ] Kernels: vector add, SAXPY, element-wise map (grid-stride), naive reduction, tree reduction
- [ ] Inclusive/exclusive prefix scan (Hillis–Steele then Blelloch)
- [ ] `CUDA_CHECK` macro + error-to-string; kernel launch error check (`cudaGetLastError`)

**Verify**
- [ ] Every kernel tested against a CPU reference on random + edge sizes (0, 1, 31, 32, 33, 2²⁰+7)
- [ ] `compute-sanitizer --tool memcheck` and `racecheck` clean
- [ ] Bandwidth of SAXPY vs theoretical peak

**Stretch**
- [ ] Histogram kernel with atomics (global vs shared-memory privatisation)

**Read**
- Kirk, Hwu, El Hajj — *Programming Massively Parallel Processors* (4th ed.), ch. 1–6, 10–11
- NVIDIA — *CUDA C++ Programming Guide*

**Exit criteria:** correct, sanitizer-clean reduction and scan kernels with measured bandwidth.

## GPU-2 — Performance fundamentals [Core] (~2 weeks)

**Concepts**
- Coalesced access, strided access cost, AoS vs SoA
- Shared memory tiling, bank conflicts and padding
- Occupancy: registers/thread, shared memory/block, launch bounds
- Roofline model: arithmetic intensity, memory- vs compute-bound
- Latency hiding via parallelism (ILP and TLP)

**Build**
- [ ] Matrix transpose: naive → shared-memory tiled → bank-conflict-free
- [ ] SGEMM ladder: naive → shared tiling → register blocking (2D thread tile) → vectorised loads (`float4`)
- [ ] Optimised reduction: sequential addressing, first-add-during-load, unrolled last warp
- [ ] Roofline chart for your kernels (Nsight Compute)

**Verify**
- [ ] SGEMM % of cuBLAS at each ladder step, recorded in a table
- [ ] Nsight Compute: achieved occupancy, memory throughput, warp stall reasons for each step

**Stretch**
- [ ] Autotune tile sizes with a small search script

**Read**
- NVIDIA — *CUDA C++ Best Practices Guide*
- Harris — "Optimizing Parallel Reduction in CUDA" (NVIDIA)
- Williams, Waterman, Patterson — "Roofline: An Insightful Visual Performance Model" (CACM 2009)

**Exit criteria:** a documented optimisation ladder for SGEMM and transpose with profiler evidence for each step.

## GPU-3 — Asynchrony [Core] (~1 week)

**Concepts**
- Streams, default stream semantics (legacy vs per-thread), events, stream priorities
- Pinned (page-locked) memory and why async copies need it
- CUDA Graphs: capture, instantiate, update, launch overhead
- Stream-ordered allocator (`cudaMallocAsync`, memory pools)

**Build**
- [ ] Three-stage pipeline: chunked H2D → compute → D2H over N streams
- [ ] Event-based timing utilities
- [ ] Capture the pipeline in a CUDA Graph; compare launch overhead
- [ ] Experiment with `cudaMallocAsync` + `cudaMemPoolSetAttribute(ReleaseThreshold)`

**Verify**
- [ ] Nsight Systems timeline showing overlap; overlap % meets target
- [ ] Graph vs. stream launch overhead per kernel (µs)

**Stretch**
- [ ] Host callbacks (`cudaLaunchHostFunc`) vs. event polling latency

**Read**
- NVIDIA — *CUDA C++ Programming Guide*: Asynchronous Concurrent Execution, CUDA Graphs
- NVIDIA Developer Blog — "How to Overlap Data Transfers in CUDA C/C++" (Harris)

**Exit criteria:** a pipelined workload with ≥ 90% copy/compute overlap and a CUDA Graph version.

## GPU-4 — GPU handler [Core] (~3 weeks) — core deliverable

**Concepts**
- Ownership of device resources (RAII, move-only), lifetime vs. stream ordering
- Producer/consumer job submission, completion notification, backpressure
- Error model: sticky vs non-sticky CUDA errors; context corruption
- Testability: backend abstraction (CUDA / mock CPU)

**Build**
- [ ] RAII types: `DeviceBuffer<T>`, `PinnedBuffer<T>`, `Stream`, `Event`, `Graph` (move-only, like your `unique_ptr`)
- [ ] Caching device allocator with size classes and stream-aware reuse (STL week 20 ideas)
- [ ] `GpuJob` = type-erased callable (STL week 17 `function`) + input/output buffers + priority
- [ ] Bounded MPSC submission queue (LL-4) → one dispatcher thread per device → stream pool
- [ ] Completion: `std::future`-like handle + optional callback on a completion thread
- [ ] Device discovery, capability checks, multi-GPU round-robin / least-loaded placement
- [ ] Errors returned as `expected<T, GpuError>` (STL week 14); CPU fallback backend
- [ ] Metrics: queue depth, wait time, kernel time, H2D/D2H time, pool usage (INF-7)
- [ ] Mock backend so the whole handler is unit-tested on machines without a GPU

**Verify**
- [ ] Overhead and throughput benchmarks per target metrics table
- [ ] TSan on the host side (mock backend); compute-sanitizer on the CUDA backend
- [ ] Stress: random job sizes, random cancellations, producer bursts for 10 min — no leak, no deadlock

**Stretch**
- [ ] Job dependencies (DAG) mapped to events between streams

**Read**
- NVIDIA — *CUDA Runtime API* reference (streams, events, memory pools)
- RAPIDS Memory Manager (RMM) design documentation
- Williams — *C++ Concurrency in Action* (2nd ed.)

**Exit criteria:** a tested, benchmarked `libs/gpu` handler library used by at least one consumer.

## GPU-5 — Quant kernels [Advanced] (~2 weeks)

**Concepts**
- Parallel RNG: Philox / XORWOW, per-thread streams, reproducibility
- Variance reduction: antithetic variates, control variates, quasi-random (Sobol)
- Embarrassingly parallel parameter sweeps vs. sequential dependency in backtests

**Build**
- [ ] Monte Carlo European option pricer with cuRAND; validate vs Black–Scholes
- [ ] Path-dependent: Asian and barrier options; Greeks via pathwise / bumping
- [ ] Batched vectorised backtest sweep: one thread/warp per parameter set over bar data
- [ ] Rolling-window features (mean, std, EWMA, z-score) using scans
- [ ] Covariance / correlation matrix of N assets via cuBLAS `syrk`
- [ ] All kernels exposed as `GpuJob`s through the handler and as Python functions (INF-6)

**Verify**
- [ ] Speedup vs optimised multi-threaded CPU (not just single-threaded) — record both
- [ ] Monte Carlo error vs analytic and convergence rate O(1/√N)
- [ ] Sweep results bit-identical (or within tolerance) to CPU backtester for sampled configs

**Stretch**
- [ ] Sobol quasi-random + Brownian bridge

**Read**
- Glasserman — *Monte Carlo Methods in Financial Engineering*
- NVIDIA — cuRAND library documentation
- Salmon et al. — "Parallel Random Numbers: As Easy as 1, 2, 3" (Philox, SC 2011)

**Exit criteria:** Monte Carlo pricer and parameter sweep running through the handler with validated results and honest CPU-vs-GPU numbers.

## GPU-6 — GPU data processing [Advanced] (~1 week)

**Concepts**
- Columnar data on GPU; Arrow device memory; when transfer cost kills the speedup

**Build**
- [ ] Port one DP feature pipeline (bars + rolling features) to cuDF or Polars GPU engine
- [ ] Arrow CPU ↔ GPU interop; zero-copy hand-off to your own kernels via `__cuda_array_interface__` / DLPack

**Verify**
- [ ] Benchmark vs. Polars CPU at 1M, 10M, 100M rows; include transfer time

**Stretch**
- [ ] GPU as-of join implementation

**Read**
- RAPIDS cuDF documentation
- DLPack specification

**Exit criteria:** a measured decision on which DP pipelines run on GPU.

## GPU-7 — GPU inference [Advanced] (~2 weeks)

**Concepts**
- Latency vs throughput; dynamic batching windows; PCIe transfer cost per request
- TensorRT engine build, precision modes, optimisation profiles for dynamic shapes

**Build**
- [ ] ONNX Runtime CUDA EP and TensorRT engine for the ML-4 model
- [ ] Dynamic batcher inside the GPU handler: max batch size + max wait (µs) policy
- [ ] Pinned IO buffers and CUDA Graph capture for fixed-shape inference
- [ ] Decision matrix: which models stay on CPU for the latency-critical path (ML-7)

**Verify**
- [ ] Latency/throughput curves vs batch size and wait window
- [ ] Parity vs PyTorch reference outputs (FP32 and FP16)

**Stretch**
- [ ] Triton Inference Server deployment and comparison with your in-process batcher

**Read**
- NVIDIA — *TensorRT Developer Guide*
- ONNX Runtime — CUDA / TensorRT Execution Provider docs
- Crankshaw et al. — "Clipper: A Low-Latency Online Prediction Serving System" (NSDI 2017)

**Exit criteria:** batched GPU inference through the handler with documented latency/throughput trade-offs.

## GPU-8 — Training performance [Advanced] (~1 week)

**Concepts**
- AMP (FP16/BF16), loss scaling; `torch.compile`; channels-last; fused optimisers
- Input pipeline bottlenecks; host-side augmentation cost

**Build**
- [ ] AMP + `torch.compile` for ML-4 training
- [ ] DataLoader tuning: workers, pinned memory, prefetch factor, persistent workers
- [ ] PyTorch profiler trace and fixes for top-3 bottlenecks
- [ ] Multi-GPU DDP if hardware allows (else single-GPU gradient accumulation)

**Verify**
- [ ] GPU utilisation ≥ 80%; samples/s before vs after
- [ ] No accuracy regression with AMP

**Stretch**
- [ ] FSDP experiment on a larger model

**Read**
- PyTorch docs — Automatic Mixed Precision, Profiler, `torch.compile`
- Micikevicius et al. — "Mixed Precision Training" (ICLR 2018)

**Exit criteria:** training is GPU-bound, not input-bound, with profiler evidence.

## GPU-9 — Warp-level programming & CUB/Thrust [Advanced] (~2 weeks)

**Concepts**
- Warp shuffle (`__shfl_sync`, `__shfl_down_sync`), vote (`__ballot_sync`), warp-synchronous programming rules (Volta+ independent thread scheduling)
- Cooperative groups: thread-block tiles, grid-wide sync
- Library primitives: CUB block/warp/device-wide reduce, scan, radix sort, select

**Build**
- [ ] Warp-shuffle reduction and scan; compare to shared-memory versions
- [ ] Stream compaction (filter) with ballot + popc
- [ ] Re-implement GPU-5 rolling features using CUB device-wide scans
- [ ] GPU order-book snapshot builder: sort L2 diffs by (symbol, price) with CUB radix sort, segmented reduce to levels

**Verify**
- [ ] Your kernels vs CUB vs Thrust timings
- [ ] Correctness on non-multiple-of-32 sizes and full-mask edge cases

**Stretch**
- [ ] Decoupled look-back single-pass scan (as in CUB)

**Read**
- NVIDIA Developer Blog — "Using CUDA Warp-Level Primitives" (Lin & Grover)
- Merrill & Garland — "Single-pass Parallel Prefix Scan with Decoupled Look-back" (2016)
- CUB and Thrust documentation

**Exit criteria:** warp-level kernels at or near CUB performance, and a GPU batch L2 snapshot builder.

## GPU-10 — Scheduling, sharing & backpressure in the handler [Advanced] (~2 weeks)

**Concepts**
- Multiple tenants on one GPU: priority streams, time-slicing, MPS, MIG (where supported)
- No preemption of running kernels in practice → keep kernels short for latency-critical tenants
- Admission control, backpressure, deadlines, load shedding

**Build**
- [ ] Priority classes: `latency_critical` (inference) vs `batch` (sweeps, training) mapped to high/low priority streams
- [ ] Kernel chunking for batch jobs so latency jobs never wait more than one chunk
- [ ] Bounded queues with policies: block, reject, drop-oldest; deadline-aware dropping
- [ ] Per-tenant memory quotas in the caching allocator
- [ ] Document MPS / MIG setup and when each applies

**Verify**
- [ ] Mixed workload test: inference p99 with and without concurrent batch sweeps — interference < 2× isolated p99
- [ ] Overload test: queue stays bounded, rejections counted, no OOM

**Stretch**
- [ ] Weighted fair queuing across tenants

**Read**
- NVIDIA — *Multi-Process Service* documentation; *Multi-Instance GPU User Guide*
- Gujarati et al. — "Serving DNNs like Clockwork: Performance Predictability from the Bottom Up" (OSDI 2020)

**Exit criteria:** the handler isolates latency-critical inference from batch work with measured interference bounds.

## GPU-11 — Fault injection & reliability [Advanced] (~1 week)

**Concepts**
- Sticky errors (illegal address) vs recoverable errors (OOM, invalid value); context reset
- Xid errors, ECC, thermal throttling, driver resets

**Build**
- [ ] Fault-injection layer in the handler backend: inject OOM, launch failure, timeout, sticky error
- [ ] Recovery policy: retry, fall back to CPU, mark device unhealthy, recreate context (process restart if needed)
- [ ] Watchdog: jobs exceeding deadline are reported; device health metrics (temperature, clocks, ECC via NVML)

**Verify**
- [ ] Fault-injection suite meets the reliability target metric
- [ ] Long soak test (≥ 12 h) with random faults

**Stretch**
- [ ] Chaos mode toggled from config in paper trading

**Read**
- NVIDIA — *NVML API Reference*
- NVIDIA — *XID Errors* documentation

**Exit criteria:** every injected GPU fault is surfaced, handled and recovered without a crash or leak.

## GPU-12 — Tensor Cores, WMMA & quantised inference [Expert] (~2 weeks)

**Concepts**
- Tensor Core MMA shapes, FP16/BF16/TF32/INT8/FP8 precisions, accumulation precision
- WMMA API vs. inline PTX `mma.sync`; data layout requirements
- Quantisation: calibration, per-channel scales, accuracy impact

**Build**
- [ ] WMMA-based FP16 GEMM; compare with your FP32 SGEMM and cuBLAS
- [ ] INT8 TensorRT engine for the ML model with calibration on a held-out set
- [ ] FP8 experiment if hardware supports it (Hopper/Ada)

**Verify**
- [ ] WMMA GEMM % of cuBLAS FP16 meets target
- [ ] INT8 vs FP16 vs FP32: latency, throughput, prediction diff, after-cost PnL in backtest

**Stretch**
- [ ] Use `ldmatrix` / `mma.sync` PTX directly

**Read**
- NVIDIA — *CUDA C++ Programming Guide*: Warp Matrix Functions
- NVIDIA — *TensorRT Developer Guide*: Working with INT8
- Micikevicius et al. — "FP8 Formats for Deep Learning" (2022)

**Exit criteria:** a Tensor Core GEMM and a quantised inference engine with measured accuracy/latency trade-offs.

## GPU-13 — CUTLASS & OpenAI Triton kernels [Expert] (~2 weeks)

**Concepts**
- CUTLASS hierarchy: thread-block tile → warp tile → MMA; epilogue fusion
- Triton programming model: block-level programs, autotuning, Python-authored kernels
- Kernel fusion to cut memory traffic

**Build**
- [ ] Fused CUTLASS GEMM + bias + activation epilogue for an MLP layer
- [ ] Triton kernels: fused LayerNorm, fused rolling z-score feature, softmax
- [ ] Integrate a Triton kernel into PyTorch training (custom op) and compare to eager

**Verify**
- [ ] Fused vs unfused memory traffic and time (Nsight Compute)
- [ ] Triton autotune results table

**Stretch**
- [ ] Flash-attention-style fused attention in Triton for the Transformer LOB model

**Read**
- NVIDIA — CUTLASS documentation and examples
- Tillet, Kung, Cox — "Triton: An Intermediate Language and Compiler for Tiled Neural Network Computations" (MAPL 2019)
- Dao et al. — "FlashAttention" (NeurIPS 2022)

**Exit criteria:** at least two fused custom kernels in production paths with profiler-backed gains.

## GPU-14 — Persistent kernels for low-latency [Expert] (~2 weeks)

**Concepts**
- Launch overhead floor; persistent kernels polling a device-side work queue
- Host↔device signalling: mapped pinned memory, `volatile` / atomics with system scope, memory fences
- Why this is risky: occupies SMs, power, starvation of other work

**Build**
- [ ] Persistent kernel consuming jobs from a lock-free ring in mapped pinned memory
- [ ] Host producer writes request, device writes result + flag; host spins on flag
- [ ] Compare round-trip latency vs. normal launch vs. CUDA Graph launch

**Verify**
- [ ] Round-trip p50/p99 histogram (LL-1) for each approach
- [ ] Correctness under memory-ordering stress (`cuda::atomic` with `thread_scope_system`)

**Stretch**
- [ ] Integrate as a "low-latency lane" in the GPU handler

**Read**
- NVIDIA — *CUDA C++ Programming Guide*: Memory Fence Functions, System-scope atomics; libcu++ (`cuda::atomic`) docs
- Gupta, Stuart, Owens — "A Study of Persistent Threads Style GPU Programming for GPGPU Workloads" (InPar 2012)

**Exit criteria:** measured evidence of when persistent kernels beat graph launches — and the cost they impose.

## GPU-15 — Multi-GPU & NCCL [Expert] (~2 weeks)

**Concepts**
- Peer-to-peer access, NVLink vs PCIe topology (`nvidia-smi topo -m`)
- Collectives: all-reduce, all-gather, reduce-scatter; ring vs tree algorithms
- Data parallel vs model parallel; sharded parameter sweeps

**Build**
- [ ] Multi-GPU placement in the handler using topology info
- [ ] NCCL all-reduce benchmark; multi-GPU Monte Carlo with reduction
- [ ] DDP training run across GPUs (or cloud rental for a day if no local hardware)

**Verify**
- [ ] Scaling efficiency (1 → N GPUs) table for Monte Carlo and training
- [ ] Bus bandwidth vs theoretical for all-reduce

**Stretch**
- [ ] Multi-node NCCL on two cloud instances

**Read**
- NVIDIA — *NCCL User Guide*
- Li et al. — "PyTorch Distributed: Experiences on Accelerating Data Parallel Training" (VLDB 2020)

**Exit criteria:** multi-GPU workloads with measured scaling efficiency.

## GPU-16 — GPUDirect & the data path (conceptual + lab) [Expert] (~1 week)

**Concepts**
- GPUDirect RDMA (NIC ↔ GPU), GPUDirect Storage (NVMe ↔ GPU), bypassing host bounce buffers
- Where it matters in trading (FPGA/NIC → GPU pipelines) and where it does not

**Build**
- [ ] Design note: end-to-end market-data → GPU path with and without GPUDirect, latency budget per hop
- [ ] Lab (if hardware allows): `kvikio` / cuFile reading Parquet replay data directly to GPU

**Verify**
- [ ] Read throughput vs. standard read + H2D copy

**Stretch**
- [ ] Survey of FPGA vs GPU in low-latency trading with sources

**Read**
- NVIDIA — *GPUDirect RDMA* documentation; *GPUDirect Storage* documentation

**Exit criteria:** a written, numbers-backed design note on the GPU data path.

---

## Common pitfalls

- Timing kernels without synchronisation (measuring launch, not execution).
- Comparing GPU to single-threaded naive CPU and calling it a 100× win.
- Forgetting transfer time; small batches are often faster on CPU.
- `cudaMalloc`/`cudaFree` on the hot path — implicit device synchronisation.
- Using the legacy default stream and silently serialising everything.
- Warp-synchronous code without `_sync` masks (breaks on Volta+).
- Swallowing sticky errors and continuing with a corrupted context.
- Long batch kernels starving latency-critical inference (no preemption to save you).
- Non-reproducible Monte Carlo because RNG state depends on launch config.

## Deliverables & portfolio artifacts

- `libs/gpu/` handler: RAII wrappers, caching allocator, priority scheduler, mock backend, fault-injection tests
- Kernel optimisation write-up: SGEMM / reduction ladder with Nsight screenshots and roofline chart
- Monte Carlo pricer + parameter sweep with CPU-vs-GPU benchmark report
- Batched inference service with latency/throughput curves and INT8/FP16 comparison
- Persistent-kernel vs graph-launch latency study
- Design note on GPU data path / GPUDirect

## Interview talking points

- Walk through the optimisation ladder of your SGEMM and what each profiler metric told you
- How the GPU handler manages lifetimes across asynchronous streams (RAII + stream ordering)
- Scheduling latency-critical and batch work on one GPU without preemption
- When GPU is the wrong answer in a trading system, with your measured numbers
- How you made Monte Carlo results reproducible across launch configurations
- Fault handling: sticky vs recoverable CUDA errors and your recovery policy
- Persistent kernels: latency gained vs. cost paid

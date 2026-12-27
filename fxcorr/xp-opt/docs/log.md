# 运行台账

按时间顺序记录**当前口径**（单任务：一个 (batch, ds 组)）相关的实验、失败与修复。
正式结果索引在 `results/README.md`。

**历史归档**（早期全批单进程口径，仅作对照）：

- [`archive/band-block-parallelism.md`](archive/band-block-parallelism.md) —— band 并行、
  ds×block 并行（劣化/未验证，未采用）；
- [`archive/full-batch-omp-scans.md`](archive/full-batch-omp-scans.md) —— 2 站/4 站全批
  OMP 扫描、目录整理；
- [`archive/thread-scan-20261108.md`](archive/thread-scan-20261108.md) —— 2 站全批线程
  扫描（已被单任务标定取代）。

## 2026-11-15 xmac OMP 扩展性分析：线程落点/NUMA 是主因

### 1. 先排除任务不均与固定开销

- 32 个输出频率 × 1 个 xmac stride = **32 个 pass**；每个 pass 为 24 条有效
  基线 × 1 个极化积 × 10 个 buffered FFT × 128 通道。用 `.input` 的
  BASELINE 表统计：32 个频率的基线数、极化积数**逐项都是 24**，任务等成本；
  OMP=2/4/8 分别 16/8/4 个 pass/线程，`schedule(static)` 无余数。
- 每 subint 调 `xmacBatch` **128 次**（blockspersend=1280、numbufferedffts=10），
  200 subint = **25,600 个并行区**。空 32 迭代并行区实测
  2.68/4.66/10.19 µs（OMP=2/4/8），合计 0.07/0.12/0.26 s；
  `fxpasses` 串行构造 25,600 次实测 0.171 s。均不足 xmac 的 2%。

### 2. 落点实验（OMP=4，同数据、同镜像）

| 绑定 | wall | station | xmac | wacc |
|---|---|---|---|---|
| `close`（全在 node0） | 67.85 | 45.08 | **18.91** | 1.48 |
| 默认（不绑核） | 82.41 | 50.63 | 24.93 | 2.26 |
| `spread`（2+2 跨 NUMA） | 91.98 | 52.39 | **34.62** | 2.11 |

- libgomp 默认亲和性 `0-383`，不绑核；`spread` 时采样到线程在 CPU
  0/48/96/144——node0 两个、node1 两个。
- 同一份代码/数据，`spread` 对 `close`：xmac **1.83×**、wacc 1.43×、
  station 1.16×、wall 1.36×。正式两轮的 T=4 xmac 31.1/36.9 s 与 `spread`
  同量级；默认 T=2/T=8 的 probe 也出现 xmac 40.9/15.2 s 的极端值。
- **`numactl ... docker run` 无效**：容器由 daemon 启动，实测容器内
  `Cpus_allowed_list` 仍为 `0-383`、`Mems_allowed_list` 仍为 `0-1`；
  要用 `OMP_PROC_BIND/PLACES` 或 docker `--cpuset-cpus/--cpuset-mems`。

### 3. 绑定后的真实曲线（docker cpuset 0..N-1 + mems=0）

| OMP | wall | station | xmac | wacc | wall 相对 T1 |
|---|---|---|---|---|---|
| 1 | 209.39 | 174.09 | 28.47 | 4.43 | 1.00× |
| 2 | 116.70 | 89.65 | 21.51 | 2.97 | 1.79× |
| 4 | 65.82 | 44.99 | 16.87 | 1.43 | 3.18× |
| 8 | 36.04 | 22.91 | 9.82 | 0.78 | 5.81× |

- xmac 变为**单调但次线性**：1.32× / 1.69× / 2.90×（OMP=2/4/8）；
  station 为 1.94× / 3.87× / 7.60×，接近线性。
- 与不绑核的正式值相比：T=4 wall 85.9/91.5 → 65.8（−23%～−28%），
  T=8 50.7/55.8 → 36.0（−29%～−35%）。
- 同内核微基准（taskset 单节点）：T=1/4/8 = 16.1/11.2/5.8 s（T=2 在
  17.2–24.2 s 间波动，受宿主负载影响），T=8 也只有约 2.8×，与 app 的
  2.90× 同量级——说明 xmac 还有**内核级**的带宽/延迟上限，绑核只能消除
  落点波动，不能把它变成线性。

### 4. 结论与下一步

- **扩展不单调的主因是线程/内存落点抽签**，不是任务不均、OpenMP 固定开销
  或串行 `fxpasses` 构造；同 OMP 下不同落点可差 1.8×。
- 所有 OMP 扫描与正式对比必须固定绑定（`OMP_PROC_BIND=close
  OMP_PLACES=cores` 或 docker cpuset）并在结果中记录；现有未绑核的
  OMP=4/8 正式数字不能直接用于扩展性判断。
- xmac 自身在 8 线程仍只有 2.90×，是下一个优化对象：优先做**循环交换**
  （pass 在最外层并行、fftloop 在内层，每线程只碰自己的 pass/累加器，
  并行区从 25,600 个降到 200 个、改善 L2 复用）、**conj 与 mul-add 融合**
  （去掉 `conjbuf` 的写回读）、预计算 pass/基线描述并把配置查找移出内层。

## 2026-11-15 xpp 绑核 + xmac 循环交换（实施与实测）

### 1. 绑核（只改 xpp 启动脚本）

- `run_xpp.sh` 新增 `--bind close|spread|none`（默认 `close`）、
  `--cpuset auto|none|<显式>`（默认 `auto`；OMP ≤ 96 时
  `--cpuset-cpus=0..N-1 --cpuset-mems=0`）、`--mems`、`--no-bind`。
- `OMP_PROC_BIND` / `OMP_PLACES` / `OMP_DISPLAY_AFFINITY` 透传进容器；
  `manifest.json` / `metrics.json` 记录 `omp_proc_bind`、`omp_places`、
  `cpuset_cpus`、`cpuset_mems`。
- `run_xp.sh` 未改：xp 保持参照原样（不绑核）。

### 2. xmac 循环交换（只改 fxcorr-xpp）

- 新增 `XmacEngine::xmacBatchPeriod(fftloop0, fftloop1, ...)`：
  `xmacBatch` 改为薄包装，共用 `xmacBatchRange`。
- 非 pulsar 路径：`#pragma omp parallel for` 仍按 pass 分线程，但每个线程在
  内层按 fftloop 升序处理整个 uvshift 周期；`resultindex` 每个 fftloop
  从 `pass.baseoffset` 重置，所以每个累加器的加法顺序不变。
- pulsar 路径：`bins` 是共享 scratch，多 fftloop 范围自动退回逐 fftloop
  处理（行为与改动前相同）。
- `main.cpp` 按 `maxxcblocks` 的 uvshift 周期组织：每周期先
  `xmacBatchPeriod`，再逐 fftloop `accumulateWeights`，最后
  `uvshiftAndAverage`；尾部不足一个周期同样处理。

### 3. 实测（4 站 1.024 s，绑核 cpuset 单节点，SWIN md5 全同）

对照 = 同一 workdir/镜像下、未改 xpp 但用 cpuset 绑定的基线；
新增 = 循环交换版二进制（`run_xpp.sh -b` 挂载），同样 cpuset 绑定。

| OMP | wall 基线→新 | Δwall | station 基线→新 | xmac 基线→新 | Δxmac | wacc 基线→新 |
|---|---|---|---|---|---|---|
| 1 | 209.39→204.52 | −2.3% | 174.09→173.96 | 28.47→24.68 | **−13.3%** | 4.43→3.39 |
| 2 | 116.70→111.16 | −4.7% | 89.65→88.85 | 21.51→17.27 | **−19.7%** | 2.97→2.46 |
| 4 | 65.82→64.21 | −2.4% | 44.99→44.51 | 16.87→15.72 | −6.8% | 1.43→1.40 |
| 8 | 36.04→35.78 | −0.7% | 22.91→22.70 | 9.82→9.69 | −1.3% | 0.78→0.82 |

- 四次运行的 SWIN md5 均为 `49551190c5f3ef8d2da790dcdaa7367a`；
  OMP=1/2/4/8 与 xp 逐字节一致。
- 循环交换对 xmac 的收益集中在中低线程数（OMP=1/2 约 −13%/−20%）；
  OMP=8 时 xmac 已只占 wall 27%，且本身接近带宽/延迟上限，收益约 −1%。
- wall 的改善被 station（OMP=8 占 63%）稀释为 0.7%–4.7%。
- 本次测试的二进制在 difx 宿主上构建后用 `-b` 挂载，**镜像
  `fxcorr/fxcorr:latest` 尚未重建**；正式归档前需重建镜像并复跑。

### 4. 镜像重建

- 2026-11-15 14:41（CST）重建 `fxcorr/fxcorr:latest`，镜像 ID
  `sha256:fdd3e867…`（manifest list）。镜像内
  `/usr/local/difx/bin/fxcorr-xpp` 已核对含 `xmacBatchPeriod` /
  `xmacBatchRange` 符号（宿主 `nm`），不再是旧二进制。
- 随后用该镜像、`run_xpp.sh --formal` 默认绑核跑正式 OMP=1/2/4/8 扫描，
  run-id 带 `-bind`，结果落 `results/20261115/`。

### 5. 正式绑核扫描（新镜像）

条件：镜像 `sha256:fdd3e867…`；`run_xpp.sh --formal` 默认 `--bind close` +
`--cpuset auto`（OMP=1/2/4/8 → cpuset 0-0/0-1/0-3/0-7，mems=0）；
每档 1 次；四次 SWIN md5 全为 `49551190c5f3ef8d2da790dcdaa7367a`。

| OMP | wall | station | xmac | wacc | 旧 cpuset 基线 xmac | Δxmac |
|---|---|---|---|---|---|---|
| 1 | 205.88 | 174.05 | 25.92 | 3.42 | 28.47 | −8.9% |
| 2 | 115.27 | 88.53 | 21.54 | 2.68 | 21.51 | +0.1% |
| 4 | 66.93 | 44.87 | 17.83 | 1.58 | 16.87 | +5.7% |
| 8 | 35.18 | 22.49 | 9.22 | 0.90 | 9.82 | −6.1% |

### 6. 编译器差异排查（同日，结论：不存在可复现的 g++14 劣化）

同一份源码，difx 宿主 g++ 13.3 构建的 xpp（`-b` 挂载）为 xmac
24.68/17.27/15.72/9.69；镜像内 Debian 13 g++ 14.2 构建的版本为
25.92/21.54/17.83/9.22，OMP=2/4 上镜像版慢约 25%/13%，曾疑为代码生成问题。

- **静态对比**：反汇编 `xmacBatchRange._omp_fn.0`（宿主 1085 行/镜像 1144 行）
  显示两者均为 `-O2 -march=x86-64`、纯 SSE（无 ymm/zmm）、同一套
  4×`mulps`+`addps` 复数乘结构，指令 mix 基本一致；`DW_AT_producer` 差异只有
  宿主版多 Ubuntu 默认的 stack-protector/clash/CET、镜像版为 `-no-pie`。
- **运行时 A/B**：同一新镜像、同绑核（cpuset 0..N-1、mems=0）下交替跑两种
  二进制，OMP=2/4 各 2 轮（scratch 结果，非正式）：

| OMP | host g++13 xmac r1/r2 | image g++14 xmac r1/r2 | station 四轮 |
|---|---|---|---|
| 2 | 21.93 / 19.85 | 18.61 / 18.17 | 88.31 / 88.03 / 88.09 / 88.13 |
| 4 | 15.71 / 16.91 | 16.77 / 17.90 | 44.40 / 44.47 / 44.06 / 44.79 |

- 两档方向相反（OMP=2 镜像快约 12%，OMP=4 镜像慢约 6%），差异幅度与轮间波动
  同量级（OMP=2 的 xmac 单次波动约 2 s、约 10%；station 稳定）。运行期间机器上
  另有 5 个容器、load 从 0.4 升到 4.3。
- **结论**：此前的 25%/13% 是测量波动，不是编译器代码生成差异；正式表的 xmac
  单档数据应视为 ±5–10% 的单次采样。八次运行 SWIN md5 全同（`49551190…`）。
## 2026-11-15 单任务标定（Step 1）

口径：单任务 = (batch `00000001`, ds 组 0) = 8 ds（4 站 × 2 极化）；
`workdir-4st-b1024ms-n3`；分片模式写 `vis-parts/00000001/ds0.part`；
xpp 用当时镜像内二进制（循环交换版），绑核 cpuset 0..P-1、mems=0；每档 1 次。

| 实现 | P | wall | station | xmac | wacc | 相对 xp1 |
|---|---|---|---|---|---|---|
| xp | 1 | 50.13 | 40.75 | 6.76 | 1.52 | 1.00× |
| xpp | 1 | 47.03 | 39.03 | 5.85 | 1.37 | 1.07× |
| xpp | 2 | 27.79 | 20.15 | 5.85 | 1.01 | 1.80× |
| xpp | 4 | 17.71 | 10.55 | 5.77 | 0.68 | 2.83× |
| xpp | 8 | 12.68 | 6.47 | 4.90 | 0.46 | 3.95× |
| xpp | 16 | 24.85 | 15.76 | 7.23 | 0.94 | 2.02× |

- 全部 run 的 `.part` md5 为 `56039479bdd341ef3072118c82019748`（281,088 B），
  与 xp 一致。
- **xmac 在单任务内基本串行**：并行维度是"已用频率 × xmac stride"，该组只有
  1 个 pass；P=2..8 的变化来自噪声/自旋（P=8 的 user 时间中约 35 s 是空闲线程
  自旋），不是有效加速。
- **station 在 P=8 达到 6.3×**（40.75→6.47 s）。
- **P=16 反而变慢**（24.85 s）：`schedule(dynamic)` 在 32 个迭代（24 个立即
  `continue`）上分配不均，有线程拿到两个真实 ds；用 cpuset 0-15 与 16-31 复现，
  排除核区争用。

## 2026-11-15 Step 2：xmac 任务并行 + station 紧凑调度

改动（只改 fxcorr-xpp）：

- `main.cpp`：station 阶段先构造 active ds 紧凑列表，再 `schedule(static)`；
- `xmac.cpp`：非 pulsar 路径把每个 pass 拆成 (baseline, pol product) 任务，
  预计算每个任务的 `threadcrosscorrs` 偏移；每个累加器的加法顺序不变；
  pulsar 路径保留原 pass 并行（共享 `bins`）。

实测（同 Step 1 条件，宿主 g++13 构建、`-b` 挂载；P=1/2/3/4/8 各 2 轮）：

| P | wall（均值） | station | xmac（均值） | wacc | 相对 xp1 |
|---|---|---|---|---|---|
| 1 | 47.51 | 39.03 | 6.42 | 1.35 | 1.06× |
| 2 | 27.37 | 19.80 | 5.96 | 0.86 | 1.83× |
| 3 | 20.22 | 14.73 | 4.11 | — | 2.48× |
| 4 | 14.53 | 9.90 | 3.37 | 0.52 | 3.45× |
| 8 | 8.64 | 5.18 | 2.40 | 0.36 | 5.80× |
| 16 | 9.71（1 次） | 5.87 | 2.22 | 0.77 | 5.16× |

- 全部 `.part` md5 仍为 `56039479…`，逐字节一致。
- station 修正生效：P=16 从 24.85→9.71 s；P=8 6.5→5.2 s。
- xmac 串行 6.4 s → P=8 2.4 s（2.7×），但 P=2 只有 1.08×、P=4 1.9×，
  扩展不足；任务数应为 24（6 基线 × 4 极化），下一步先诊断（任务数/串行前导/
  内存或同步开销），再决定 AVX 与 wacc 的顺序。
- 端到端：xpp P=8 8.64 s，相对 xp OMP=1 的 50.13 s 为 **5.80×**。

## 2026-11-15 Step 3：xmac 内核诊断与 AVX2（已验证无效，已回滚）

- 诊断（Step 2 的扩展不足）：`FXCORR_XPP_DEBUG=1` 打印出每次调用
  `tasks=192`、`pass_setup≈0`、`task_setup≈0`，并行区耗时逐 subint 稳定
  （P=1 中位数 31.97 ms、P=8 12.11 ms），排除任务数不足与串行前导。
  机器频率实测 3.04–3.06 GHz（P=1 与 P=8 相同），排除降频；cpuset
  0-7/0-63/96-103 结果一致，排除核区/缓存切片。
- 单独 kernel 微基准（192 任务、200 subint、cpuset 0..P-1）：
  SSE 5.75/3.91/2.53/1.48 s（P=1/2/4/8，8 线程 3.9×）；
  AVX2 6.02/3.12/1.97/1.09 s（8 线程 5.5×，P=8 绝对时间 1.36×）。
  **kernel 本身也撞内存墙。**
- AVX2 实现检查：`target("avx2")` 克隆确实生成了 256 位代码
  （反汇编 53 处 ymm、8 处 vmulps），且运行时确认选中（run.log 有
  `xMAC kernel = avx2`）。整程序结果：P=1 xmac 7.45 s、P=8 2.37 s，
  对 SSE 的 6.25/2.31 无收益且 P=1 慢 19%。
- **排除实现问题**：把 `xmac.cpp` 整文件用 `-mavx2` 重编（不是 target
  克隆）再测：P=1 xmac 7.23–7.26 s（仍比 SSE 慢），P=8 2.20–2.24 s
  （约 4%，在波动内）。整程序口径下 AVX2 无效，不是克隆写法的锅。
- **已回滚**：删除 `xmac_core_avx2`、`FXCORR_XPP_SIMD` 开关与分派；
  保留 `spectra()`/`numChannels()` 的循环外提（默认路径 xmac
  P=1 6.20 s、P=8 2.36 s，较回滚前 6.42/2.40 略好）。回滚后 P=1/P=8
  的 `.part` md5 仍为 `56039479…`。
- 结论：xmac 的下一步不是加宽 SIMD，而是减少访存冗余（任务粒度/数据复用）；
  station 仍是 wall 主体（P=8 时 5.2/8.6 s）。

## 2026-11-15 Step 4：station 段内部 profile

- LD_PRELOAD 探针（容器内，P=1，g=0）：station 39.0 s 中
  `fftwf_execute` 3.13 s（16.18M 次）、`mark5_unpack_with_offset` 2.62 s
  （2.02M 次）、PCal 提取器 3.10 s（16.16M 次），合计 **22%**；
  xmac 侧同口径另有 5.9 s。
- `main.cpp` 的 STPROF（`FXCORR_XPP_PROF=1`，默认关）：P=1 时
  process **33.29 s（85%）**、归约 3.84 s（10%）、collect 1.78 s（4.5%）、
  setup/tail ≈0.05 s；P=8 时 CPU 总量相同（process 33.28 s）。
- process 扣掉 FFT/unpack/pcal 后仍有约 24.5 s：per-band 的 FFT in/out
  memcpy、frac 旋转、conj、autocorr 与标量簿记，没有单一的大头。
- fxcorrcommon 用 `-O3` 重编（/tmp 试验，不改仓库构建）：process
  33.3→31.1 s（−6.5%）、归约 3.84→2.67 s（−30%）、station 39.0→35.7 s
  （−8.5%），`.part` md5 不变。**单靠编译优化不够。**
- 结构结论：station 的代价分散在每 (block, band) 的若干 128 点小循环里；
  进一步优化需要动共享库 `fxcorrcommon`（融合 conj+autocorr、减少
  per-band 拷贝），这会影响 xp 参照的性能口径——待定。

## 2026-11-15 Step 5：串行直累加 + pcal 单独停放（库新增接口）

发现：旧 xpp 即使串行也启用 per-block 累加器，每个 block 清零 + 写块槽，
每批约 2.05M block × 8 band，process 33.3 s；其中缩减（3.84 s）与清零/写槽
（约 9.8 s）都是可以省掉的。

实现（保持 xp 行为不变）：

- `fxcorrcommon` 新增 **`Mode::enableBlockPcal(slotcount)`** 与
  `blockpcalslots`：只分配 pcal 的每块停放槽；`clearBlockAccumulators`
  改为 ac 与 pcal 各自按自己的槽数清零。默认路径（`enableBlockAccumulators`）
  行为不变。
- xpp 串行路径（`blockthreads==1`）：**不启用 ac/权重块累加器**，直接按块序
  累加到 `autocorrelations`/`weights`（等价 f 的 nthreads=1）；pcal 仍按块停放
  并按块序归约——因为 xp 本身启用了完整块累加器，pcal 的加法顺序必须保持一致。

验证（4 站 1.024 s、g=0）：

- `.part` md5 `56039479…`、`pcal.bin` 8 个文件、PCAL 文本 8 个文件，三者都与
  `fxcorr-xp` **逐字节一致**。
- P=1：station 38.99→31.76 s，process 33.29→27.90 s，归约 3.84→2.02 s；
  P=8：station 5.25→4.12 s，wall 约 8.5→7.4 s（xmac 2.56、wacc 0.41）。
- 内存峰值从 396 MiB 降到约 90 MiB（不再分配整 subint 的块累加器）。
- 说明：更激进的"pcal 也直累加"版本（process 23.5 s、P=8 wall 6.65 s）
  pcal.bin 与 xp 不一致，已放弃。

## 2026-11-15 正式矩阵：4 站 1.024 s、g=0..3、P=1/2/4/8

条件：镜像 `sha256:71decf5e…`（含 Step 5 的直累加 + pcal 停放）；
`workdir-4st-b1024ms-n3`、batch `00000001`；每组单任务分片；
xp OMP=1 参照；xpp P=1/2/4/8；每档 2 轮；run-id 前缀 `mt-`。
每组 `.part` md5：g0 `56039479…`、g1 `16ea34aa…`、g2 `3b601e13…`、
g3 `3ed2d79d…`，xp 与 xpp 全部一致。

wall（s，两轮均值）：

| g | xp1 | P=1 | P=2 | P=4 | P=8 |
|---|---|---|---|---|---|
| 0 | 49.37 | 40.22 | 23.42 | 12.98 | 7.38 |
| 1 | 50.03 | 39.80 | 22.53 | 12.50 | 7.21 |
| 2 | 47.50 | 39.77 | 22.47 | 12.42 | 7.18 |
| 3 | 49.04 | 40.34 | 23.92 | 13.16 | 7.41 |
| 均值 | 48.99 | 40.03 | 23.09 | 12.77 | 7.30 |

- 相对 xp OMP=1：P=1 1.22×、P=2 2.12×、P=4 3.84×、P=8 **6.72×**。
- P=8 阶段均值：station 4.04、xmac 2.33、wacc 0.39、read 0.21 s。
- 说明：首次启动的矩阵在 g=3 r1 的 P=1 后被手动停止（怀疑镜像未更新，
  实为运行镜像缺 `nm` 导致的误判），续跑补齐剩余 23 个 run；正式结果共
  40 个 run，run-id 无重复。

## 2026-11-15 Step 6：process 三合一融合（试过，已回滚）

把每 band 的 frac 旋转、共轭、自相关合成一遍（新增
`fusedRotConjAc`，`setFusedAc(true)` 只在 xpp 串行路径打开）。`.part` md5
仍为 `56039479…`，但更慢：

| 配置 | process | station |
|---|---|---|
| 原路径（P=1） | 27.90 s | 31.76 s |
| 融合（P=1） | 31.70 s | 35.60 s |
| 原路径（P=8） | — | 4.12 s |
| 融合（P=8） | — | 4.71 s |

融合循环在 `-O2` 库构建下没有拿到与 `genericMul/Conj/AddProduct` 同等的
向量化，标量版本反而慢约 14%。**已回滚**（库与 xpp 均恢复），恢复后
P=8 station 4.16 s、md5 不变。

## 2026-11-15 Step 7：FFTW 直写目标数组（试过，已回滚）

思路：`genFFT_*` 每次 FFT 有一次 in/out 拷贝（约 2M block × 8 band × 1 KB
× 2），改用 FFTW new-array execute 直接算到 `fftoutputs`。

- 先做位级验证：普通 plan 在新分配的数组上 `fftwf_execute_dft_r2c`
  与 plan 数组结果 memcmp=0（含 1 float 偏移的错位数组也一致）；
  但 `FFTW_UNALIGNED` plan 与原 plan 结果不同，故不能用它。
- 实现 `Mode::setDirectFFT(true)`（默认 off，仅 xpp 串行路径），只替换
  RtoC 路径。实测 `.part` md5 仍为 `56039479…`，但**更慢**：
  process P=1 27.90→28.24 s、station 32.09 vs 31.76 s，
  P=8 station 4.19 vs 4.12 s——原地 memcpy 本来就在缓存里，省不掉多少。
- **已回滚**，库与 xpp 恢复。

## 2026-11-15 Step 8：wacc 预计算描述符（采用）

`accumulateWeights` 原实现把 config 查表放在每 block 的内层（96 baselines ×
32 freqs × 10 buffered FFT，每次调用重算），32 线程下也只有 3.4×。
改为一次性构造 (freq, baseline, pol) 描述符表（`WDesc`），预计算 ds/record-band
索引，按描述符并行；每个 `baselineweight[f][0][j][p]` 仍只按 fftsubloop 升序
累加，逐位不变。

| 配置 | wacc 前 | wacc 后 |
|---|---|---|
| P=1 | 1.35 s | 0.22 s |
| P=8 | 0.39 s | 0.16 s |

`.part` md5 仍为 `56039479…`；P=1 wall 40.0→39.2 s。

xmac 访存复用（按共享 band 合并极化积）暂不做：4 站每组只有 24 个任务，
与 P=8 整除；按 2 个极化合并后变 12 个任务，粒度损失约 33%，会抵消约 25%
的访存收益。仅在大站数（8/16 站，任务数 112/480）时才可能有利，待相应数据
再评估。

## 2026-11-15 正式矩阵（含 wacc 优化）

镜像 `sha256:cdccaed4…`；其余条件同上一轮（4 站 1.024 s、g=0..3、
xp OMP=1 + xpp P=1/2/4/8、每档 2 轮）。run-id 前缀 `mt3-`，共 40 个 run；
各组 `.part` md5 与上一轮相同。wall 均值：

| 配置 | wall (s) | 相对 xp1 |
|---|---|---|
| xp OMP=1 | 48.71 | 1.00× |
| xpp P=1 | 38.73 | 1.26× |
| xpp P=2 | 22.15 | 2.20× |
| xpp P=4 | 12.25 | 3.98× |
| xpp P=8 | 7.05 | 6.91× |

阶段耗时（g=0..3、2 轮均值，s）：

| 实现 | P | wall | station | read | xmac | wacc |
|---|---|---|---|---|---|---|
| xp | 1 | 48.71 | 39.74 | 0.29 | 6.54 | 1.50 |
| xpp | 1 | 38.73 | 31.73 | 0.20 | 6.30 | 0.22 |
| xpp | 2 | 22.14 | 16.02 | 0.19 | 5.44 | 0.18 |
| xpp | 4 | 12.25 | 8.03 | 0.20 | 3.53 | 0.18 |
| xpp | 8 | 7.05 | 4.04 | 0.20 | 2.32 | 0.17 |
与上一轮（无 wacc）相比：P=8 7.30→7.05、P=4 12.77→12.25、P=2 23.09→22.15、
P=1 40.03→38.73，wacc 从 0.35–0.43 降到 0.13–0.22。

## 2026-11-16 p419-n0 复测（Hygon 30 核）

环境：`ssh p419-n0`（login04）→ 空闲计算节点 `h04r4n03`（Hygon C86 7185，
30 核 / 123 GiB）；该集群无 docker，用宿主二进制 + `env.sh`
（`LD_LIBRARY_PATH` 含 fftw/GSL/install/lib）。

准备：

- p419 仓库原本没有 `fxcorr-xpp`，已同步
  `applications/fxcorr-xpp`、`libraries/fxcorrcommon/src/{mode.*}`、
  `install-difx`，并在 `build.sh` 的 `--doonly` 里加入 `fxcorr-xpp`；
  构建产出 `~/fxcorr/install/bin/fxcorr-xpp`。
- 数据：`/work2/cstu0036/mydata/fxcorr/workdir-b1024ms`（4 站 × 8 ds、
  4 组、batch 00000001）。建实验 workdir
  `~/p419-wd/workdir-4st-b1024ms`（config/batches/raw 软链，其余新建），
  用 `fxcorr-fp` 并发生成 32 个 `stream.bin`（并发必须用后台作业，
  `xargs` 写法会失败）。
- sanity：xp OMP=1 g0 137.0 s，xpp P=8 g0 18.4 s，`.part` md5 相同
  （`c6ee3ece…`）。

矩阵（g=0..3、xp OMP=1 + xpp P=1/2/4/8、每档 2 轮，共 40 run）：

| 实现 | P | wall | station | read | xmac | wacc | 相对 xp1 |
|---|---|---|---|---|---|---|---|
| xp | 1 | 139.81 | 104.12 | 2.46 | 27.73 | 4.44 | 1.00× |
| xpp | 1 | 119.78 | 91.07 | 0.49 | 26.80 | 0.58 | 1.17× |
| xpp | 2 | 61.59 | 46.05 | 0.29 | 14.59 | 0.32 | 2.27× |
| xpp | 4 | 32.55 | 23.43 | 0.29 | 8.32 | 0.18 | 4.30× |
| xpp | 8 | 18.57 | 12.10 | 0.29 | 5.69 | 0.16 | 7.53× |

- 每组 10 次运行 `.part` md5 完全一致：g0 `c6ee3ece…`、g1 `7872b32c…`、
  g2 `e78e011c…`、g3 `1437332…`。
- 与 difx 相比：p419 单核更慢（xp1 139.8 vs 48.7 s），但 xmac 扩展更好
  （27.7→5.7 s，4.9×；difx 为 6.5→2.3 s，2.8×），P=8 加速比 7.53× 略高于
  difx 的 6.91×。

## 2026-11-19 p419-n1 全 OMP 扫描（补 xp 的 P=2/4/8）

目的：此前 xp 只有 OMP=1 参照，xpp 的优势在 P≥2 时没有同节点对照。本轮
在同一节点把 xp 与 xpp 的 P=1/2/4/8 全部测一遍，两侧统一绑核。

环境：`ssh p419-n1` → `ssh -p 50022 h04r1n07`（Hygon C86 7185，32 核
4 NUMA × 8、`nproc` 30，123 GiB；无 docker，宿主二进制 + `env.sh`）。
与 11-16 的 p419-n0（h04r4n03）同型。

准备（p419 源码/构建补齐）：

- 原树停在 10 月：无 `applications/fxcorr-xpp`，`install-difx` 无
  fp/xp/xpp 注册，`fxcorr-f` 仍在调用旧 API（`enableBlockAccumulators`
  签名变化、`addPcal` → `addPcalBlock`），与新 `fxcorrcommon` 不匹配，
  第一次构建在 fxcorr-f 处失败（退出码 1）。同步
  `applications/fxcorr-{f,x,sim,fp,xp,xpp}`、`libraries/fxcorrcommon`、
  `install-difx`，并把 `build.sh` 的 `--doonly=` 改为只含
  `fxcorrcommon,fxcorr-f,fxcorr-x,fxcorr-sim,fxcorr-fp,fxcorr-xp,fxcorr-xpp`
  后重建（退出码 0；`fxcorr-fp` 12:34、`fxcorr-xp` 12:35、
  `fxcorr-xpp` 12:35）。
- 数据：`/work2/cstu0036/mydata/fxcorr/workdir-b1024ms`（4 站 × 8 ds、
  4 组、batch 00000001）；实验 workdir `~/p419-wd/workdir-4st-b1024ms`
  （config/batches/raw 软链、fengine 空）；`fxcorr-fp` 每 8 个一批、
  后台作业生成 32 个 `stream.bin`。
- 坑：`env.sh` 在 `set -u` 下报 `PKG_CONFIG_PATH: unbound variable`——
  脚本先 `PKG_CONFIG_PATH=${PKG_CONFIG_PATH:-}` 再 source。
- sanity：xp OMP=1 g0 与 xpp P=8 g0，`.part` md5 `c6ee3ece…`（与 n0 相同）。

矩阵（g=0..3、xp/xpp 各 P=1/2/4/8、每档 2 轮，共 64 run；两侧统一
`taskset 0..P-1` + `OMP_PROC_BIND=close OMP_PLACES=cores`——xp 原脚本
不绑核，但 OMP>1 不绑会跨 NUMA 抽签，故本次两侧同口径）：

| 实现 | P | wall | station | read | xmac | wacc | 相对 xp1 |
|---|---|---|---|---|---|---|---|
| xp | 1 | 139.37 | 105.69 | 0.79 | 27.70 | 4.41 | 1.00× |
| xp | 2 | 85.00 | 52.75 | 1.73 | 27.58 | 2.26 | 1.64× |
| xp | 4 | 58.16 | 26.88 | 1.74 | 27.55 | 1.34 | 2.40× |
| xp | 8 | 32.86 | 14.10 | 1.50 | 15.75 | 0.91 | 4.24× |
| xpp | 1 | 122.66 | 93.07 | 1.66 | 26.79 | 0.59 | 1.14× |
| xpp | 2 | 63.97 | 46.80 | 1.71 | 14.56 | 0.32 | 2.18× |
| xpp | 4 | 34.38 | 23.72 | 1.72 | 8.21 | 0.18 | 4.05× |
| xpp | 8 | 20.00 | 12.21 | 1.46 | 5.67 | 0.15 | 6.97× |

- 64 次运行 `.part` md5 全部一致（g0 `c6ee3ece…`、g1 `7872b32c…`、
  g2 `e78e011c…`、g3 `1437332…`），且与 p419-n0 的 11-16 结果逐位相同。
- **xp 的 xmac 不随线程扩展**：27.70/27.58/27.55 s（P=1/2/4），P=8 才
  15.75 s；xp 的 wall 扩展主要来自 station（105.7→14.1，7.5×）。xpp 的
  xmac 近线性（26.8→14.6→8.2→5.7 s）。同 P 的 xpp/xp 比：
  1.14×/1.33×/1.69×/1.64×——xpp 优势随线程数放大。
- 内存：峰值 RSS xp 398 MiB、xpp 234 MiB（−41%）；P=8 的 user 时间
  xp 206.2 s、xpp 131.1 s。
- 与 p419-n0 对比：xp1 139.37 vs 139.81（−0.3%）；xpp P=1/2/4/8
  122.66/63.97/34.38/20.00 vs 119.78/61.59/32.55/18.57（+2.4%/+3.9%/
  +5.6%/+7.7%；P=8 两轮 21.4/19.4 s，在 xmac ±5–10% 的已知单次波动内）。
- 产物：远端 `~/p419-matrix-20261119/matrix.tsv`，已同步
  `results-detail/20261119-p419n1/`；矩阵脚本
  `~/p419-wd/{gen_streams,sanity,matrix_p419v2}.sh`（本地副本
  `fxcorr-scratch/xp-opt/scripts/20261119-p419/`）。

## 2026-12-02 p419 复测（h04r3n05，全 P × `.part`/pcal.bin/PCAL 对拍）

目的：复测 P=1/2/4/8，并把逐字节对拍从 `.part` 扩到 `pcal.bin` 与
PCAL 文本。

环境：`ssh p419-n1` → 计算节点 `h04r3n05`（数组作业 23496704 的预留
节点；30 核、`Cpus_allowed=0-22,24-30`、123 GiB；无 docker，宿主
二进制 + `env.sh`）。二进制 md5：xp `cdc239d0…`、xpp `109bfdfd…`
（11-19 构建）；本轮用 `rsync --checksum` 对比本地 HEAD 的
`applications/fxcorr-xpp` 与 `libraries/fxcorrcommon`，除目录时间戳外
零差异，故不重建。

准备与数据：`~/p419-wd/workdir-4st-b1024ms`（4 站 × 8 ds、4 组、
batch 00000001）；fengine 32 个 `stream.bin` 已在（11-19 生成）。

矩阵：xp 与 xpp 各 P=1/2/4/8 × g=0..3 × 2 轮 = 64 run；两侧统一
`taskset 0..P-1` + `OMP_PROC_BIND=close OMP_PLACES=cores`。脚本
`~/p419-wd/matrix_p419_20261202.sh`（本地副本
`fxcorr-scratch/xp-opt/scripts/20261202-p419/`），产物
`~/p419-matrix-20261202/`，已同步 `results-detail/20261202-p419n1/`。

结果：

- 64 次运行全部 `rc=0`。
- `.part`：每组 16 次运行 md5 唯一，且与 11-19 p419 逐位相同
  （g0 `c6ee3ece…`、g1 `7872b32c…`、g2 `e78e011c…`、g3 `1437332…`）。
- `pcal.bin`：fengine 内 32 个文件，按文件名比较，xp/xpp × 全部 P ×
  两轮 md5 唯一相同；每次运行记录的产物数均为 32。
- PCAL 文本：4 组共 32 个文件，按文件名比较，所有运行 md5 唯一相同；
  每次运行写本组 8 个。
- 性能：xpp P=8 wall 19.31 s（相对 xp1 7.17×）；与 11-19 各档差
  −0.6%～−4.4%；RSS xp 398 MiB、xpp 234 MiB。完整表见
  `results/README.md` 环境四。

## 2026-12-23 24 站 g=0 初步 profile（P=1/4/16）+ tmpfs 容量估算

**性质**：初步测试（非正式、每档 1 轮、临时 run 在
`scratch/results/20261223-p24omp{1,4,16}-g0-xpp/`，不写 `results/`）。

条件：`ssh difx`（gjnode5）；`workdir-24st-b1024ms-n3`，batch `00000001`，
ds 组 0（24 站 × 2 ds = 48 ds，276 baseline × 4 pol = 1104，200 subints、
1.024 s）；镜像 `fxcorr/fxcorr:latest`；`run_xpp.sh -j P -g 0`（绑核 close +
cpuset `0..P-1`/mems 0），`FXCORR_XPP_PROF=1`。

准备：该 workdir 原无 `fengine/`，先用 `fxcorr-fp` 生成 batch `00000001` 全部
192 个 `stream.bin`（24 站 × 8 ds；容器内并发 32，约 3 s，共 24 GB = 每个
133,371,292 B）；`prepare_workdir.sh` 建实验 workdir
`xp-opt/workdir/workdir-24st-b1024ms-n3`。

阶段耗时（s，括号为占 wall；`FXCORR_TIMING_BRIEF`）：

| P | wall | station | read | zero | xmac | wacc | uvshift | addsub |
|---|---|---|---|---|---|---|---|---|
| 1 | 517.24 | 215.64 (41.7%) | 1.73 | 1.92 | 283.27 (54.8%) | 10.69 | 1.66 | 1.21 |
| 4 | 226.36 | 53.94 (23.8%) | 1.74 | 1.88 | 160.12 (70.7%) | 4.82 | 1.53 | 1.19 |
| 16 | 72.73 | 14.86 (20.4%) | 1.78 | 2.31 | 47.46 (65.2%) | 2.55 | 1.31 | 1.32 |

- 加速比（相对 P=1）：station 4.00×、14.5×；xmac 1.77×、5.97×；
  wacc 2.22×、4.19×；总 wall 2.29×、7.11×。user 512 → 745 → 907 s
  （增量来自 xmac 并行争用）。
- station 内部（STPROF，三档 CPU 总和基本不变，≈195 s process）：
  P=1 process 188.43、reduce 12.36、collect 14.18、setup 0.17、tail 0.25；
  P=16 process 194.99、reduce 12.26、collect 18.48、setup 0.20、tail 0.36。
- 与 4 站口径的比例：station 24 站/4 站 = 6.8×（工作量 6×）；xmac = 45×
  （基线数 276/6 = 46×），吻合。**24 站规模下 xmac 成为主导瓶颈**（P=16 占
  65%，16 线程仅 6× 扩展）；station 扩展接近线性（14.5×）；其内部 87% 仍是
  process。
- 产物：`vis-parts/00000001/ds0.part` 10,119,168 B，md5
  `a82f9b8c0ecf3c30640b4ae74150015d`（本轮未跑 xp 参照，未做 md5 对拍）。

### 流水线场景的 tmpfs 占用估算（xpp 输入）

- **xpp 运行期自身不写 tmpfs**：宿主 `/dev/shm`、`/tmp`（tmpfs）每 0.2 s 采样
  峰值均为 **0**；`/run` 恒 36 MB、`/proc/meminfo Shmem` 恒 151 MB（基线）。
- **tmpfs 占用来自 xpp 的输入数据**（fengine 的 `stream.bin`）：单组（48 ds）
  48 × 133,371,292 B = 6,401,822,016 B = **5.96 GiB**；整批 4 组（192 ds）=
  25,607,288,064 B = **23.85 GiB**。
- fengine 内另有 `pcal.bin`（xpp 幂等写回，与输入同目录）：48 × 83,754 B =
  3.83 MiB/组，整批 15.3 MiB。

| 流水线形态 | tmpfs 数据占用 |
|---|---|
| 每 batch 4 条记录（ds 组）逐条处理、每组用完即删 | **5.96 GiB**（1 组） |
| 同上，fp 写下一组与 xpp 读当前组两级流水 | **11.9 GiB**（2 组） |
| 4 条记录并发 / 整批 fengine 常驻 tmpfs | **23.85 GiB**（+ pcal 15.3 MiB） |

- 进程内存另计（占 DRAM、非 tmpfs）：每任务 RSS 1.5 GiB（P=1/4/16 相同），
  4 条记录并发 ≈ 6 GiB。
- 输出 `.part` 写 `vis-parts/`（默认共享盘，不在 tmpfs）：9.65 MiB/组；
  仅当 vis-parts 也挂 tmpfs 时才需另加（4 组 38.6 MiB，可忽略）。
- fp 生成 `stream.bin` 写入 fengine 也是同一体量（生成即占 tmpfs）。

原始脚本/采样：远端 `xp-opt/scratch/24st-prof-20261223/`
（`run_all.sh`、`analyze.py`、`tmpfs-omp*.tsv`、`run-omp*.log`）。

## 2026-12-23 xmac OpenMP 并行实现分析与优化方案（24 站口径）

背景：同一批数据（24 站 g=0，P=1/4/16）的实测 xmac 为 283.27 / 160.12 /
47.46 s（相对 P=1 扩展 1.77× / 5.97×），P=16 时占 wall 65%，已成为主导
瓶颈；station 已近线性（14.5×）。

### 现有并行实现（`applications/fxcorr-xpp/src/xmac.cpp`）

- **任务构造**（`xmacBatchRange`，`:352-426`）：先按 `f`（freq）× `x`
  （xmac stride 段）生成 `fxpasses`（含 `baseoffset`）；非脉冲星分支展开成
  `fxtasks = (fx, baseline j, 极化积 p)`，每个任务拥有 `threadcrosscorrs`
  中独立的累加段（`offset`，长 `xmacstridelength` = 128 `cf32` = 1 KB）。
  24 站 g=0：1 个 pass × 276 基线 × 4 极化积 = **1104 个任务**。
- **并行区**（`:432`）：`#pragma omp parallel for schedule(static)`，连续
  分块；每线程约 69 个任务（P=16）。
- **任务体**（`:435-476`）：`fftloop0..fftloop1` × `fftsubloop`（10 个
  buffered FFT），每块 `vectorConj_cf32(vis2 → 线程私有 conjbuf)` +
  `vectorAddProduct_cf32(vis1, conjbuf → threadcrosscorrs[offset])`，128 通道。
  数据来自 `MemReader::spectra()`（Mode 谱槽）。
- **位一致约束**：每任务累加段独占、块序 `fftloop→fftsubloop` 递增，
  加法顺序与串行一致；因此只在 (baseline, pol) 粒度并行。
- **脉冲星分支**（`:481-606`）：只并行 `fxpasses`（`bins` 为共享 scratch），
  本数据（`PULSAR BINNING: FALSE`）不触发。
- **调用形态**（`main.cpp:2376-2407`）：`.calc` 的 `UVSHIFT INTERVAL (NS):
  2000000000`（2 s）≫ subint 5.12 ms → 每 subint 只调 1 次
  `xmacBatchPeriod(0, 128)`（1280 块）；`accumulateWeights`（`xmac.cpp:664`）
  按 1104 个 `wdescs` 并行，但 `main.cpp:2381-2385` 每 fftloop 调一次
  （每 subint 128 个并行区、全批 25,600 个）；`uvshiftAndAverage`（`:725`）
  `collapse(2)` 遍历 32×276（多数 freq 未 used 空转）；station 阶段
  （`main.cpp:2355`）按 48 个活跃 ds 并行。
- 数据参数：`BW = 32 MHz`、`nchan = 128`、`NSAMP` → `ffttime = 4 µs`、
  `blockspersend = 1280`、`blockns = 4000 ns`、`numBufferedFFTs = 10`、
  `fftloops = 128`、`xmacstridelength = 128`。

### 扩展性瓶颈分析

- 任务数与负载均衡不是问题：1104 个等长任务，static 均分。
- **读放大**：每 subint 的谱实际只有 48 ds × 1.31 MB = 62.9 MB，但 1104 个
  任务各读 2 个 ds 的 1.31 MB = 2.89 GB → 约 **46× 重复读**，多线程争抢
  同一份 L3/内存数据；user 时间随 P 膨胀（512 → 745 → 907 s）与此一致
  （也可能叠加 powersave 降频，待实测频率确认）。
- 每块中间流量：读 vis1 1 KB + 读 vis2 1 KB + 写 conjbuf 1 KB + 读 conjbuf
  1 KB + 读改写 acc 1 KB ≈ 5–6 KB/块；单线程约 7.8 ns/复数元素
  （~20+ 周期），偏高。
- wacc 的 25,600 个小并行区（每次只累加 10 个块），wacc 扩展仅 4.2×；
  uvshift 1.66 → 1.31 s 几乎不随线程扩展（`collapse(2)` 大量空转）。

### 优化方案（按性价比；位一致 = 保持 `.part` 与 xp 逐字节一致）

| # | 改动 | 位一致 | 预期 |
|---|---|---|---|
| 1 | **合并同一 baseline 的 4 个极化积任务**：一个任务读 X1,X2,Y1,Y2 各一次、conj 各一次，算 4 个 offset；任务数 1104→276（P=16 仍 17/线程） | 是（各 acc 加法顺序不变） | 读流量与 conj 减半，xmac 时间大幅下降 |
| 2 | **融合 conj+addProduct 单循环**（`:468`/`:472` 合成一遍，不落 conjbuf） | 是（每元素公式不变） | 省 2 KB/块与一次循环，−10~25% |
| 3 | **任务按共享 ds 重排**（`fxtasks` 按 ds1 分组排序，同线程连续任务复用同一 ds 谱） | 是 | 提高 L1/L2/L3 局部性，改善扩展性 |
| 4 | **wacc 合并并行区**：`accumulateWeights` 一次处理整个 period 的所有 fftloop（每 wd 内 fl→fftsubloop 顺序不变） | 是 | 25,600 个并行区 → 200 个，wacc 2.55 s 可大降 |
| 5 | **通道子段拆分**（128 ch 拆 4×32，任务数 ×4=4416） | 是 | 并行度提升为主，负载更细；收益有限 |
| 6 | **fftloop 维度并行 + 每线程私有累加器 + 归约** | **否**（浮点加法顺序变，破坏 `.part` 逐字节判据） | 并行度 ×128，但需接受位不一致 |
| 7 | **跨 subint 流水**：station(s+1) 与 xmac(s) 重叠（双缓冲） | 是（仅调度） | P=16 的 14.9 + 47.5 s 串行变重叠，wall 理论 ~−20~25%，改动大 |
| 8 | **放宽 P 到 32/48 验证**（单 NUMA node 96 核，任务 1104 足够） | — | 继续降 → 线程不足；持平 → 带宽/缓存墙 |
| 9 | 检查 `genericConj_32fc`/`genericAddProduct_32fc` 的 SSE2 向量化（objdump），必要时 `__restrict`/显式 SIMD | 视实现 | 若仍是标量，收益大 |

最快见效：1 + 2 + 4（均为位一致改动，共同压低每块访存与并行区开销）；
其次 3 与 7；6 是唯一能突破加法顺序约束的路线，但会改变 `.part` md5。

## 2026-12-23 方案 1+2+4 实施与实测（24 站 g=0，P=1/4/16）

按上一节方案实施 1（合并极化积任务）+ 2（融合 conj+addProduct）+ 4（wacc 单
并行区），改动在 `applications/fxcorr-xpp/src/{xmac.h,xmac.cpp,main.cpp}`：

- **方案 1**：非脉冲星任务由 (pass, baseline, pol) 合并为 (pass, baseline)
  （`FXTask` 带 npp/prodstart，`FXProdInfo` 预存每个极化积的
  sp1/nch1/sp2/nch2）；任务数 1104→276，每 band 谱每块只读一次（读放大减半）、
  conj 减半；各累加器的 (fftloop, fftsubloop) 加法序不变。
- **方案 2**：融合 conj+addProduct 单循环（不落 conjbuf）：
  `acc.re += ar*br + ai*bi; acc.im += ai*br - ar*bi;`。与 conj 后乘逐位一致
  （g++ 10 万组随机 128 通道对拍 0 差异），`-O3` 下仍生成 SSE2
  mulps/addps/subps（宿主 g++ 15.2 反汇编确认）。
- **方案 4**：`accumulateWeights(fftloop0, fftloop1, readers)` 一个并行区覆盖
  整个 uvshift 周期（128 次调用→1 次；全批并行区 25,600→200）；局部 `w` 按
  (fftloop, fftsubloop) 升序累加后写回，逐位不变。
- `main.cpp` 的 `xmacPeriod` 同步改为每周期一次 `accumulateWeights(fl0, fl1, …)`。

测试条件：`ssh difx`（gjnode5，loadavg 0.6–1.5）；实验 workdir
`xp-opt/workdir/workdir-24st-b1024ms-n3`，batch `00000001`，ds 组 0；镜像
`fxcorr/fxcorr:latest`（`sha256:cdccaed4…`）；新二进制为宿主构建
（`-b /home/scalebox/fxcorr/applications/fxcorr-xpp/src`，g++ 15.2，
`-g -O2 -fopenmp`）；`run_xpp.sh -j P -g 0 -b …`，`FXCORR_XPP_PROF=1`，绑核
close + cpuset 0..P-1/mems 0。scratch run-id：`p24opt-omp{1,4,16}`；
`p24base-omp16` 为同日旧镜像复测对照。

正确性：P=1/4/16 的 `.part` md5 均为
`a82f9b8c0ecf3c30640b4ae74150015d`（10,119,168 B），与优化前锚点逐字节一致。

wall（s）：

| P | 优化前 | 优化后 | 变化 | 优化后 user |
|---|---|---|---|---|
| 1 | 517.24 | 471.83 | −8.8% | 466.90 |
| 4 | 226.36 | 125.24 | −44.7% | 478.15 |
| 16 | 72.73（同日复测 72.41） | 42.20 | −41.7% | 577.43 |

阶段（s，优化后；括号内为优化前；P=1/4 前值来自 12-23 初步 profile，无
cbw/auto；P=16 前值为同日旧镜像复测）：

| P | station | read | zero | xmac | wacc | uvshift | cbw | auto | addsub |
|---|---|---|---|---|---|---|---|---|---|
| 1 | 215.30 (215.64) | 1.72 (1.73) | 1.88 (1.92) | 247.52 (283.27) | 1.55 (10.69) | 1.57 (1.66) | 0.14 (—) | 0.05 (—) | 1.19 (1.21) |
| 4 | 54.14 (53.94) | 1.75 (1.74) | 1.86 (1.88) | 63.70 (160.12) | 0.41 (4.82) | 1.18 (1.53) | 0.12 (—) | 0.05 (—) | 1.12 (1.19) |
| 16 | 14.93 (14.82) | 1.75 (1.77) | 2.33 (2.29) | 19.99 (47.05) | 0.12 (2.60) | 0.84 (1.40) | 0.11 (0.15) | 0.05 (0.05) | 1.14 (1.34) |

- xmac 扩展比 P=1→16：6.0× → **12.4×**（247.52/19.99）；wacc −85%～−95%；
  P=16 user 903.4→577.4 s（访存争用减少）。station/read/zero/addsub 不变。
- 旧镜像同日 P=16 复测 72.41 s（12-23 首测 72.73 s），排除机器负载漂移。
- 未做：方案 3（任务重排）、5（通道拆分）、6（破位一致）、8（高 P）；4 站多
  pass 配置与全量 SWIN 模式未在本轮复测。

## 2026-12-24 方案 8：24 站高 P 扫描（P=32/48/96）

目的：放宽 P 到 32/48/96，判断 xmac 在 16 核后是否继续扩展、是否已撞带宽/
缓存墙。条件：24 站 g=0，batch `00000001`，优化版二进制（同 12-23）；
`run_xpp.sh -j P -g 0 -b /home/scalebox/fxcorr/applications/fxcorr-xpp/src`，
`FXCORR_XPP_PROF=1`，绑核 close + cpuset 0..P-1/mems 0（P≤96 全在 node0）；
scratch run-id `p24opt-omp{32,48,96}`（`scratch/results/20261224-*`）。

正确性：`.part` md5 均为 `a82f9b8c0ecf3c30640b4ae74150015d`（10,119,168 B）。

| P | wall | user | station | read | zero | xmac | wacc | uvshift | addsub |
|---|---|---|---|---|---|---|---|---|---|
| 16（12-23） | 42.20 | 577 | 14.93 | 1.75 | 2.33 | 19.99 | 0.122 | 0.84 | 1.14 |
| 32 | 29.26 | 646 | 10.26 | 1.75 | 2.33 | 11.83 | 0.060 | 0.79 | 1.15 |
| 48 | 20.10 | 672 | 4.99 | 1.77 | 2.21 | 8.09 | 0.044 | 0.75 | 1.15 |
| 96 | 17.59 | 900 | 5.30 | 1.77 | 2.25 | 5.26 | 0.030 | 0.74 | 1.16 |

- xmac：19.99 → 11.83 → 8.09 → 5.26；P=96 相对 P=1（247.5）为 47×，效率
  49%（P=16 时 77%）——效率减半、user 577→900 s（访存争用），但未到平台。
- station 在 P=48 封顶：g=0 组只有 48 个 ds 任务（24 站 × 2 ds），P=48 恰好
  一线程一个（4.99 s）；P=32 因 48÷32 不整除、部分线程拿 2 个任务（10.26 s）；
  P=96 无收益（5.30 s）。4/8 站组内只有 8/16 个 ds 任务，station 上限更早。
- P=96 的 wall 构成：station 5.3 + xmac 5.3 + 固定项（read 1.77、zero 2.25、
  addsub 1.16、uvshift 0.74、cbw/auto 0.16，合计 ≈6.1）三足鼎立。
- 结论：24 站靠加核换 wall 仍可行（42.2→20.1→17.6），边际递减；P>48 再要降
  需压 CPU 总时间（方案 3 局部性）或动 station process。

## 2026-12-24 多站规模 × 核数：优化前后对比（4/8/24 站，g=0，P=1/4/16）

目的：把方案 1+2+4 的 24 站验证扩到 4/8 站，看优化在不同站数上的收益与并行
天花板。条件：优化前 = 镜像内 `fxcorr-xpp`（不加 `-b`）；优化后 = 宿主构建
`-b /home/scalebox/fxcorr/applications/fxcorr-xpp/src`（方案 1+2+4）；
`-g 0`、batch `00000001`、绑核 close + cpuset auto、`FXCORR_XPP_PROF=1`。
scratch run-id：`20261224-p{4,8}st-{base,opt}-omp{1,4,16}-g0-xpp`；
`20261223-p24omp{1,4,16}-g0-xpp` / `20261223-p24opt-omp{1,4,16}-g0-xpp`。
8 站 xp-opt workdir 用 `prepare_workdir.sh` 新建（此前只有 2/4/24 站）。

正确性：4 站 md5 `56039479bdd341ef3072118c82019748`（281,088 B，6 run 全同）；
8 站 `7f2d63741466f3c0a98b4236272aa45f`（1,124,352 B，6 run 全同）；
24 站 `a82f9b8c0ecf3c30640b4ae74150015d`（10,119,168 B）。

wall（s，前 → 后，提速）：

| 站数 | P=1 | P=4 | P=16 |
|---|---|---|---|
| 4 | 38.72 → 37.67 (1.03×) | 12.54 → 10.25 (1.22×) | 6.52 → 5.76 (1.13×) |
| 8 | 98.99 → 92.77 (1.07×) | 36.52 → 24.21 (1.51×) | 11.00 → 8.10 (1.36×) |
| 24 | 517.24 → 471.83 (1.10×) | 226.36 → 125.24 (1.81×) | 72.73 → 42.20 (1.72×) |

xmac 阶段（s，前 → 后）：

| 站数 | P=1 | P=4 | P=16 |
|---|---|---|---|
| 4 | 6.25 → 5.45 | 3.96 → 1.75 | 1.60 → 0.96 |
| 8 | 27.95 → 24.03 | 16.71 → 6.39 | 5.34 → 2.75 |
| 24 | 283.27 → 247.52 | 160.12 → 63.70 | 47.46 → 19.99 |

wacc 阶段（s，前 → 后）：4 站 0.218→0.031 / 0.155→0.014 / 0.201→0.009；
8 站 1.015→0.138 / 0.349→0.048 / 0.208→0.017；
24 站 10.692→1.552 / 4.818→0.412 / 2.550→0.122。station 阶段不变（24 站
P=1 215.64→215.30）；内存 ≈ 60 MiB/站（4/8/24 站 240/483/1536 MiB）。

并行度天花板（`-g 0` 单组，组内 2 ds/站）：station 任务数 = 2N（4/8/24 站 =
8/16/48），在 P=2N 饱和（4 站 P=16 4.29 s ≈ 单 ds 时间；8 站 4.35 s；24 站
P=48 4.99 s）；xmac 任务数 = 基线数 N(N−1)/2（6/28/276），站数大时 xmac 决定
高 P 收益。P=1 提速小（3–10%），P≥4 提速 1.2–1.8×，站数越大越明显。

## 2026-12-24 方案 3 实施（负结果）与并行数值精度对拍

**方案 3（xmac 任务按共享 ds 重排）**：`xmac.cpp` 的 `FXTask` 加 `ds1/ds2`，
构造后用 `stable_sort` 按 `(fx, ds1, ds2, j)` 生成 `fxtaskorder`，并行循环按
`fxtasks[fxtaskorder[t]]` 取任务（位一致，不影响任何累加器）。24 站实测
（2 轮）：P=16 45.02 / 42.77（原 42.20；xmac 21.38/20.65 vs 19.99）、
P=32 29.14（原 29.26）、P=48 19.93 / 19.41（原 20.10；xmac 7.78/7.74 vs
8.09）；8 站 P=16 8.25（原 8.10）。全部在 ±5–10% 噪声内，**无收益**。
原因：`.input` 的 BASELINE TABLE 本来就按 (D/STREAM A, D/STREAM B) 升序
（0,0,1,1,2,2,…）→ 排序是恒等重排，ds1 局部性原本已有；高 P 效率下降是
带宽争用而非任务顺序。负结果结案，**代码已回滚**（2026-12-24，回滚后重编
4 站 P=16 5.81 s、md5 `56039479…` 复核）。

**数值精度对拍（与 P=1 对照）**：4 站 g=0 重跑 P=1（37.67 s）/4（10.18）/
16（5.89），8 站 P=1（92.39）/16（8.07），保存 `.part` 用 `cmp_swin.py` 对拍：
- 4 站 256/256 记录 match（P=1 vs 4、P=1 vs 16），三份逐字节相同
  （281,088 B），md5 `56039479…`（= xp OMP=1 锚点）；
- 8 站 1024/1024 记录 match（P=1 vs 16），逐字节相同（1,124,352 B），
  md5 `7f2d6374…`；24 站 md5 全 P 相同（见上节）。
结论：max |Δ| = 0（可见度实/虚部、weight、UVW 全位相同）——并行执行不改变
数值精度。未覆盖：全量模式（写 SWIN）未用新二进制做数值对拍。

## 2026-12-24 方法论：xp-opt 单任务优化小结

1. **口径先行**：单任务 = (batch, ds 组) 一个 xpp 进程；指标 = 单任务 wall
   相对 `fxcorr-xp OMP=1`（同组）的加速比；硬约束 = `.part` md5 与 xp 逐字节
   一致；固定绑核（close + cpuset 单 NUMA）；xmac 单轮波动 ±5–10%，比较用
   2 轮均值。
2. **先 profile 后动手**：读阶段计时（station/read/zero/xmac/wacc/uvshift/
   cbw/auto/addsub）找最大头；算每阶段任务数上限与理论扩展，对照实测找差距
   （24 站 xmac 16 核仅 6× → 读放大 46× 与 25,600 个小并行区）。
3. **按（位一致、改动大小、预期收益）排方案**：先做位一致的（方案 1+2+4）；
   破位一致的（方案 6）不做；试过回滚的（AVX2、process 融合、FFTW 直写、
   band 并行）留档；动手前先把方案写进 log，预期与实测可对账。
4. **验证闭环**：改 → 编（测试机宿主构建）→ md5 锚点对拍 → 同条件 A/B 计时
   → 阶段差入账 → 写 log（负结果也入账）。
5. **规模/核数网格外推**：换站数（4/8/24）与 P（1→96）扫，找并行天花板
   （station = 2N、xmac = 基线数）与性价比拐点（P≈2N）；无代码的方案（方案 8）
   先把边界量出来再决定往哪投。
6. **边界清楚**：多进程/调度归计算框架；单进程 P 的性价比点 ≈ 2N，站数小时
   增并行单元（全量模式/多任务）比加核有用；精度判据优先于速度。

## 2026-12-25 方案 5（通道子段拆分）实施（负结果，已回滚）

**实现**：`xmac.cpp` 的 `FXTask` 加 `chstart/chlen`，每 (pass, baseline) 把
xmac stride 拆成 4 段通道（128→4×32，任务数 276→1104），并行循环用段偏移与
`chlen`。位一致通过（`.part` md5：4 站 `56039479…`、8 站 `7f2d6374…`、
24 站 `a82f9b8c…`）。

**实测（wall / xmac，s；方案 5 前 = 12-24 优化版）**

| 配置 | wall 前 → 后 | xmac 前 → 后 |
|---|---|---|
| 4 站 P=16 | 5.76 → 5.88 | 0.96 → 1.40 |
| 8 站 P=16 | 8.10 → 11.48 | 2.75 → 5.90 |
| 24 站 P=16 | 42.20 → 69.25 | 19.99 → 47.03 |
| 24 站 P=32 | 29.26 → 45.17 | 11.83 → 28.05 |
| 24 站 P=48 | 20.10 → 31.06 | 8.09 → 19.41 |
| 24 站 P=96 | 17.59 → 24.75 | 5.26 → 12.35 |

xmac 普遍慢 2–2.4×。原因：128 通道连续读拆成每块只读 256 B 切片（跨 1 KB
步长跳跃、硬件预取失效），循环/指针开销 ×4、任务调度开销放大，抵消并行度
收益。**负结果，代码已回滚**（2026-12-25；回滚后重编 4 站 P=16 5.98 s、
md5 `56039479…` 复核）。

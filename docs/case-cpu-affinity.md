# Case: CPU affinity ignored by the default thread count

Upstream issue: [ggml-org/llama.cpp#17611](https://github.com/ggml-org/llama.cpp/issues/17611)
Patch under test: [`patches/cpu-affinity.patch`](../patches/cpu-affinity.patch)

## Claim

`common_cpu_get_num_math()` only consults the process CPU affinity mask on hybrid CPUs.
Everywhere else on x86-64 Linux it returns `common_cpu_get_num_physical_cores()`, which
walks `/sys/devices/system/cpu/cpu*/topology/thread_siblings` for the **whole machine**.

So process-level CPU restrictions — `taskset`, `numactl --cpunodebind`, container CPU
quotas — do not affect the default thread count.

## Measurement

Runner: `ubuntu-latest`, AMD EPYC 7763, 4 logical CPUs, 2 physical cores.

Everything below is `llama-bench --help`, looking at the printed default:

| affinity mask | CPUs allowed (`nproc`) | before | after |
| ------------- | ---------------------: | -----: | ----: |
| none          |                      4 |      2 |     2 |
| `taskset -c 0-3` |                   4 |      2 |     2 |
| `taskset -c 0,1` |                   2 |      2 |     2 |
| `taskset -c 0`   |                   **1** |  **2** | **1** |

The last row is the defect: with one CPU available the tool still sizes its pool to 2.
After the patch it follows the mask.

The first three rows are unchanged, which matters — a fix that also moved the common case
would be a regression, not a fix.

## cpuset, not just taskset

`taskset` narrows the affinity mask directly. A cpuset cgroup does it too, and the patch
should follow both. On the same runner:

```sh
sudo systemd-run --scope --quiet -p AllowedCPUs=0 -- ./build/bin/llama-bench --help
```

gives `default: 2` before the patch and `default: 1` after it. A cgroup v2 bandwidth quota
(`cpu.max`) does not narrow the mask, so it is out of scope; only `cpuset` is covered.

## Reproduce

```
# locally, on Linux
git clone --depth 1 https://github.com/ggml-org/llama.cpp.git
cd llama.cpp
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DLLAMA_CURL=OFF -DGGML_CUDA=OFF
cmake --build build --target llama-bench -j

taskset -c 0 ./build/bin/llama-bench --help | grep -- "-t, --threads"   # before
git apply /path/to/cpu-affinity.patch
cmake --build build --target llama-bench -j
taskset -c 0 ./build/bin/llama-bench --help | grep -- "-t, --threads"   # after
```

## Notes

- The Windows half of the patch (`GetProcessAffinityMask`) exists because MSVC builds use
  `GetLogicalProcessorInformationEx()`, which also ignores affinity. MinGW builds fall
  through to `std::thread::hardware_concurrency()`, which already respects it, so the
  clamp is a no-op there.
- This measurement says nothing about performance. It only establishes that the default
  thread count now matches what the process is allowed to use.

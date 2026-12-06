# llama-ci-probe

A build-and-measure harness for [llama.cpp](https://github.com/ggml-org/llama.cpp) patches.

It answers one question as cheaply as possible: **does this patch actually change the
behaviour, and by how much?**

You write a patch, push it, and get a before/after table back from a clean `ubuntu-latest`
runner — no local toolchain, no VM, no cloud account. Useful when the machine you develop
on is not the platform the bug lives on.

## How it works

The workflow does the same thing every time:

```
checkout the repo (to get the patch)
  -> clone upstream llama.cpp into /tmp
  -> build the target tool            (BEFORE)
  -> run the measurement command      (BEFORE)
  -> git apply the patch
  -> rebuild                          (AFTER)
  -> run the same measurement         (AFTER)
```

Both halves run on the same machine in the same job, so the two numbers are comparable.

## Usage

1. Drop a patch into `patches/`. It must apply with `git apply --3way` against current
   upstream `master`.
2. Edit `.github/workflows/probe.yml`:
   - `TARGET` — the cmake target to build (e.g. `llama-bench`)
   - `MEASURE` — a shell snippet that prints what you want to compare
3. Push. The workflow triggers on changes under `patches/`.

## Case studies

| Patch | Upstream issue | Result |
| --- | --- | --- |
| [`cpu-affinity.patch`](patches/cpu-affinity.patch) | [#17611](https://github.com/ggml-org/llama.cpp/issues/17611) | [before/after →](docs/case-cpu-affinity.md) |
| n/a (docs) | - | [PR #33864](https://github.com/ggml-org/llama.cpp/pull/33864) |

## Notes and limits

- Free tier runners are 4 vCPU / 16 GB. Fine for building llama.cpp CPU backend; useless
  for anything that needs a GPU.
- A job dies after 6 hours. A clean build of `llama-bench` takes ~3.5 minutes here.
- Runners are ephemeral: nothing survives between runs. That is the point.
- This repo is a workbench, not a product. It exists so that patches can be justified with
  numbers instead of assertions.

## License

MIT

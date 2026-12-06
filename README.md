# llama-ci-probe

Your workstation is Windows, the bug is on Linux.

This repo lets you verify a llama.cpp patch on a clean `ubuntu-latest` runner without
installing a toolchain, renting a VM, or opening a cloud account. You push a patch, you get
a before/after table back.

## How it works

Every run does the same six things, in one job on one machine:

```
checkout this repo            (to get the patch)
clone upstream llama.cpp      into /tmp
build the target tool         BEFORE
run the measurement command   BEFORE
git apply the patch
rebuild                       AFTER
run the same measurement      AFTER
```

Because both halves run in the same job, the two numbers are comparable. Runners are
ephemeral, so nothing leaks between runs.

## Usage

1. Put a patch in `patches/`. It must apply with `git apply --3way` against current
   upstream `master`.
2. Edit the `env:` block in `.github/workflows/probe.yml`:

   | variable  | meaning                                     |
   | --------- | ------------------------------------------- |
   | `TARGET`  | cmake target to build, e.g. `llama-bench`   |
   | `MEASURE` | shell snippet, run before and after         |
   | `PATCH`   | path to the patch, relative to repo root    |

3. Push. Each workflow watches its own patch file, so changing
   `patches/cpu-affinity.patch` does not start the `cpumask` job and the other way round.

## What the bundled case shows

`patches/cpu-affinity.patch` makes the default thread count follow the process CPU
affinity. Measured on an `ubuntu-latest` runner with 4 vCPU and 2 physical cores:

| restriction | CPUs allowed | before | after |
| --- | ---: | ---: | ---: |
| none | 4 | 2 | 2 |
| `taskset -c 0-3` | 4 | 2 | 2 |
| `taskset -c 0,1` | 2 | 2 | 2 |
| `taskset -c 0` | 1 | 2 | **1** |
| cpuset `AllowedCPUs=0` | 1 | 2 | **1** |

Only the single-CPU rows move, which is the point: a fix that also changed the other rows
would be a regression.

## What a run looks like

From the `cpu-params` job on a stock `ubuntu-latest` runner, after the patch is applied:

```
$ llama-bench -m tiny.gguf -p 8 -n 8 -o json
    "n_threads": 2,                     # the runner has 2 physical cores

$ llama-bench -m tiny.gguf -p 8 -n 8 -o json -C 0x1
llama-bench: cpu-mask allows 1 CPUs, using 1 threads instead of the default 2
    "n_threads": 1,                     # the mask sizes the default

$ llama-bench -m tiny.gguf -p 8 -n 8 -o json -t 2 -C 0x1
    "n_threads": 2,                     # an explicit count is left alone
```

The last line is the subtle one. `2` is also this runner's default, so a check that
compares the requested count against the default cannot tell `-t 2` from no `-t` at all,
and would silently rewrite it to `1`.

## Case studies

| Patch | Upstream | Result |
| --- | --- | --- |
| [`cpu-affinity.patch`](patches/cpu-affinity.patch) | [#17611](https://github.com/ggml-org/llama.cpp/issues/17611) | [before/after](docs/case-cpu-affinity.md), PR [#33866](https://github.com/ggml-org/llama.cpp/pull/33866), [android guard](docs/case-android-guard.md) |

Related reading:

- [building llama.cpp on Windows with MinGW](docs/mingw-build-notes.md)
- [notes for a first contribution to llama.cpp](docs/contributing-notes.md), the rules the automated checker enforces and the timings to expect

## Workflows

| file | what it does |
| --- | --- |
| [`probe.yml`](.github/workflows/probe.yml) | build before, measure, apply patch, rebuild, measure |
| [`android-cross.yml`](.github/workflows/android-cross.yml) | cross-compile for `arm64-v8a` with the patch applied |

## Limits

Free runners are 4 vCPU / 16 GB. That is enough for the CPU backend and useless for
anything that needs a GPU. A job is killed after 6 hours; a clean `llama-bench` build takes
about 3.5 minutes here.

This is a workbench, not a product. It exists so that a patch can be justified with numbers
instead of adjectives.

## License

MIT

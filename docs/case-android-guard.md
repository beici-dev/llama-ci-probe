# Case: a platform guard that only breaks on Android

This one is not about a bug in llama.cpp. It is about a patch that is correct on the
platform it was written for and wrong on one it was not.

## The setup

The patch adds a clamp to the default thread count. On Linux it reads the process affinity
mask, on Windows it reads the process affinity mask, and the first version looked like
this:

```cpp
#if defined(__linux__)
    cpu_set_t affinity;
    if (!pthread_getaffinity_np(pthread_self(), sizeof(affinity), &affinity)) {
        ...
    }
#endif
```

Linux builds. Windows builds. macOS builds. Android does not.

## Why

Android defines `__linux__`. bionic, its C library, does not provide
`pthread_getaffinity_np`. So the guard selects a branch that calls a function that does not
exist, and the compiler stops.

The neighbour code in the same file already had the right shape:

```cpp
#if defined(__x86_64__) && defined(__linux__) && !defined(__ANDROID__)
```

The first version copied half of it.

## How it is checked now

Reasoning about a platform you cannot build for is not a check. The
[`android-cross`](../.github/workflows/android-cross.yml) workflow cross-compiles the tree
with the patch applied and then asks the binary:

```
ndk 27.2.12479018, abi arm64-v8a, platform android-28

cmake --build build-android --target llama-bench      # completes
nm build-android/bin/llama-bench | grep pthread_getaffinity_np   # no match
```

A successful compile is the first half. The `nm` check is the second half: the binary must
not reference the symbol at all, which is what proves the guard actually removed the call
instead of some other header transitively declaring it.

## Reproduce locally

```sh
NDK=$ANDROID_HOME/ndk/27.2.12479018
cmake -S . -B build-android -G Ninja \
  -DCMAKE_TOOLCHAIN_FILE=$NDK/build/cmake/android.toolchain.cmake \
  -DANDROID_ABI=arm64-v8a -DANDROID_PLATFORM=android-28 \
  -DCMAKE_BUILD_TYPE=Release -DGGML_OPENMP=OFF -DLLAMA_CURL=OFF -DGGML_NATIVE=OFF
cmake --build build-android --target llama-bench -j
```

Drop the `!defined(__ANDROID__)` and the same command fails, which is the cheapest way to
confirm the guard is load-bearing.

## What to take from it

A platform guard is only as good as the platform you actually build for. If a project
supports N platforms and you can build on N-1 of them, the missing one is where the guard
is wrong, and it is usually the one that also defines the macro you tested.

The fix cost two words. Finding it required a review with no investment in the patch, which
is the part that is hard to arrange.

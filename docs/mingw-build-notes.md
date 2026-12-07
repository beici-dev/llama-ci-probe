# Building llama.cpp on Windows with MinGW-w64

Notes from a working build on Windows 11 x64. Toolchain: GCC 16.2.0 (MinGW-w64 UCRT,
posix-seh), binutils 2.47, CMake 4.5.1, Ninja.

Current upstream docs cover MSVC and clang. This is what the GNU ABI path needs.

## 1. `_WIN32_WINNT` must be set explicitly

`vendor/cpp-httplib` calls `CreateFile2`, which MinGW only declares for
`_WIN32_WINNT >= 0x0602`. Without the define, the build stops at:

```
httplib.cpp:1743:9: error: '::CreateFile2' has not been declared; did you mean 'CreateFileW'?
```

```
cmake -S . -B build -G Ninja ^
  -DCMAKE_BUILD_TYPE=Release ^
  -DCMAKE_C_COMPILER=gcc -DCMAKE_CXX_COMPILER=g++ ^
  -DCMAKE_C_FLAGS="-D_WIN32_WINNT=0x0A00" ^
  -DCMAKE_CXX_FLAGS="-D_WIN32_WINNT=0x0A00" ^
  -DGGML_CUDA=OFF -DLLAMA_CURL=OFF
cmake --build build --target llama-cli -j 12
```

## 2. The manifest warning is not a failure

Every executable link prints:

```
ld.exe: .rsrc merge failure: multiple non-default manifests
```

`cmake/win-app.cmake` embeds `common/win-app.manifest` through a generated `.rc`, and the
MinGW runtime ships a default manifest too, so `ld` cannot merge the two. The custom
manifest still ends up in the binary. It shows up as UTF-8 text in the `.rsrc` section:

```
windowsSettings  @ 16526155
activeCodePage   @ 16526180
longPathAware    @ 16526288
asmv3            @ 16526583
```

Confirm for yourself before trusting the warning either way:

```powershell
$bytes = [IO.File]::ReadAllBytes("build/bin/llama-cli.exe")
[Text.Encoding]::UTF8.GetString($bytes).Contains("longPathAware")   # True
```

Do not search for the manifest as UTF-16; resources are stored as UTF-8 here, and a UTF-16
search returns nothing even when the manifest is present.

## 3. What "works" means

`llama-cli.exe`, 21.15 MB, loads a Qwen3-VL-2B Q4_K_M GGUF and generates text on the CPU
path. The exact rate depends on the machine, so it is not quoted here; what matters is that
it produces tokens at all.

A build that links is not a build that runs. Always generate a few tokens before declaring
success.

# whisper.cpp ARM64 NEON Builds for Windows on ARM

Pre-built [whisper.cpp](https://github.com/ggml-org/whisper.cpp) binaries with native ARM64 NEON optimizations for Windows on ARM (Snapdragon X, X Elite, X Plus, Microsoft SQ series).

## Why This Exists

The official whisper.cpp releases only ship x64 Windows binaries. On ARM64 Windows devices, those run under x86-64 emulation at roughly 2-4x slower than native. These builds compile whisper.cpp natively for ARM64 with NEON, dot product, and i8mm instructions enabled -- delivering the full performance your hardware is capable of.

## Optimizations Enabled

| Feature | Status | Description |
|---------|--------|-------------|
| NEON | Enabled | ARM SIMD instructions for parallel computation |
| ARM_FMA | Enabled | Fused multiply-accumulate operations |
| DOTPROD | Enabled | Dot product instructions (ARMv8.2+) |
| MATMUL_INT8 | Enabled | Integer matrix multiplication (ARMv8.6+) |
| Flash Attention | Enabled | Memory-efficient attention computation |
| SVE | Disabled | Not yet supported on Windows ARM64 |

## Benchmark Results

**Device:** Snapdragon X Elite X1E80100 @ 3.40 GHz (12 cores)
**Model:** ggml-base.en (147 MB)
**OS:** Windows 11 ARM64

| Metric | Time | Notes |
|--------|------|-------|
| Model load | 168 ms | Cold load from SSD |
| Encode (30s chunk) | 935 ms | Single encoder pass |
| Decode per token | 3.62 ms | Greedy decoding |
| Batch decode per run | 2.03 ms | Batched token generation |
| Prompt processing | 1.10 ms/run | KV cache population |
| **1 second of audio** | **~1.2 seconds** | End-to-end with base model |

With the `tiny` or `tiny.en` model, real-time transcription is achievable on Snapdragon X hardware.

## Quick Start

### 1. Download a model

```bash
# Download the base English model (147 MB)
curl -L -o ggml-base.en.bin https://huggingface.co/ggerganov/whisper.cpp/resolve/main/ggml-base.en.bin

# Or the tiny English model (77 MB, faster)
curl -L -o ggml-tiny.en.bin https://huggingface.co/ggerganov/whisper.cpp/resolve/main/ggml-tiny.en.bin
```

### 2. Run transcription

```bash
whisper-cli.exe -m ggml-base.en.bin -f audio.wav
```

### 3. Run as a server

```bash
whisper-server.exe -m ggml-base.en.bin --host 127.0.0.1 --port 8080
```

Then POST audio to `http://127.0.0.1:8080/inference`.

## Included Binaries

| Binary | Size | Purpose |
|--------|------|---------|
| `whisper-cli.exe` | 451 KB | Command-line transcription tool |
| `whisper-server.exe` | 785 KB | HTTP server for transcription API |
| `whisper-quantize.exe` | 98 KB | Model quantization tool |
| `whisper-bench.exe` | 18 KB | Performance benchmarking |
| `whisper-vad-speech-segments.exe` | 336 KB | Voice activity detection |

All binaries are statically linked -- no runtime dependencies required.

## Build From Source

If you want to build yourself:

```bash
git clone --depth 1 https://github.com/ggml-org/whisper.cpp.git
cd whisper.cpp

cmake -B build -G Ninja \
  -DCMAKE_C_COMPILER=clang-cl \
  -DCMAKE_CXX_COMPILER=clang-cl \
  -DCMAKE_BUILD_TYPE=Release \
  -DGGML_NATIVE=ON \
  -DGGML_SVE=OFF \
  -DWHISPER_BUILD_TESTS=OFF \
  -DWHISPER_BUILD_EXAMPLES=ON

cmake --build build --config Release
```

**Requirements:**
- [LLVM/Clang](https://releases.llvm.org/) (clang-cl) -- MSVC has a known bug with ARM64 NEON intrinsics ([llama.cpp #8446](https://github.com/ggml-org/llama.cpp/issues/8446))
- [CMake](https://cmake.org/) 3.20+
- [Ninja](https://ninja-build.org/)

**Why clang-cl instead of MSVC?** MSVC fails to compile `ggml-aarch64.c` on Windows ARM64 due to a bug in NEON intrinsic handling. clang-cl compiles cleanly with full NEON optimization.

## MCP Server Integration

If you use [Claude Desktop](https://claude.ai/download) or [Claude Code](https://docs.anthropic.com/en/docs/claude-code), you can integrate whisper as a speech-to-text backend for MCP voice servers:

```json
{
  "mcpServers": {
    "voice": {
      "command": "your-voice-server.exe",
      "env": {
        "WHISPER_MODEL": "C:/path/to/ggml-base.en.bin"
      }
    }
  }
}
```

## Supported Hardware

Tested and confirmed working:
- Snapdragon X Elite (X1E80100)

Should work on any Windows ARM64 device:
- Snapdragon X Plus
- Snapdragon 8cx Gen 3
- Microsoft SQ1, SQ2, SQ3
- Ampere Altra (Windows Server)

## Upstream

Built from [ggml-org/whisper.cpp](https://github.com/ggml-org/whisper.cpp) (commit 95ea8f9). All credit to Georgi Gerganov and the whisper.cpp contributors.

## License

whisper.cpp is MIT licensed. These builds are provided as-is under the same license. See [LICENSE](LICENSE).

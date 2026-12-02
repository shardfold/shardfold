# ShardFold

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/shardfold/shardfold/blob/main/examples/shardfold_v123_demo.ipynb)

ShardFold is a lossless compression tool for AI model weights. This repository distributes CPU evaluation packages for the ShardFold command-line tool and Python SDK.

| Version | CPU evaluation packages |
| --- | --- |
| [v1.2.3](https://github.com/shardfold/shardfold/releases/tag/v1.2.3) | Linux x86-64 |
| [v1.2.2](https://github.com/shardfold/shardfold/releases/tag/v1.2.2) | Linux x86-64, Windows x86-64, macOS ARM64 |
| [v1.2.1](https://github.com/shardfold/shardfold/releases/tag/v1.2.1) | Linux x86-64, Windows x86-64, macOS ARM64 |

Compare the package SHA-256 with `SHA256SUMS.txt` from the same release. Use `sha256sum <file>` on Linux, `shasum -a 256 <file>` on macOS, or `Get-FileHash -Algorithm SHA256 <file>` in PowerShell.

See [LICENSE-EVAL.txt](LICENSE-EVAL.txt) for the evaluation terms. Visit [shardfold.com](https://shardfold.com) for documentation or use the [benchmark reproduction kit](https://github.com/shardfold/shardfold-benchmarks) to reproduce published results.

## v1.2.3 Benchmark Summary

| Model | Size reduction | RAM decode (GB/s) | File-to-file decode (MB/s) | SHA-256 |
| --- | ---: | ---: | ---: | --- |
| SmolLM2-135M (BF16) | 33.54% | 7.82 | 1133.65 | PASS |
| Qwen2.5-0.5B (BF16) | 33.59% | 6.72 | 805.50 | PASS |
| Qwen3-0.6B (FP8) | 25.75% | 7.91 | 772.08 | PASS |

[Full in-memory tables](https://github.com/shardfold/shardfold-benchmarks#in-memory-decompression-cold-start--model-loading) Â· [Full file-to-file tables](https://github.com/shardfold/shardfold-benchmarks#v123-cli-on-disk-file-to-file)

## Usage & Examples

Explore the [examples/ directory](examples/) or open the v1.2.3 demo using the Colab link above.

## Quick Start (~50 s cold / ~21 s warm)

Start Docker in Linux container mode. These are approximate smoke-test times with the image ready. The first run downloads the 257 MiB SmolLM2-135M checkpoint and runs one SHA-256-verified decode per codec route. Image pulls, local builds and slower connections can take longer. After cloning the kit, run the Quick Start with one command.

### Linux / macOS (Bash)

```bash
git clone --config core.autocrlf=false https://github.com/shardfold/shardfold-benchmarks.git
cd shardfold-benchmarks
./repro.sh --quick
```

### Windows (PowerShell 5.1+ or 7+)

```powershell
git clone --config core.autocrlf=false https://github.com/shardfold/shardfold-benchmarks.git
cd shardfold-benchmarks
.\repro.ps1 -Quick
```

If Windows blocks script execution, run `powershell -ExecutionPolicy Bypass -File .\repro.ps1 -Quick`.

The wrappers use the `linux/amd64` image tagged `v1.2.3` and build locally if the registry pull fails. Use `--build-local` or `-BuildLocal` to force a local build. Quick mode is the default. Its table and CSV are saved under `reproduction/quick/<run-id>/`. The named Docker volume `shardfold-hf-cache` keeps verified checkpoints between runs. If `HF_TOKEN` is set in your shell environment, the wrappers pass it through to the container.

[Full official reproduction instructions](https://github.com/shardfold/shardfold-benchmarks#full-official-reproduction-v123-audit)

[Audit baseline `v1.2.3-audit-baseline`](https://github.com/shardfold/shardfold-benchmarks/tree/v1.2.3-audit-baseline)

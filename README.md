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

## Quick Start (~50 s with a cold cache / ~21 s with a warm cache)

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

The wrappers use the `linux/amd64` image tagged `v1.2.3` and build locally if the registry pull fails. Use `--build-local` or `-BuildLocal` to force a local build. Quick mode is the default. Its table and CSV are saved under `reproduction/quick/<run-id>/`. The named Docker volume `shardfold-hf-cache` keeps verified checkpoints between runs. If `HF_TOKEN` is set in your shell environment, the wrappers pass it through to the container.

## Full Official Reproduction (v1.2.3 Audit)

The published run used 12 distinct CPU cores and Linux x86-64. Allow at least 10 GiB of free Docker storage and 7 GiB of RAM for the container. The memory harness requires 4 GiB of free tmpfs at `/dev/shm` and disabled container swap. Full mode downloads about 2.2 GiB of checkpoints across all three models on an empty cache.

```bash
./repro.sh --full-memory
./repro.sh --full-cli
```

```powershell
.\repro.ps1 -FullMemory
.\repro.ps1 -FullCli
```

The wrappers download the release assets to `release/` and verify the archive against `SHA256SUMS.txt` and the pinned v1.2.3 archive digest before starting the container. Results are written under `reproduction/full-memory/<run-id>/` or `reproduction/full-cli/<run-id>/`. The wrappers select up to 12 distinct cores for full runs and up to four for quick runs. Use `--workers N` or `-Workers N` to override and report the resulting affinity when comparing throughput.

### Audit Integrity

`run_memory_linux.py`, `run.py`, `models.json`, `benchmark.Dockerfile` and all tracked files in `results/` remain **byte-for-byte identical** in Git to the annotated `v1.2.3-audit-baseline` tag. [v1.2.3 audit baseline](https://github.com/shardfold/shardfold-benchmarks/tree/v1.2.3-audit-baseline) | [Audit verification commands](https://github.com/shardfold/shardfold-benchmarks#audit-integrity)

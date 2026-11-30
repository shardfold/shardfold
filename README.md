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

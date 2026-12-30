<div align="center">

<img src="docs/banner.svg" alt="thrombin — Read LEB128, list wasm sections, gate the budget." width="100%">

[![version](https://img.shields.io/badge/version-0.1.0-f43f5e?style=flat-square)](CHANGELOG.md)
[![license](https://img.shields.io/badge/license-MIT-f43f5e?style=flat-square)](LICENSE)
[![language](https://img.shields.io/badge/language-Blood-f43f5e?style=flat-square)](https://github.com/anomalyco/blood)
[![tests](https://img.shields.io/badge/tests-passing-2ea043?style=flat-square)](#tests)
[![site](https://img.shields.io/badge/site-novaterraventures.digital-f43f5e?style=flat-square)](https://novaterraventures.digital/thrombin/)

**Read LEB128, list wasm sections, gate the budget.**

Site: https://novaterraventures.digital/thrombin/

[What it does](#what-it-does) · [Build and run](#build-and-run) · [Usage](#usage) · [Tests](#tests) · [License](#license)

</div>

Reads a wasm module's section table straight from the binary and reports each size against an optional budget.

![thrombin running in a terminal](docs/screenshot.png)

## What it does

- `sections()` walks the binary after the 8-byte header, decoding each section's LEB128 length.
- `main()` prints `section <id>: <n> B` per section, the total, and `over budget` when the budget trips.
- Tests cover a synthetic two-section module and the budget gate.

## Build and run

Requires Blood 0.0.26 or newer.

```sh
export PATH="$HOME/.blood/bin:$PATH"
blood check
blood test
blood build
```

## Usage

```sh
$ ./blood_wasmsize module.wasm 1000000
section 1: 770 B
section 3: 200 B
...
total 199830 B
```

## Tests

Run on 2026-12-30 with Blood 0.0.26 on macOS arm64:

```sh
$ blood check
ok: check
```

blood test: `ok listed=0 picked=2 executed=0 passed=2 failed=0 skipped=0 refused=0 cached=2`

## Originality

First Blood wasm inspector that reads section lengths directly from the binary with a LEB128 reader.

## Project layout

| Path | What it is |
| --- | --- |
| `main.blood` | Source |
| `package.blood` | Package manifest |
| `package.lock` | Lock file |
| `docs/screenshot.png` | Captured run |
| `docs/banner.svg` | Banner |
| `docs/logo.svg` | Mark |
| `VERSION` | Version |
| `CHANGELOG.md` | History |
| `LICENSE` | MIT licence |

## Getting help and contributing

- **Issues and questions:** open an [issue](https://github.com/Mr-Process/thrombin/issues).
- **Contributing:** fork the repo, work on a branch, run `blood check` and `blood test`, and open a pull request.
- **Maintainer:** NovaTerra Ventures LLC ([Mr-Process](https://github.com/Mr-Process)).
- **Status:** v0.1.0, built on Blood 0.0.26. Blood is pre-alpha, so expect the language to move before 1.0.

## License

Copyright © 2026 NovaTerra Ventures LLC. Released under the [MIT License](LICENSE).

## About Blood

[Blood](https://github.com/anomalyco/blood) is a general-purpose language that compiles to native code and WebAssembly, with compile-time ownership checking, structured concurrency and built-in testing. Blood is early pre-alpha and changes before 1.0.

Install it, then check this project:

```sh
curl -fsSL https://blood-lang.org/install.sh | sh
export PATH="$HOME/.blood/bin:$PATH"
blood check
blood test
```

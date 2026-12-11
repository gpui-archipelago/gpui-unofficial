# gpui-unofficial

[![gpui-unofficial](https://img.shields.io/crates/v/gpui-unofficial.svg?label=gpui-unofficial)](https://crates.io/crates/gpui-unofficial)
[![gpui-platform-gpui-unofficial](https://img.shields.io/crates/v/gpui-platform-gpui-unofficial.svg?label=gpui-platform-gpui-unofficial)](https://crates.io/crates/gpui-platform-gpui-unofficial)

[![gpui-platform-apple-gpui-unofficial](https://img.shields.io/crates/v/gpui-platform-apple-gpui-unofficial.svg?label=gpui-platform-apple-gpui-unofficial)](https://crates.io/crates/gpui-platform-apple-gpui-unofficial)
[![gpui-platform-ios-gpui-unofficial](https://img.shields.io/crates/v/gpui-platform-ios-gpui-unofficial.svg?label=gpui-platform-ios-gpui-unofficial)](https://crates.io/crates/gpui-platform-ios-gpui-unofficial)
[![gpui-platform-linux-gpui-unofficial](https://img.shields.io/crates/v/gpui-platform-linux-gpui-unofficial.svg?label=gpui-platform-linux-gpui-unofficial)](https://crates.io/crates/gpui-platform-linux-gpui-unofficial)
[![gpui-platform-macos-gpui-unofficial](https://img.shields.io/crates/v/gpui-platform-macos-gpui-unofficial.svg?label=gpui-platform-macos-gpui-unofficial)](https://crates.io/crates/gpui-platform-macos-gpui-unofficial)
[![gpui-platform-web-gpui-unofficial](https://img.shields.io/crates/v/gpui-platform-web-gpui-unofficial.svg?label=gpui-platform-web-gpui-unofficial)](https://crates.io/crates/gpui-platform-web-gpui-unofficial)
[![gpui-platform-windows-gpui-unofficial](https://img.shields.io/crates/v/gpui-platform-windows-gpui-unofficial.svg?label=gpui-platform-windows-gpui-unofficial)](https://crates.io/crates/gpui-platform-windows-gpui-unofficial)

[![gpui-renderer-wgpu-gpui-unofficial](https://img.shields.io/crates/v/gpui-renderer-wgpu-gpui-unofficial.svg?label=gpui-renderer-wgpu-gpui-unofficial)](https://crates.io/crates/gpui-renderer-wgpu-gpui-unofficial)
[![gpui-renderer-d3d11-gpui-unofficial](https://img.shields.io/crates/v/gpui-renderer-d3d11-gpui-unofficial.svg?label=gpui-renderer-d3d11-gpui-unofficial)](https://crates.io/crates/gpui-renderer-d3d11-gpui-unofficial)

[![gpui-macros-gpui-unofficial](https://img.shields.io/crates/v/gpui-macros-gpui-unofficial.svg?label=gpui-macros-gpui-unofficial)](https://crates.io/crates/gpui-macros-gpui-unofficial)
[![bench-metrics-gpui-unofficial](https://img.shields.io/crates/v/bench-metrics-gpui-unofficial.svg?label=bench-metrics-gpui-unofficial)](https://crates.io/crates/bench-metrics-gpui-unofficial)
[![http-client-gpui-unofficial](https://img.shields.io/crates/v/http-client-gpui-unofficial.svg?label=http-client-gpui-unofficial)](https://crates.io/crates/http-client-gpui-unofficial)
[![refineable-gpui-unofficial](https://img.shields.io/crates/v/refineable-gpui-unofficial.svg?label=refineable-gpui-unofficial)](https://crates.io/crates/refineable-gpui-unofficial)
[![derive-refineable-gpui-unofficial](https://img.shields.io/crates/v/derive-refineable-gpui-unofficial.svg?label=derive-refineable-gpui-unofficial)](https://crates.io/crates/derive-refineable-gpui-unofficial)
[![gpui-scheduler-gpui-unofficial](https://img.shields.io/crates/v/gpui-scheduler-gpui-unofficial.svg?label=gpui-scheduler-gpui-unofficial)](https://crates.io/crates/gpui-scheduler-gpui-unofficial)
[![gpui-shared-string-gpui-unofficial](https://img.shields.io/crates/v/gpui-shared-string-gpui-unofficial.svg?label=gpui-shared-string-gpui-unofficial)](https://crates.io/crates/gpui-shared-string-gpui-unofficial)
[![sum-tree-gpui-unofficial](https://img.shields.io/crates/v/sum-tree-gpui-unofficial.svg?label=sum-tree-gpui-unofficial)](https://crates.io/crates/sum-tree-gpui-unofficial)
[![gpui-util-gpui-unofficial](https://img.shields.io/crates/v/gpui-util-gpui-unofficial.svg?label=gpui-util-gpui-unofficial)](https://crates.io/crates/gpui-util-gpui-unofficial)

Fully automated standalone release of [gpui](https://github.com/zed-industries/gpui), tracking its `v0.3.x` release tags.

## Usage

```toml
[dependencies]
gpui-unofficial = "2.3"   # gpui v0.3.x
# Optional, if you use the platform facade directly:
gpui_platform = { package = "gpui-platform-gpui-unofficial", version = "2.3.0" }
```

Versions are derived from upstream gpui's release tags with the major offset by
two: gpui `v0.3.0` publishes as `gpui-unofficial` `2.3.0`, `v0.4.1` as `2.4.1`.
The offset keeps the new line strictly ahead of the old Zed-based `1.x`
releases, so `2.3.0` is a forward update rather than a downgrade.

Because the version is derived from gpui's semver with a fixed major offset,
there is currently no way to publish a fix for an already-released version
without a version suffix — a known limitation.

## Crates

| Crate | Description |
|-------|-------------|
| `gpui-unofficial` | Main framework (library target stays `gpui`) |
| `gpui-platform-gpui-unofficial` | Platform facade |
| `gpui-platform-apple-gpui-unofficial` | Shared Apple backend |
| `gpui-platform-macos-gpui-unofficial` | macOS backend |
| `gpui-platform-ios-gpui-unofficial` | iOS backend |
| `gpui-platform-linux-gpui-unofficial` | Linux backend |
| `gpui-platform-windows-gpui-unofficial` | Windows backend |
| `gpui-platform-web-gpui-unofficial` | Web/WASM backend |
| `gpui-renderer-wgpu-gpui-unofficial` | wgpu renderer |
| `gpui-renderer-d3d11-gpui-unofficial` | Direct3D 11 renderer |

Plus supporting crates: `gpui-macros-gpui-unofficial`,
`bench-metrics-gpui-unofficial`, `http-client-gpui-unofficial`,
`refineable-gpui-unofficial`, `derive-refineable-gpui-unofficial`,
`gpui-scheduler-gpui-unofficial`, `gpui-shared-string-gpui-unofficial`,
`sum-tree-gpui-unofficial`, `gpui-util-gpui-unofficial`.

## How It Works

1. GitHub Actions checks for new gpui tags every 6 hours
2. Transforms the crates (renaming packages, rewriting path deps to version deps)
3. Publishes to crates.io and creates a matching GitHub release

## Investigating a failed release

Start with [`.agents/skills/ci-fix-local/SKILL.md`](.agents/skills/ci-fix-local/SKILL.md)
and [`docs/upstream-patches.md`](docs/upstream-patches.md). The skill is the
playbook: it says where the logs are, how to reproduce with one crate, and what
the investigation must not touch (never edit `crates/`; never publish or push
from the investigation loop).

The former `gh-aw` CI Fix agent was removed in
[#341](https://github.com/gpui-archipelago/gpui-unofficial/pull/341); the same
workflow runs locally against this checkout and needs `gh` and `cargo`, not
GitHub Actions or `ANTHROPIC_API_KEY`.

```sh
# Collect a failed run into target/ci-fix/<run-id>/ (also --issue <n> / --latest)
scripts/ci-fix/collect.sh --run <run-id>

# Reproduce with a shallow zed clone and one cargo check
scripts/ci-fix/reproduce.sh --run <run-id>

# Cheap verification, then a draft PR (dry run unless --push)
scripts/ci-fix/verify.sh --run <run-id>
scripts/ci-fix/submit.sh --run <run-id> --push
```

The collector writes a compact `context.md` (about 1k tokens). Read that, not
`logs/` (about 130 KB), unless the excerpt is genuinely insufficient.

Rules that save the most time and tokens:

- **Do not fetch job logs unauthenticated.** They return
  `403 Must have admin rights to Repository`. `collect.sh` uses the
  authenticated `gh`.
- **Verify the recorded tag.** `collect.sh` prefers the `check-release` output
  and the workflow's own `--zed-tag`/`--branch` arguments, but if `meta.json`
  holds a dependency version (this happened once: `v2.4.0`) pass `--tag`.
- **Check the ledger first.** The cause is often an existing `CI-*`, `MAN-*` or
  `SRC-*` entry, and every new workaround needs an entry there plus a fixture
  test.
- **Fix the first error, not the cascade.**

A bundled headless loop can drive the fix with DeepSeek instead of an
interactive agent:

```sh
DEEPSEEK_API_KEY=... python3 scripts/ci-fix/deepseek_agent.py --run <run-id>
```

Typical cost is **$0.007-$0.03 per run** on `deepseek-flash`
(`scripts/ci-fix/estimate-cost.sh --scenarios`).

## License

All gpui code is from [Zed Industries' gpui](https://github.com/zed-industries/gpui) and licensed under Apache-2.0.

This is an unofficial project not affiliated with Zed Industries. For official gpui, see [gpui.rs](https://gpui.rs).

## Development

```bash
# Transform a gpui release
cargo xtask transform --gpui-tag v0.3.0

# Use a local gpui checkout
cargo xtask transform --gpui-tag v0.3.0 --gpui-path ../gpui

# Path dependencies for local testing
cargo xtask transform --gpui-tag v0.3.0 --gpui-path ../gpui --local

# Build
cd crates/gpui-unofficial && cargo build

# Publish dry run
cargo xtask publish --dry-run
```

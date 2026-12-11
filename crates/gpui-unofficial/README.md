<!-- gpui-archipelago:generated -->
# gpui-unofficial

_Zed's GPU-accelerated UI framework_

Part of **[gpui-archipelago](https://gpui-archipelago.github.io/)** (aka **GPUI-lago** — "jee pyu ay la go"):
unofficial, automated builds of [gpui](https://github.com/zed-industries/gpui)'s
crates, published to crates.io.

This package is the published build of `gpui`, generated from gpui
`v0.3.0` (`531fd5df2f7fb9c6f8406f885c5254dfa5755ba9`) at version `2.3.0`.

- **Website and project** — <https://gpui-archipelago.github.io/>
- **Source and release automation** — <https://github.com/gpui-archipelago/gpui-unofficial>
- **Original crate** — <https://github.com/zed-industries/gpui/tree/v0.3.0/crates/gpui>

## Install

```sh
cargo add gpui-unofficial
```

The main framework crate. It pulls in the platform facade and the host backend.

## Usage

The package is named `gpui-unofficial`; its library target is `gpui`, so
source keeps `use gpui::*`. Start an application through the platform facade.
The platform package is `gpui-platform-gpui-unofficial`; alias it as
`gpui_platform` so the upstream code shape keeps working:

```toml
[dependencies]
gpui-unofficial = "2.3.0"
gpui_platform = { package = "gpui-platform-gpui-unofficial", version = "2.3.0" }
```

```rust,no_run
use gpui::*;

struct Hello;

impl Render for Hello {
    fn render(&mut self, _: &mut Window, _: &mut Context<Self>) -> impl IntoElement {
        div().child("Hello, GPUI!")
    }
}

fn main() {
    gpui_platform::application().run(|cx: &mut App| {
        cx.open_window(WindowOptions::default(), |_, cx| cx.new(|_| Hello))
            .unwrap();
    });
}
```

The host backend is selected through `gpui_platform`; `gpui-unofficial`
already enables the platform features it needs.

## Versioning

Versions are derived from gpui's release tags with the major offset by two, so
the new line stays ahead of the old Zed-based `1.x` releases: gpui `v0.3.0`
publishes as `2.3.0`. Because the version is derived from gpui's semver with
a fixed offset, an already-published version cannot be replaced; a fix has to
wait for the next gpui release.

## Release notes and API changes

- **Release notes** — <https://github.com/gpui-archipelago/gpui-release-notes/issues/3>
- **GPUI fork map** — <https://gpui-archipelago.github.io/map/>
- **API surface changes for `gpui-unofficial`** — <https://gpui-archipelago.github.io/map/#/changes?p=gpui-unofficial>
- **What this project changes on top of upstream gpui** — <https://github.com/gpui-archipelago/gpui-unofficial/blob/main/docs/upstream-patches.md>

## The archipelago

Every fork is an island. There's no mainland and no one's building one, so the
islands have to find each other. Here they can.

Ideally, Zed would have published GPUI as a stable, versioned crate, but that
didn't happen. Various people forked it instead, and each fork ended up solving
a different part of the problem:

- **gpui-unofficial** — publishes up-to-date crates on crates.io, which covers
  distribution. Currently needs a maintainer.
- **gpui-kit** — Longbridge's shadow distribution: republishes upstream Zed
  crates to crates.io as `gpui-pre` under its own namespace, fronted by a
  `gpui-kit` facade over `gpui-base`, `gpui-component`, and `gpui-shell` —
  Jason Lee's answer to 315 days without an official release.
- **gpui-ce** — a community fork working to accelerate testing of upstream
  features and maintain a faster-moving community version, publishing crates
  for standalone desktop apps.
- **Kael** — forked from GPUI direct; selectively tracks upstream while building
  out general-purpose features (gradients, webviews, form controls, component
  library).
- **WGPUI** — GPUI ported to a single cross-platform backend (wgpu + winit)
  instead of per-platform code — leaner, and features land across Windows,
  macOS, Linux, and WebAssembly in one code path. `WgpuSurface` lets you embed
  raw wgpu render passes (3D, game engines, custom shaders, anything) directly
  in your UI tree, making WGPUI suitable as a shell for 3D applications and
  mixed-mode interfaces.

## Provenance and licence

Derived from gpui and published as `gpui-unofficial` under `Apache-2.0`.
This is an unofficial project, not affiliated with or maintained by Zed
Industries. For issues with the upstream crate, see the
[gpui repository](https://github.com/zed-industries/gpui).

    source:          https://github.com/gpui-archipelago/gpui-unofficial
    upstream:        https://github.com/zed-industries/gpui
    upstream tag:    v0.3.0
    upstream commit: 531fd5df2f7fb9c6f8406f885c5254dfa5755ba9
    crate:           gpui-unofficial
    original:        gpui
    version:         2.3.0

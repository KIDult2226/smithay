> [!IMPORTANT]
> **Y900 / 8E (SM8750) fork modifications** — maintained by [KIDult2226](https://github.com/KIDult2226) · part of the [Y900 / TB522FU Linux porting hub](https://github.com/KIDult2226/y900-porting).
>
> **通用 / Universal**
> - Nested-output touch coordinate consistency so press/move/release agree on nested rectangular outputs; screenshot old-frame read protection; HDR/color state handling for niri; text-input cursor-rectangle geometry; libdisplay-info 0.4 support; fractional fullscreen/layer-edge validation fixes.
>
> **Y900 / 8E (SM8750) 专用 / specific**
> - Used by Y900 niri for 3x/rotated nested and HDR validation; there is no standalone executable package (library consumed by niri).
>
> **Branch**: `main` (`9d669a11`) · **Release**: [`desktop-2026.12.25.1`](https://github.com/KIDult2226/desktop-env-forks/releases/tag/desktop-2026.12.25.1) (pins `9d669a11`; standalone source-snapshot releases removed in favor of stack pins).

---

## 总览 / Overview

![Y900 90° 旋转输出（niri + Smithay）](docs/assets/y900/overview.png)

实机：Lenovo Y900 13"（TB522FU / SM8750）· Arch Linux ARM64 · niri 26.04 + Smithay · 旋转 90°/180°/270° 输出，UI 自动适配。

### 一眼看懂有什么改变 / At a glance

| 方面 | 上游原版 | 本 fork |
| --- | --- | --- |
| 嵌套输出触控 | 按下/移动/释放坐标可能不一致 | 嵌套矩形输出统一 press/move/release 坐标 |
| 截图读取 | 可能读到旧帧 | 截图旧帧读取防护，配合 niri 截图/录屏隔离 |
| HDR / 色彩 | 基础 | HDR/color state 处理，供 niri 整屏旋转/HDR/截图路径使用 |
| 形态 | 库 | 被 niri 链接使用（无独立可执行包），Y900 3× 实机验证 |

### GIF 演示 / Demos

| 功能 | 演示 |
| --- | --- |
| 整屏旋转（0°/90°/180°/270° 实机状态） | ![Rotation states](docs/assets/y900/demo-rotation.gif) |

---

<p align="center">
  <img width="240" src="https://github.com/Smithay/smithay/assets/20758186/7a84ab10-e229-4823-bad8-9c647546407b" alt="Smithay"/>
</p>

<p align="center">
  <a href="https://crates.io/crates/smithay"><img src="https://img.shields.io/crates/v/smithay.svg" alt="Crates.io"></a>
  <a href="https://docs.rs/smithay"><img src="https://docs.rs/smithay/badge.svg" alt="docs.rs"></a>
  <a href="https://github.com/Smithay/smithay/actions"><img src="https://github.com/Smithay/smithay/workflows/Continuous%20Integration/badge.svg" alt="CI"></a>
  <a href="https://matrix.to/#/#smithay:matrix.org"><img src="https://img.shields.io/badge/Matrix-%23smithay%3Amatrix.org-blue.svg" alt="Matrix"></a>
  <a href="https://libera.chat/"><img src="https://img.shields.io/badge/IRC-%23Smithay-blue.svg" alt="IRC"></a>
</p>

<p align="center">
  <strong>A smithy for rusty Wayland compositors</strong>
</p>

## Desktop integration fork

[`main`](https://github.com/KIDult2226/smithay) (and release `desktop-2026.12.25.1`) carries the HDR, touch-coordinate and text-input changes for the niri fork.
It also keeps a GLES target readable after a screenshot so that the next live background blit uses the new frame.
Magnifying an offscreen texture clamps to its edges instead of blending in pixels from the opposite side.
Run `cargo test -p smithay --lib backend::renderer::gles` with Mesa EGL to check both paths.

## Goals

Smithay aims to provide building blocks to create Wayland compositors in Rust. While not
being a full-blown compositor, it'll provide objects and interfaces implementing common
functionalities that pretty much any compositor will need, in a generic fashion.

It supports the [core Wayland protocols](https://gitlab.freedesktop.org/wayland/wayland), the official [protocol extensions](https://gitlab.freedesktop.org/wayland/wayland-protocols), and *some* external extensions, such as those made by and for [wlroots](https://gitlab.freedesktop.org/wlroots/wlr-protocols) and [KDE](https://invent.kde.org/libraries/plasma-wayland-protocols).
<!-- https://github.com/Smithay/smithay/pull/779#discussion_r993640470 https://github.com/Smithay/smithay/issues/778 -->

Also:

- **Documented:** Smithay strives to maintain clear and detailed documentation of its API and 
  functionalities. Compiled documentation is available on [docs.rs](https://docs.rs/smithay) for released
  versions, and [here](https://smithay.github.io/smithay) for the master branch.
- **Safety:** Smithay aims to be memory-safe and reliable, thanks to Rust.
- **Modularity:** Smithay is not a framework and does not impose constraints. You are never required
  to use components you don’t need.
- **High-level:** You should not have to worry about gory low-level stuff (but Smithay won't
  stop you if you really want to dive into it).

## Getting started

If you want to learn how to build a compositor with Smithay, the best place to start is the [getting started](https://github.com/Smithay/smithay/blob/master/GETTING_STARTED.md) guide.

## Anvil

Smithay as a compositor library has its own sample compositor: `anvil`.

To get information about it and how you can run it, check out the [`anvil` README](https://github.com/Smithay/smithay/blob/master/anvil/README.md)

## Other compositors that use Smithay

- [Cosmic](https://github.com/pop-os/cosmic-epoch): Next-generation Cosmic desktop environment
- [Catacomb](https://git.sr.ht/~undeadleech/catacomb): A Wayland Mobile Compositor
- [emskin](https://github.com/emskin/emskin): A nested Wayland compositor for embedding any app inside Emacs
- [MagmaWM](https://github.com/MagmaWM/MagmaWM): A versatile and customizable Wayland Compositor
- [Niri](https://github.com/YaLTeR/niri): A scrollable-tiling Wayland compositor
- [Strata](https://github.com/StrataWM/strata): A cutting-edge, robust and sleek Wayland compositor
- [Pinnacle](https://github.com/Ottatop/pinnacle): A WIP Wayland compositor, inspired by AwesomeWM 
- [Sudbury](https://gitlab.freedesktop.org/bwidawsk/sudbury): Compositor designed for ChromeOS
- [wprs](https://github.com/wayland-transpositor/wprs): Like [xpra](https://en.wikipedia.org/wiki/Xpra), but for Wayland, and written in
Rust.
- [Local Desktop](https://github.com/localdesktop/localdesktop): An Android app for running GUI Linux via PRoot and Wayland.
- [Otto](https://github.com/nongio/otto): A gesture-driven stacking compositor.
- [DriftWM](https://github.com/malbiruk/driftwm): A trackpad-first infinite canvas Wayland compositor.
- [Denial](https://github.com/denialwm/denial): A stacking, tiling, and scrolling-tiling Wayland compositor with a Flutter-based shell.
- [Slipstream](https://github.com/peterwalker78/slipstream-desktop): A keyboard-first Wayland desktop that holds your notifications until you pause.
- [xfwl4](https://gitlab.xfce.org/xfce/xfwl4): [Xfce](https://xfce.org/)'s Wayland compositor
- [swayward](https://github.com/swayward-wm/swayward): An i3/sway-compatible tiling Wayland compositor (forked from niri).
- [Reprise](https://github.com/reprise-project/reprise-desktop): A Wayland desktop with three interfaces, in the style of Windows 98, XP and 7.

## System Dependencies

(This list can depend on the features you enable)

- `libwayland`
- `libxkbcommon`
- `libudev`
- `libinput`
- `libgbm`
- [`libseat`](https://git.sr.ht/~kennylevinsen/seatd)
- `xwayland`
- `libEGL`
- `libpixman`
- `libdisplay-info`

## Contact us

If you have questions or want to discuss the project with us, our main chatroom is on Matrix: [`#smithay:matrix.org`](https://matrix.to/#/#smithay:matrix.org).

## Contributing

General notes on contributing to Smithay can be found [here](https://github.com/Smithay/smithay/blob/master/CONTRIBUTING.md).

Please note that to submit code to Smithay, you must agree to our [Developer Certificate of Origin](https://github.com/Smithay/smithay/blob/master/DCO.md).

If you are used to using generative AI, please ensure you read our [Policy](https://github.com/Smithay/smithay/blob/master/AI.md) before starting.

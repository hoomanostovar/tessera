# PrivateLM-Mesh

[![Release](https://img.shields.io/badge/Release-v1.4.0-blue?style=for-the-badge&logo=github)](https://github.com/hoomanostovar/tessera/releases/latest)
[![Platforms](https://img.shields.io/badge/Platforms-Windows%20%7C%20Android%20%7C%20macOS%20%7C%20Linux%20%7C%20iOS-brightgreen?style=for-the-badge)](https://github.com/hoomanostovar/tessera/releases/latest)
[![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)](./LICENSE)

PrivateLM-Mesh is a cross-platform Flutter app for running GGUF models on your own devices. You can run a model on one computer or use `llama.cpp` RPC workers to share the load across Windows, macOS, Linux, and Android devices—over a trusted LAN, USB-C ADB, or WAN/Overlay VPN.

## Latest build (v1.4.0)

Download the published builds from [GitHub Releases (`v1.4.0`)](https://github.com/hoomanostovar/tessera/releases/tag/v1.4.0):

| Platform | Backend / Role | Asset |
| :--- | :--- | :--- |
| **Windows (x64)** | Vulkan / CUDA / CPU AVX2 · Unified Mesh / Coordinator / Worker | [`PrivateLM-Mesh-Windows-x64.zip`](https://github.com/hoomanostovar/tessera/releases/download/v1.4.0/PrivateLM-Mesh-Windows-x64.zip) |
| **Android (APK)** | Vulkan / CPU NEON / LiteRT · Unified Mesh / Coordinator / Worker | [`PrivateLM-Mesh-Android.apk`](https://github.com/hoomanostovar/tessera/releases/download/v1.4.0/PrivateLM-Mesh-Android.apk) |
| **macOS (Apple Silicon)** | Apple Metal · Unified Mesh / Coordinator / Worker | [`PrivateLM-Mesh-macOS.zip`](https://github.com/hoomanostovar/tessera/releases/download/v1.4.0/PrivateLM-Mesh-macOS.zip) |
| **Linux (x64)** | Vulkan / CUDA / CPU · Unified Mesh / Coordinator / Worker | [`PrivateLM-Mesh-Linux-x64.tar.gz`](https://github.com/hoomanostovar/tessera/releases/download/v1.4.0/PrivateLM-Mesh-Linux-x64.tar.gz) |
| **Headless Rust Daemon** | Background worker & discovery (`Windows` / `Linux` / `macOS`) | [`privatelm-mesh-daemon-windows-x64.zip`](https://github.com/hoomanostovar/tessera/releases/download/v1.4.0/privatelm-mesh-daemon-windows-x64.zip) · [`linux-x64.tar.gz`](https://github.com/hoomanostovar/tessera/releases/download/v1.4.0/privatelm-mesh-daemon-linux-x64.tar.gz) · [`macos-arm64.tar.gz`](https://github.com/hoomanostovar/tessera/releases/download/v1.4.0/privatelm-mesh-daemon-macos-arm64.tar.gz) |
| **Standalone RPC Server** | `llama.cpp` RPC worker (`Linux` / `macOS`) | [`rpc-server-linux-x64.tar.gz`](https://github.com/hoomanostovar/tessera/releases/download/v1.4.0/rpc-server-linux-x64.tar.gz) · [`rpc-server-macos-arm64.tar.gz`](https://github.com/hoomanostovar/tessera/releases/download/v1.4.0/rpc-server-macos-arm64.tar.gz) |

## Features

### Distributed Mesh & Serial Inference
- **Unified Mesh Pool, Passive Worker & Local Only**: Switch modes on the fly without restarting. In Unified Mesh Pool mode, devices both lend memory over RPC (`50052`) and coordinate inference (`50051`).
- **Serial Mesh Inference & Pre-Flight Checks**: Improved serial mesh coordination across desktop and Android (`llama.cpp` RPC), with TCP pre-flight verification so unreachable workers are excluded cleanly before starting inference.
- **Headless Rust Daemon**: Run [`privatelm-mesh-daemon`](crates/privatelm-mesh-daemon/README.md) on dedicated Windows, Linux, or macOS worker nodes without launching the full Flutter UI.

### WAN / 5G Sub-Cluster Pooling & Roaming Failover
- **Cross-Network & Overlay VPN Pooling**: Connect peers over LAN, USB-C ADB, Wi-Fi, 5G/LTE hotspots, or Overlay VPNs (Tailscale, WireGuard, ZeroTier).
- **Locality-Aware Sub-Cluster Ordering**: Places the **Home Sub-Cluster** (`Local → USB-C ADB → Ethernet → Home Wi-Fi <24ms`) ahead of a contiguous **Away / Mobile Sub-Cluster** (`WAN / 5G / Overlay VPN ≥24ms`), grouping co-located away devices by subnet prefix so tensors cross the internet link only once per token—and skips WAN tiers when the model fits in faster local/Home tiers.
- **Gossiped Handshake & Roaming Failover**: Connecting to a single peer by IP, Tailscale hostname, or URL gossips co-located sub-cluster peers. When UDP heartbeats drop, nodes probe `alternateHosts` over HTTP `/api/mesh/status` and promote reachable addresses automatically.

### Mesh Dashboard & P2P Model Distribution
- **Worker Dashboard & Device Visualizer**: View live worker status, form-factor device silhouettes, and estimated layer-stack placement across peers.
- **Persistent Mesh-Wide Renaming & Offline Tracking**: Rename devices across the cluster with persistent custom names and clear offline/unreachable state when a node drops.
- **Automatic LAN Discovery & Direct Model Push**: UDP presence beacons (`50053`) paired with `/24` subnet sweeps, plus direct LAN GGUF transfer (`50054`) with live progress (`%`, `MB/s`) and `sync-ack` load confirmation.

### Hermes-Lite Agent Harness & Idle-Aware Chug Queue
- **Multi-Step ReAct Loop**: Local and mesh-pooled models invoke tools via `<tools>` and `<tool_call>` blocks, halting generation on `</tool_call>` with duplicate-call guardrails and intermediate `<tool_response>` compaction.
- **5 Built-in Sandboxed Tools**: `workspace_files`, `web_search` (DuckDuckGo), `web_fetch` (clean Markdown), `memory_store` (Hive + `MEMORY.md` sync & startup ingestion), and `shell_exec` (`safe_readonly`, `ask_approval`, or `disabled`).
- **Idle-Aware Background Chug Queue**: Schedule one-shot, recurring (`hourly`, `every_6h`, `daily`), or `watch_workspace` tasks that automatically pause during interactive chat (`PAUSED FOR CHAT`) and resume when idle.
- **OpenAI-Compatible Agent Server (`:8080/v1`)**: Point any IDE or OpenAI SDK client to `privatelm-agent` or `privatelm-chug-queue`, or manage tasks, memory, and workspace via `/v1/agent/*`.

### Chat UX, Reasoning Controls & On-Device Mobile
- **Reasoning Effort & Thinking Toggle**: Per-turn `Off` / `Low` / `Medium` / `High` effort selector and `<think>...</think>` visibility toggle.
- **Context Compaction (`/compact`)**: Condenses long conversations into `<CONTEXT_SUMMARY>` while keeping recent turns intact and clearing KV cache slots.
- **GGUF vs. LiteRT & Mobile Image Gen**: Separates multi-device GGUF models from Android on-device LiteRT models, alongside local Stable Diffusion support on Android.

## Get started

1. See [GitHub Releases](https://github.com/hoomanostovar/tessera/releases) for published downloads. The assets listed on each release are the builds available for that version.
2. On the device that will run inference, open **Mesh Network** and choose **Unified Mesh Pool**. On a device you want to use as a worker, choose **Passive Worker**.
3. Pair a worker and check its connection in Mesh Network. Then select a GGUF model in **Models** and load it on the device coordinating inference.

A successful connection check means the worker's port responded. It does not confirm that the model fits or that both devices run compatible versions of llama.cpp. The placement view is an estimate. For a first run, start with a small GGUF and one worker.

RPC splits a single model across devices. The app does not currently distribute separate chat requests across copies of a model. LiteRT models use Android's on-device runtime instead of the RPC pool.

Use RPC and the app's mesh ports only on a trusted network. The RPC protocol does not authenticate peers.

## Build from source

Use a Flutter SDK with the desktop or Android toolchain installed. The [build workflow](.github/workflows/build-and-release.yml) shows how the repository builds and packages its targets.

### Windows

Install the Visual Studio C++ desktop workload, CMake, and NuGet. Run these commands from the repository root:

```powershell
flutter pub get
flutter build windows --release
.\scripts\build_desktop_engine.ps1
Copy-Item bin\* build\windows\x64\runner\Release\ -Force
```

This stages the Flutter app and desktop engine together in `build/windows/x64/runner/Release/`. Run the app from that directory with its DLLs and data files. For an NVIDIA build, pass `-Cuda` to the engine script and install a compatible CUDA toolkit.

### Android

Install the Android SDK, NDK, and a JDK. Configure release signing using [android/key.properties.example](android/key.properties.example). The Android app also builds a Stable Diffusion plugin. If its native source directory is empty, fetch the revision used by CI before building:

```powershell
$sd = 'local_plugins/sd_flutter_android/android/src/main/cpp/stable-diffusion.cpp'
git clone https://github.com/leejet/stable-diffusion.cpp.git $sd
git -C $sd checkout 90e87bc846f17059771efb8aaa31e9ef0cab6f78
git -C $sd submodule update --init --recursive
```

```powershell
flutter pub get
flutter build apk --release
```

The APK is written to `build/app/outputs/flutter-apk/app-release.apk`. For a private test build without a release key, the Gradle configuration accepts `PRIVATELM_ALLOW_DEBUG_RELEASE_SIGNING=true`. A debug-signed APK needs the same signing key as an existing installation to update it in place.

The Android Vulkan build needs host shader tools, which the Linux CI job installs. For a build without the llama.cpp Vulkan backend, set `PRIVATELM_ANDROID_VULKAN=false` before building. ARM64 builds still include CPU inference and RPC in that configuration.

## Project notes

- [Architecture and network ports](ARCHITECTURE.md)
- [Build and run the headless Rust daemon](crates/privatelm-mesh-daemon/README.md)
- [MIT license](LICENSE)

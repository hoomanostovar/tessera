<div align="center">

<br />

# ✦ PrivateLM-Mesh ✦

*A quiet constellation of your own devices—weaving desktops, laptops, tablets, and phones into one private intelligence.*

<br />

[![Release](https://img.shields.io/badge/Release-v1.4.0-6366f1?style=for-the-badge&logo=github&labelColor=0f172a)](https://github.com/hoomanostovar/tessera/releases/latest)
[![Platforms](https://img.shields.io/badge/Windows_%7C_macOS_%7C_Linux_%7C_Android_%7C_iOS-38bdf8?style=for-the-badge&labelColor=0f172a)](https://github.com/hoomanostovar/tessera/releases/latest)
[![License](https://img.shields.io/badge/License-MIT-a855f7?style=for-the-badge&labelColor=0f172a)](./LICENSE)

<br />

`Local-First` &nbsp;·&nbsp; `Peer-to-Peer RPC` &nbsp;·&nbsp; `WAN / 5G Sub-Clusters` &nbsp;·&nbsp; `Hermes-Lite Agents` &nbsp;·&nbsp; `Zero Cloud`

<br />

</div>

---

```
        ◌  Home Sub-Cluster (< 24 ms)                       ◌  Away Sub-Cluster (WAN / 5G / VPN)
   ┌───────────────────────────────────────┐           ┌───────────────────────────────────────┐
   │  ◈ Workstation      ◈ Studio Mac      │           │  ◇ Mobile 5G        ◇ Remote Node     │
   │  [═════════════] ─▶ [═════════════]   │ ════════▶ │  [═══════════] ───▶ [═══════════]     │
   │   L00 – L18          L19 – L31        │  1x / tok │   L32 – L37          L38 – L40        │
   └───────────────────────────────────────┘           └───────────────────────────────────────┘
```

<p align="center">
  <em>PrivateLM-Mesh pools memory and compute across your personal hardware over LAN, USB-C ADB, Wi-Fi, 5G, or overlay VPNs—splitting GGUF models layer-by-layer with <code>llama.cpp</code> RPC so models larger than any single device can breathe at home.</em>
</p>

---

## ◈ Latest Build · `v1.4.0`

Download the published multiplatform artifacts from [**GitHub Releases (`v1.4.0`)**](https://github.com/hoomanostovar/tessera/releases/tag/v1.4.0):

| Platform | Inference & Role | Artifact |
| :--- | :--- | :--- |
| **Windows (x64)** | Vulkan · CUDA · CPU AVX2 &nbsp;·&nbsp; *Unified / Coordinator / Worker* | [`PrivateLM-Mesh-Windows-x64.zip`](https://github.com/hoomanostovar/tessera/releases/download/v1.4.0/PrivateLM-Mesh-Windows-x64.zip) |
| **Android (APK)** | Vulkan · CPU NEON · LiteRT &nbsp;·&nbsp; *Unified / Coordinator / Worker* | [`PrivateLM-Mesh-Android.apk`](https://github.com/hoomanostovar/tessera/releases/download/v1.4.0/PrivateLM-Mesh-Android.apk) |
| **macOS (Apple Silicon)** | Apple Metal &nbsp;·&nbsp; *Unified / Coordinator / Worker* | [`PrivateLM-Mesh-macOS.zip`](https://github.com/hoomanostovar/tessera/releases/download/v1.4.0/PrivateLM-Mesh-macOS.zip) |
| **Linux (x64)** | Vulkan · CUDA · CPU &nbsp;·&nbsp; *Unified / Coordinator / Worker* | [`PrivateLM-Mesh-Linux-x64.tar.gz`](https://github.com/hoomanostovar/tessera/releases/download/v1.4.0/PrivateLM-Mesh-Linux-x64.tar.gz) |
| **Headless Rust Daemon** | Background worker & discovery &nbsp;·&nbsp; *Windows / Linux / macOS* | [`windows-x64.zip`](https://github.com/hoomanostovar/tessera/releases/download/v1.4.0/privatelm-mesh-daemon-windows-x64.zip) · [`linux-x64.tar.gz`](https://github.com/hoomanostovar/tessera/releases/download/v1.4.0/privatelm-mesh-daemon-linux-x64.tar.gz) · [`macos-arm64.tar.gz`](https://github.com/hoomanostovar/tessera/releases/download/v1.4.0/privatelm-mesh-daemon-macos-arm64.tar.gz) |
| **Standalone RPC Server** | `llama.cpp` RPC worker &nbsp;·&nbsp; *Linux / macOS* | [`rpc-server-linux-x64.tar.gz`](https://github.com/hoomanostovar/tessera/releases/download/v1.4.0/rpc-server-linux-x64.tar.gz) · [`rpc-server-macos-arm64.tar.gz`](https://github.com/hoomanostovar/tessera/releases/download/v1.4.0/rpc-server-macos-arm64.tar.gz) |

---

## ⊹ Architecture of the Mesh

<table>
<tr>
<td width="50%" valign="top">

### ⟡ Unified Peer-to-Peer Mesh
- **Instant Mode Switching** — Move between **Unified Mesh Pool**, **Passive Worker**, and **Local Only** without restarting.
- **Equal-Peer Resource Pooling** — Devices lend memory over RPC (`50052`) while coordinating inference (`50051`) from any screen.
- **Serial Mesh & Pre-Flight Checks** — Improved serial mesh inference with TCP pre-flight verification so offline peers are excluded gracefully.
- **Headless Rust Daemon** — Run [`privatelm-mesh-daemon`](crates/privatelm-mesh-daemon/README.md) on dedicated Windows, Linux, or macOS workers with zero UI overhead.

</td>
<td width="50%" valign="top">

### ⟡ WAN / 5G Sub-Clusters & Roaming
- **Cross-Network Pooling** — Unite LAN, USB-C ADB, Wi-Fi, 5G/LTE hotspots, and overlay VPNs (**Tailscale**, **WireGuard**, **ZeroTier**).
- **Locality-Aware Ordering** — Places the **Home Sub-Cluster** (`<24 ms`) ahead of a contiguous **Away Sub-Cluster** (`≥24 ms`), grouped by subnet so tensors cross the internet only once per token—and skips WAN tiers when local memory suffices.
- **Gossiped Handshake & Failover** — Connecting to one peer discovers its sub-cluster; when UDP heartbeats fade, nodes probe `alternateHosts` over HTTP `/api/mesh/status` and promote reachable IPs.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### ⟡ Mesh Telemetry & P2P Sync
- **Worker Dashboard & Silhouettes** — Live worker status, form-factor silhouettes, and estimated layer-stack placement across peers.
- **Mesh-Wide Naming & Offline Tracking** — Persistent custom device names synced across the cluster, preserving offline visibility when a node sleeps.
- **Direct LAN Model Push** — UDP beacons (`50053`) + `/24` sweeps paired with direct GGUF streaming (`50054`), live `MB/s` progress, and `sync-ack` confirmation.

</td>
<td width="50%" valign="top">

### ⟡ Hermes-Lite Agents & Chug Queue
- **Multi-Step ReAct Loop** — Local and pooled models invoke tools via `<tools>` and `<tool_call>` blocks, halting on `</tool_call>` with duplicate-call guardrails and `<tool_response>` compaction.
- **5 Sandboxed Tools** — `workspace_files`, `web_search`, `web_fetch`, `memory_store` (Hive + `MEMORY.md` sync & startup ingestion), and `shell_exec`.
- **Idle-Aware Chug Queue** — One-shot, recurring (`hourly`, `every_6h`, `daily`), or `watch_workspace` tasks that pause (`PAUSED FOR CHAT`) when you chat and resume when idle.
- **OpenAI Agent Server (`:8080/v1`)** — Connect IDEs or SDKs to `privatelm-agent`, `privatelm-chug-queue`, and `/v1/agent/*`.

</td>
</tr>
</table>

### ◇ Chat Craft & On-Device Mobile
- **Reasoning Effort & Thinking Toggle** — Choose `Off` · `Low` · `Medium` · `High` per turn and reveal or hide `<think>...</think>` traces.
- **Context Compaction (`/compact`)** — Distills long conversations into `<CONTEXT_SUMMARY>` while keeping recent turns intact and clearing KV cache slots.
- **GGUF, LiteRT & Mobile Diffusion** — Separates multi-device GGUF clusters from Android on-device LiteRT bundles, alongside local Stable Diffusion image generation on Android.

---

## ◌ Quick Start

1. Download the build for your devices from [**GitHub Releases**](https://github.com/hoomanostovar/tessera/releases).
2. On the device coordinating inference, open **Mesh Network** and select **Unified Mesh Pool**. On helper devices, select **Passive Worker** (or run the headless Rust daemon).
3. Pair a worker and verify its port check in **Mesh Network**, then select a GGUF model in **Models** and load it on the coordinator.

> **Notes on behavior & trust**
> - A port check confirms the worker's port responded; it does not guarantee the model fits or that `llama.cpp` versions match across peers. The placement view is an estimate—for a first run, start with a small GGUF and one worker.
> - RPC splits a single model across devices; it does not distribute separate chat requests across independent model copies. LiteRT models use Android's on-device runtime instead of the RPC pool.
> - Use RPC and mesh ports only on a trusted network; the RPC protocol does not authenticate peers.

---

<details>
<summary><strong>🛠️ Build from Source (Windows & Android)</strong></summary>

<br />

Use a Flutter SDK with the desktop or Android toolchain installed. The [build workflow](.github/workflows/build-and-release.yml) shows how the repository builds and packages all targets.

### Windows
Install the Visual Studio C++ desktop workload, CMake, and NuGet. From the repository root:

```powershell
flutter pub get
flutter build windows --release
.\scripts\build_desktop_engine.ps1
Copy-Item bin\* build\windows\x64\runner\Release\ -Force
```

This stages the Flutter app and desktop engine together in `build/windows/x64/runner/Release/`. Run the app from that directory with its DLLs and data files. For an NVIDIA build, pass `-Cuda` to the engine script and install a compatible CUDA toolkit.

### Android
Install the Android SDK, NDK, and a JDK. Configure release signing using [android/key.properties.example](android/key.properties.example). If the Stable Diffusion native source directory is empty, fetch the pinned revision used by CI before building:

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

The APK is written to `build/app/outputs/flutter-apk/app-release.apk`. For a private test build without a release key, set `PRIVATELM_ALLOW_DEBUG_RELEASE_SIGNING=true`. A debug-signed APK needs the same signing key as an existing installation to update it in place.

The Android Vulkan build needs host shader tools (installed by the Linux CI job). To build without the `llama.cpp` Vulkan backend, set `PRIVATELM_ANDROID_VULKAN=false` before building; ARM64 builds still include CPU inference and RPC.

</details>

---

<div align="center">

[Architecture & Ports](ARCHITECTURE.md) &nbsp;·&nbsp; [Headless Rust Daemon](crates/privatelm-mesh-daemon/README.md) &nbsp;·&nbsp; [MIT License](LICENSE)

</div>

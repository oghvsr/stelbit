<div align="center">

# AIRFLIES

**Zero-cloud, zero-trust cross-device workspace & user-commanded multi-agent control plane.**  
*Built for everyday Windows PCs and budget Android hardware.*

`Nightly 0.3` · `Closed-Core Showcase` · `Windows × Android` · `Python → Rust`

</div>

---

<img width="1360" height="768" alt="int" src="https://github.com/user-attachments/assets/2f1130d9-9d77-4f6a-b945-47f5cde9cb2d" />


> **Public Repository Notice:** AirFlies' underlying transport, compression, and runtime core remain closed-source during active development. This repository is the public hub for verified hardware benchmarks, architectural principles, security guarantees, and milestone releases.

---

## The Problem

Modern device ecosystems and AI agent platforms share two broken assumptions:

1. **Hardware elitism:** They assume flagship laptops, high-speed 5 GHz networks, and recurring cloud subscriptions—leaving everyday Windows + Android users on constrained networks stuck with slow transfers, browser bloat, and fragmented tools.
2. **Unchecked AI autonomy:** Current agent workflows force users to choose between shipping private files into third-party clouds or giving autonomous agents silent background freedom over local machines.

**AirFlies rejects both.**

---

## Verified Real-Hardware Signal

Everything in AirFlies is tested first on constrained, real-world legacy hardware (older Windows desktops, budget Android tablets/phones, and noisy 2.4 GHz Wi-Fi)—not simulated cloud VMs.

| Dimension | Typical Baseline | AirFlies (`Nightly 0.3` Internal Builds) |
| :--- | :--- | :--- |
| **Cloud Dependency** | Account + remote relay required | **0% — strictly local-first** |
| **Constrained 2.4 GHz Throughput** | ~1.0 MB/s (standard HTTP/TCP) | **2.4× – 5×+ faster** on legacy 20 MHz links |
| **Local Mesh Probe Latency** | High browser/relay overhead | **8.0 ms** verified LAN probe |
| **Media Access** | Wait for full file download | **Instant progressive playback** mid-transfer |
| **Agent Execution Authority** | Silent background autonomy | **100% explicit user-commanded** |

*Engine-level throughput benchmarks and expanded multi-device tests will be published as v0.4 locks.*

---

## What Runs Today (`Nightly 0.3`)

* **OLED-First Native Desktop & Mobile Interface:** Pitch-black monochrome UI built for low-RAM machines with zero external CDN dependencies and custom tactile controls.
* **Zero-Cloud Cross-Device Mesh:** Instant 6-digit pairing, live Mesh Inbox, peer-first cross-device file inspection, real-time device health telemetry, and battery-aware failover.
* **Progressive Local Media Streaming:** Stream audio and video across paired devices without waiting for full transfers to complete.
* **Custom High-Throughput Local Transport:** Purpose-built local delivery layer engineered specifically to overcome noisy 2.4 GHz wireless bottlenecks and scale seamlessly to high-speed wired/5 GHz links.

---

## Next Layer: `Board` (User-Commanded Multi-Agent Playground)

AirFlies is expanding beyond cross-device connectivity into **Board**—a modular multi-agent and sub-agent workspace operating directly across your paired devices:

* **Concurrent Multi-Device Orchestration:** Coordinate scoped AI agents and sub-agents across Windows and Android nodes from one minimal control plane.
* **Strict User Command Gate:** Nothing reads, moves, or executes until you explicitly approve the proposed plan. No hidden telemetry, no uncommanded background loops.
* **End-to-End Device Encryption:** Zero-trust device-to-device security designed for future-safe modular expansion without weakening the local perimeter.

Read the full trust principles in [`SECURITY.md`](SECURITY.md) and upcoming milestones in [`ROADMAP.md`](ROADMAP.md).

---

## Stack & Direction

`Python` · `Rust (core engine migration)` · `Local Networking` · `Zero-Trust Architecture` · `Multi-Agent Control Systems`

---

## Builder

Independently engineered in New Delhi by **Himanshu**.  
[LinkedIn](https://www.linkedin.com/in/himanshu-rai-456082451/) · [X](https://x.com/idlehimanshu)

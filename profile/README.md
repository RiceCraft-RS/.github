<div align="center">
<img src="https://raw.githubusercontent.com/RiceCraft-RS/.github/main/ricecraftlogo.png" width="750" alt="RiceCraft.RS logo">

# RiceCraft.RS

**Powered by Rust. Fueled by Rice.**

An independent Minecraft-compatible ecosystem, developed by **SkyDev**.

![Rust](https://img.shields.io/badge/engine-Rust-dea584?logo=rust)
![Stage](https://img.shields.io/badge/stage-Pre--Alpha-e5b94b)
![Target](https://img.shields.io/badge/target-Minecraft%2026.3-659c35)
![License](https://img.shields.io/badge/engine%20license-AGPL--3.0--or--later-blue)

[Projects](#-the-ecosystem) · [Architecture](#-architecture) · [Roadmap](#-roadmap) · [Licensing](#-licensing)

</div>

---

## 🌾 A different engine. Familiar worlds.

RiceCraft.RS explores a native Rust implementation of Minecraft-compatible clients and servers, with a shared multicore engine, interoperable networking and a future modding ecosystem. We aim to measure performance rather than promise it.

> **Current focus:** RCC, the native client. Server, proxy and native protocol development are future milestones, not released features.

## 🍚 The ecosystem

| Component | Purpose | Stage |
| :--- | :--- | :--- |
| **RCC** | RiceCraft.RS Client | In development |
| **MC-RS** | Shared native Rust engine | In development |
| **MCVerRS** | Local resource preparation and patch packages | In development |
| **RCS** | RiceCraft.RS Server Edition | Planned |
| **RSP** | RiceServerProxy, a planned Velocity fork | Planned |
| **RCNP** | RiceCraft native protocol (working name) | Proposed |
| **ModLoader.rs / Mod.rs** | Optional mod loader and SDK | Planned |
| **RiceCraftPlugin** | Built-in server plugin ecosystem | Planned |
| **RCPCompiler** | Java plugin conversion tooling | Planned |

## 🦀 Architecture

```mermaid
flowchart TD
    RCC["RiceCraft Client (RCC)"] --> NET["Java protocol / future RCNP"]
    VAN["Minecraft Java Client"] --> NET
    NET --> RSP["RiceServerProxy (planned)"]
    NET --> RCS["RiceCraft Server (planned)"]
    RSP --> RCS
    RSP --> JAVA["Java-compatible servers"]
    RCC --> CORE["MC-RS shared engine"]
    RCS --> CORE
    MVRS["MCVerRS / PatchEngine"] --> RCC
    MOD["Optional ModLoader.rs"] -.-> RCC
    PLUG["RiceCraftPlugin"] -.-> RCS
```

### Client

Native rendering, local resource preparation, Minecraft Java networking, adaptive scheduling and playable multiplayer are the primary goals. Original game resources are obtained from a legally acquired local installation, not bundled with releases.

### Server and networking

RCS is planned as a Linux-first native server with regionized scheduling, familiar configuration files, optional Java compatibility, and Velocity interoperability. Paper/Folia plugin support and Fabric/Forge/NeoForge mod support are research goals. RSP and RCNP are intended to enable optimized communication across RiceCraft components while retaining Java protocol compatibility.

### Package formats

| Extension | Format | Intended use |
| :--- | :--- | :--- |
| `.mvrs` | MCVerRS | Version and resource patch packages |
| `.mrs` | Mod.rs | Native mods |
| `.rcp` | RiceCraftPlugin | Native server plugins |
| `.rcpj` | RiceCraftPlugin-Jar | Prepared or compiled Java plugins |

## 🗺️ Roadmap

- [x] Initial architecture research and scheduler prototype
- [ ] Native client foundation and resource patching
- [ ] Native world rendering and authenticated multiplayer
- [ ] Playable RCC Alpha and reproducible benchmarks
- [ ] Expanded client compatibility and integrated simulation
- [ ] RCS, RSP and native networking
- [ ] Modding and plugin ecosystem

## 📜 Licensing

Original engine source is intended to be published under **AGPL-3.0-or-later**. Third-party code retains its applicable licenses and attribution. Each repository will document its own licensing. Public source publication is subject to provenance and release review.

RiceCraft does not redistribute proprietary Minecraft game resources. Compatibility and performance are experimental until independently verified.

---

<div align="center">

**Developed by SkyDev · Est. 2026**

NOT AN OFFICIAL MINECRAFT PRODUCT. NOT APPROVED BY OR ASSOCIATED WITH MOJANG OR MICROSOFT.

🌾 **Powered by Rust. Fueled by Rice.** 🦀

</div>

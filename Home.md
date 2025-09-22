# Welcome to the AimDB Wiki 🚀

> **One codebase. Any hardware. Always in sync.**

Welcome to the official documentation for AimDB - the async, in-memory database that keeps state and streams consistent across MCU → edge → cloud without brokers, glue code or vendor lock-in.

---

## 🎯 What is AimDB?

AimDB is a revolutionary data layer designed for modern edge and IoT applications. It provides:

- **⚡ Sub-50ms reactivity** with lock-free ring buffers and async transforms
- **🌐 Universal compatibility** across MCUs, edge devices and cloud infrastructure  
- **🔌 Protocol-agnostic bridges** for MQTT, Kafka, DDS and more
- **🦀 Rust-powered** with `no_std` support and swappable async runtimes
- **🔄 Unified data layer** - eliminates custom sync scripts and integration glue code

---

## 📖 Documentation Structure

### 🚀 **Getting Started**
| Page | Status | Description |
|------|--------|-------------|
| [Installation Guide](Installation) | *Coming Soon* | Step-by-step installation instructions |
| [Quick Start Tutorial](Quick-Start) | *Coming Soon* | Your first AimDB application in 15 minutes |
| [Configuration Guide](Configuration) | *Coming Soon* | Runtime and deployment configuration |

### 🏗️ **Architecture & Design**
| Page | Status | Description |
|------|--------|-------------|
| [System Architecture](Architecture) | *Coming Soon* | Core design principles and components |
| [Data Flow & Ring Buffers](Data-Flow) | *Coming Soon* | How data moves through the system |
| [Async Runtime Integration](Async-Runtimes) | *Coming Soon* | Embassy, Tokio and async-std support |

### 🔌 **Platform Support**
| Page | Status | Description |
|------|--------|-------------|
| [MCU & Embedded Support](MCU-Support) | *Coming Soon* | Microcontroller deployment guide |
| [Edge Device Deployment](Edge-Deployment) | *Coming Soon* | Linux and embedded Linux setup |
| [Cloud Integration](Cloud-Integration) | *Coming Soon* | Container and VM deployment |

### 🌐 **Protocol Bridges**
| Page | Status | Description |
|------|--------|-------------|
| [MQTT Bridge](MQTT-Bridge) | *Coming Soon* | MQTT broker integration |
| [Kafka Connector](Kafka-Connector) | *Coming Soon* | Apache Kafka streaming |
| [DDS Integration](DDS-Integration) | *Coming Soon* | Data Distribution Service |
| [gRPC Bridge](gRPC-Bridge) | *Coming Soon* | gRPC service integration |

### 🛠️ **Development**
| Page | Status | Description |
|------|--------|-------------|
| [Contributing Guidelines](Contributing) | *Coming Soon* | How to contribute to AimDB |
| [Development Setup](Development-Setup) | *Coming Soon* | Local development environment |
| [Testing & Benchmarks](Testing) | *Coming Soon* | Running tests and performance metrics |
| [Release Process](Release-Process) | *Coming Soon* | How releases are managed |

### 📚 **Examples & Tutorials**
| Page | Status | Description |
|------|--------|-------------|
| [Example Projects](Examples) | *Coming Soon* | Real-world usage examples |
| [Hardware Compatibility Matrix](Hardware-Matrix) | *Coming Soon* | Tested hardware platforms |
| [Performance Benchmarks](Benchmarks) | *Coming Soon* | Latency and throughput metrics |
| [Migration Guides](Migration) | *Coming Soon* | Moving from other solutions |

---

## 🌟 Key Features

### **Lock-Free Performance**
- Zero-copy data structures
- Sub-50ms end-to-end latency
- Millions of operations per second

### **Universal Deployment**
- **MCUs**: ARM Cortex-M, RISC-V
- **Edge**: Raspberry Pi, industrial gateways
- **Cloud**: Kubernetes, Docker, bare metal

### **Protocol Flexibility**
- MQTT 3.1.1/5.0 support
- Apache Kafka integration
- DDS Real-Time Systems
- Custom protocol adapters

### **Developer Experience**
- Type-safe Rust APIs
- Async/await throughout
- Comprehensive error handling
- Hot-reload configuration

---

## 🤝 Community & Support

### 💬 **Get Help**
- **Discussions**: [GitHub Discussions](https://github.com/aimdb-dev/aimdb/discussions) - Q&A, ideas, showcases
- **Issues**: [Bug Reports](https://github.com/aimdb-dev/aimdb/issues) - Bug reports and feature requests
- **Website**: [aimdb.dev](https://aimdb.dev) - Official project website

### 🛠️ **Contribute**
- **Code**: Submit PRs for features, fixes and improvements
- **Documentation**: Help expand this wiki
- **Testing**: Try AimDB on different hardware
- **Examples**: Share your use cases and projects

---

## 🛣️ Project Roadmap

### **Phase 1: Foundation** *(Current)*
- ✅ Core async data layer
- 🧪 Embassy MCU runtime integration
- 🔄 Basic protocol bridges (MQTT, Kafka)

### **Phase 2: Expansion** *(Q4 2025)*
- 📊 Observability and metrics
- 🔐 Identity and access control
- 🌐 Additional protocol support
- 📚 Comprehensive documentation

### **Phase 3: Ecosystem** *(2026)*
- 🔌 Plugin architecture
- 📦 Package registry
- 🎯 Industry-specific solutions
- 🏢 Enterprise features

---

## 📄 License & Legal

AimDB is open source software licensed under the [Apache License 2.0](https://github.com/aimdb-dev/aimdb/blob/main/LICENSE).

**What this means:**
- ✅ Commercial use allowed
- ✅ Modification allowed
- ✅ Distribution allowed
- ✅ Patent grants included
- ✅ Private use allowed

---

*📝 **Wiki Status**: This wiki is actively being developed. Pages marked "Coming Soon" will be added as features become available. Last updated: September 22, 2025*

---

**🚀 Ready to get started?** Check out our [Quick Start Guide](Quick-Start) or join the [community discussion](https://github.com/aimdb-dev/aimdb/discussions)!

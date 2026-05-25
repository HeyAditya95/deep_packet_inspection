<div align="center">

# 🔍 go-dpi-engine

**A concurrent Deep Packet Inspection engine written in idiomatic Go**

[![Go Version](https://img.shields.io/badge/Go-1.21+-00ADD8?style=flat&logo=go)](https://golang.org)
[![License](https://img.shields.io/badge/license-MIT-green?style=flat)](LICENSE)
[![Build](https://img.shields.io/badge/build-passing-brightgreen?style=flat)]()
[![Zero CGO](https://img.shields.io/badge/CGO-free-blue?style=flat)]()

Reads `.pcap` network captures, classifies flows by application (YouTube, TikTok, Netflix…),
extracts **TLS SNI from encrypted traffic**, enforces blocking rules, and writes a filtered output `.pcap` —
all through a lock-free multi-goroutine pipeline.

[Features](#-features) • [Quick Start](#-quick-start) • [Architecture](#-architecture) • [How It Works](#-how-tls-sni-extraction-works) • [Extending](#-extending)

</div>

---

## 📸 Sample Output

```
╔════════════════════════════════════════════════════════════╗
║              DPI ENGINE — PROCESSING REPORT                ║
╠════════════════════════════════════════════════════════════╣
║  Total packets read:                                    20  ║
║  Packets processed (IP):                                20  ║
╠════════════════════════════════════════════════════════════╣
║  Forwarded:                                             16  ║
║  Dropped:                                                4  ║
╠════════════════════════════════════════════════════════════╣
║                     WORKER STATISTICS                      ║
╠════════════════════════════════════════════════════════════╣
║  Worker 0    processed: 2       fwd: 2       drop: 0       ║
║  Worker 1    processed: 12      fwd: 10      drop: 2       ║
║  Worker 2    processed: 2       fwd: 2       drop: 0       ║
║  Worker 3    processed: 4       fwd: 2       drop: 2       ║
╠════════════════════════════════════════════════════════════╣
║                   APPLICATION BREAKDOWN                    ║
╠════════════════════════════════════════════════════════════╣
║  YouTube             2   10.0%  ██            (BLOCKED)    ║
║  Facebook            1    5.0%  █                          ║
║  Twitter             1    5.0%  █                          ║
║  GitHub              1    5.0%  █                          ║
║  Netflix             1    5.0%  █                          ║
║  Google              1    5.0%  █                          ║
╠════════════════════════════════════════════════════════════╣
║                  DETECTED SNIs / DOMAINS                   ║
╠════════════════════════════════════════════════════════════╣
║  github.com                          → GitHub              ║
║  twitter.com                         → Twitter             ║
║  www.facebook.com                    → Facebook            ║
║  www.google.com                      → Google              ║
║  www.instagram.com                   → Instagram           ║
║  www.netflix.com                     → Netflix             ║
║  www.youtube.com                     → YouTube             ║
╚════════════════════════════════════════════════════════════╝
[Output] Written to: filtered.pcap
```

---

## ✨ Features

| Feature | Details |
|---|---|
| 🚫 **Zero CGO** | Pure Go PCAP reader/writer — no libpcap, cross-compiles anywhere |
| 🔐 **TLS SNI Extraction** | Reads the domain name from ClientHello *before* encryption kicks in |
| 🌐 **HTTP Host Extraction** | Classifies plain HTTP traffic via `Host:` header parsing |
| 🔒 **Flow-based Blocking** | Once a connection matches a rule, every subsequent packet is dropped |
| ⚡ **Concurrent Pipeline** | Goroutine fan-out with consistent hashing — per-flow state is lock-free |
| 📊 **Rich Terminal Report** | App breakdown, per-worker stats, all detected SNIs with ASCII chart |
| 🛠️ **Multiple Rule Types** | Block by source IP, app type, or domain substring — stackable and repeatable |

---

## 🚀 Quick Start

### Prerequisites

- Go 1.21+
- Python 3 (for generating test captures)

### Installation

```bash
# Clone the repo
git clone https://github.com/yourusername/go-dpi-engine
cd go-dpi-engine

# Download dependencies
go mod tidy
```

### Run

```bash
# Step 1 — generate a synthetic test capture (no Wireshark needed)
python3 scripts/generate_test_pcap.py

# Step 2 — run the DPI engine
go run ./cmd/dpi \
  -in  test_input.pcap \
  -out filtered.pcap   \
  -block-app YouTube   \
  -block-ip  192.168.1.50

# Or just use make
make run
```

### Build a binary

```bash
make build
./dpi -in capture.pcap -out filtered.pcap -block-app TikTok
```

---

## 🎛️ CLI Flags

```
Usage: dpi -in <file.pcap> [flags]

Flags:
  -in            string   Input .pcap file (required)
  -out           string   Output filtered .pcap (default: output.pcap)
  -workers       int      Number of Fast Path goroutines (default: 4)
  -block-app     string   Block by app name — repeatable
  -block-ip      string   Block by source IPv4 — repeatable
  -block-domain  string   Block by SNI substring — repeatable
```

**Valid app names:** `youtube` `facebook` `twitter` `tiktok` `instagram` `netflix` `github` `google` `http` `https` `dns`

**Examples:**

```bash
# Block multiple apps
./dpi -in cap.pcap -out out.pcap -block-app YouTube -block-app TikTok

# Block a specific IP
./dpi -in cap.pcap -out out.pcap -block-ip 192.168.1.50

# Block by domain substring (catches all subdomains)
./dpi -in cap.pcap -out out.pcap -block-domain tiktok -block-domain bytedance

# Combine all three rule types
./dpi -in cap.pcap -out out.pcap \
  -block-app Netflix \
  -block-ip 10.0.0.5 \
  -block-domain doubleclick
```

---

## 🏗️ Architecture

The engine is a **staged pipeline** — each stage is a goroutine communicating via buffered channels. No shared mutable state between workers.

```
┌─────────────────────────────────────────────────────────┐
│                      PIPELINE                           │
│                                                         │
│   Reader ──► packetsCh ──► Load Balancer                │
│                               │                         │
│                  hash(5-tuple) % N workers              │
│                               │                         │
│                 ┌─────────────┼─────────────┐           │
│                 ▼             ▼             ▼           │
│              FP[0]          FP[1]         FP[N]         │
│           (flow table)   (flow table)  (flow table)     │
│                 │             │             │           │
│                 └─────────────┼─────────────┘           │
│                               ▼                         │
│                          forwardCh                      │
│                               │                         │
│                          Output Writer                  │
│                               │                         │
│                          filtered.pcap                  │
└─────────────────────────────────────────────────────────┘
```

**Why consistent hashing?**
All packets of the same TCP/UDP connection always route to the **same worker**. This means each worker can maintain its own flow table without any mutex — no lock contention at all.

---

## 📁 Project Structure

```
go-dpi-engine/
│
├── cmd/
│   └── dpi/
│       └── main.go              # Entry point — CLI flags, pipeline wiring, report
│
├── internal/
│   ├── parser/
│   │   ├── types.go             # Core types: FiveTuple, AppType, Flow, Packet
│   │   ├── pcap.go              # Pure-Go PCAP reader + writer (no libpcap)
│   │   └── packet.go            # Ethernet → IPv4 → TCP/UDP header parser
│   │
│   ├── sni/
│   │   └── sni.go               # TLS ClientHello SNI + HTTP Host: extraction
│   │
│   ├── rules/
│   │   └── rules.go             # Thread-safe blocking rule manager
│   │
│   ├── flow/
│   │   └── flow.go              # Per-worker connection state table
│   │
│   └── worker/
│       └── worker.go            # Fast Path goroutine — DPI + blocking logic
│
├── scripts/
│   └── generate_test_pcap.py    # Synthetic PCAP generator (Python 3, no deps)
│
├── go.mod
├── Makefile
└── README.md
```

---

## 🔐 How TLS SNI Extraction Works

HTTPS traffic is encrypted — but the **domain name leaks in plaintext** during the TLS handshake. Every browser sends a `ClientHello` before encryption is established, and it includes the SNI (Server Name Indication) extension so the server knows which certificate to use.

```
Client                              Server
  │                                   │
  │──── TLS ClientHello ─────────────►│
  │       └── SNI: "www.youtube.com"  │  ← plaintext! extracted here
  │                                   │
  │◄─── TLS ServerHello ──────────────│
  │       └── Certificate             │
  │                                   │
  │══════ encrypted from here ════════│
```

The engine parses this directly from raw bytes — no TLS library needed:

```
TLS Record Header  (5 bytes)   → Content-Type=0x16, Version, Length
Handshake Header   (4 bytes)   → Type=0x01 (ClientHello), Length
ClientHello Body               → Version, Random, SessionID, CipherSuites...
Extensions                     → Walk until type=0x0000 (SNI)
SNI Extension                  → NameType=0x00, NameLength, Hostname ✓
```

---

## 🧪 Running Tests

```bash
# Unit tests
go test ./...

# With race detector (recommended before committing)
go test -race ./...

# Verbose
go test -v ./...
```

---

## 🔧 Extending

### Add new app signatures

Open `internal/parser/types.go` and add entries to the `SNIToAppType` function:

```go
{"twitch",   AppTwitch},
{"discord",  AppDiscord},
{"spotify",  AppSpotify},
{"telegram", AppTelegram},
```

### Add live packet capture

The entire pipeline reads from a `chan *Packet`. Swap the file reader for a live capture source and nothing else changes:

```go
// swap pcap.Open() for live capture using gopacket
handle, _ := pcap.OpenLive("eth0", 65535, true, pcap.BlockForever)
packetSource := gopacket.NewPacketSource(handle, handle.LinkType())
for pkt := range packetSource.Packets() {
    packetsCh <- convertToInternalPacket(pkt)
}
```

### Add a web dashboard

Spin up a `net/http` goroutine alongside the pipeline and stream stats over WebSocket — the worker stats are already collected per-goroutine, just expose them.

---

## ⚖️ C++ vs Go — What Changed

This project is a Go re-architecture of [perryvegehan/Packet_analyzer](https://github.com/perryvegehan/Packet_analyzer).

| Concern | C++ Original | This (Go) |
|---|---|---|
| Thread management | Manual `std::thread` + lifecycle | Goroutines — `go func(){}` |
| Thread-safe queue | 100+ lines of `TSQueue` with `mutex` + `condition_variable` | Native buffered channel |
| Byte order conversion | `ntohs()` / `ntohl()` raw pointer arithmetic | `encoding/binary` with bounds checking |
| PCAP dependency | Requires libpcap on build machine | Zero CGO — pure Go, cross-compiles anywhere |
| Race detection | Manual / Valgrind | Built-in: `go test -race` |
| Code volume (pipeline) | ~400 lines across 3 files | ~80 lines in `main.go` |

---

## 📄 License

MIT — free to use, modify, and distribute.

---

<div align="center">
Built with Go • Inspired by the original C++ implementation
</div>

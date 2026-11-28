# 🔍 PyPortScan: TCP Port Scanner & Service Responsiveness Checker

A lightweight, multithreaded TCP connect scanner written in pure Python (standard library only). It audits a target host's ports, classifies each one as **Open**, **Closed**, or **Filtered**, and checks whether open services actually respond by grabbing banners and measuring connection latency.

> ⚠️ **Authorized use only.** Scan only systems you own or have explicit written permission to test. Unauthorized port scanning may violate laws such as the CFAA (US), the Computer Misuse Act (UK), or the IT Act 2000 (India). 



## ✨ Features

- Full TCP three-way handshake scanning (`connect()` scan, no root required)
- Three-state classification: **OPEN / CLOSED / FILTERED**
- Configurable per-port **timeout** and **thread count**
- **Service responsiveness check**: banner grab (HTTP ports get a `HEAD` probe), flagged `yes` or `no (silent)`
- Connection **latency** measurement (ms)
- Flexible port syntax: `22`, `1-1024`, `22,80,443,8000-8100`
- Hostname resolution + input validation + clean error messages
- Optional **JSON export** for reporting or pipelines
- Zero dependencies (only `socket`, `argparse`, `concurrent.futures`, etc.)

## 🧠 How It Works

For every port, the scanner calls `socket.connect_ex()` with a timeout and interprets the result:

| Observed behavior | Meaning | State |
|---|---|---|
| Handshake completes (`SYN → SYN/ACK → ACK`) | A service is listening | **OPEN** |
| `ECONNREFUSED` (host replied with `RST`) | Host reachable, nothing listening | **CLOSED** |
| Timeout, `EHOSTUNREACH`, `ENETUNREACH` | Packets dropped or blocked (firewall/ACL) | **FILTERED** |

For **open** ports, the scanner then reads up to 256 bytes (sending `HEAD / HTTP/1.0` first on common HTTP ports). If data comes back, the service is marked responsive. If the port accepts connections but stays silent, it's marked `no (silent)`, which is a useful signal for hung or non-banner services.

> **Implementation note:** when a socket timeout expires, `connect_ex()` returns `EAGAIN` (errno 11) instead of raising `socket.timeout`. This is handled explicitly so timeouts are correctly reported as FILTERED.

## 📦 Installation

```bash
git clone https://github.com/<your-username>/pyportscan.git
cd pyportscan
python3 --version   # requires Python 3.9+
```

No `pip install` needed.

## 🚀 Usage

```bash
python3 portscanner.py <target> -p <ports> [options]
```

| Option | Description | Default |
|---|---|---|
| `target` | IP address or hostname (prompted if omitted) | – |
| `-p, --ports` | Ports/ranges, e.g. `1-1024` or `22,80,443` (prompted if omitted) | – |
| `-t, --timeout` | Per-port timeout in seconds | `1.0` |
| `-w, --workers` | Concurrent threads | `100` |
| `--no-banner` | Skip banner grabbing / responsiveness check | off |
| `--show-all` | Also list closed and filtered ports in the table | off* |
| `-o, --output` | Save results to a JSON file | – |

\*Tables with ≤30 ports always show every state; larger scans show open ports and summarize the rest.

### Examples

```bash
# Scan specific ports
python3 portscanner.py 127.0.0.1 -p 22,80,443,8080

# Scan the first 1024 ports with a 0.5s timeout and export JSON
python3 portscanner.py 192.168.1.10 -p 1-1024 -t 0.5 -o results.json

# Interactive mode (prompts for target and ports)
python3 portscanner.py
```

## 🧪 Reproducible Demo (Safe, Local)

`test_listeners.py` starts dummy services on localhost so you can see all three states without touching any third-party system:

| Port | Behavior | Expected result |
|---|---|---|
| 2222 | Sends a fake SSH banner | OPEN, responsive |
| 8080 | Replies to HTTP `HEAD` | OPEN, responsive |
| 9000 | Accepts, never sends data | OPEN, silent |
| 7000 | Full accept queue (SYNs dropped, simulating a firewall `DROP`) | FILTERED |
| anything else | Nothing listening | CLOSED |

```bash
# Terminal 1
python3 test_listeners.py

# Terminal 2
python3 portscanner.py 127.0.0.1 -p 22,2222,7000,8080,9000,8443
```

### Output

<img width="1459" height="943" alt="pic1" src="https://github.com/user-attachments/assets/aa669268-4af4-4d87-a01c-f16e7fdee059" />


Summary
-------
Open: 3   Closed: 2   Filtered: 1   Total: 6
Scan completed in 1.00s
```

Full logs, including a 10,000-port sweep and error-handling runs, are in [`logs/execution_log.txt`](logs/execution_log.txt), with machine-readable output in [`logs/scan_results.json`](logs/scan_results.json).



## ⚖️ Limitations & Design Trade-offs

- **Connect scan, not SYN scan.** It completes the full handshake, so it needs no privileges but is **noisier** and easily logged by IDS/firewalls. Tools like Nmap (`-sS`) use half-open scans via raw sockets.
- **TCP only, IPv4 only.** No UDP or IPv6 support yet.
- **"Filtered" is an inference.** A timeout can also mean a slow or overloaded host; try raising `-t` to confirm.
- Banner grabbing is intentionally minimal (passive read plus one HTTP probe); it is not full service/version fingerprinting.

## 🗺️ Roadmap

- [ ] IPv6 and CIDR range support (`192.168.1.0/24`)
- [ ] UDP scanning with protocol-specific probes
- [ ] TLS handshake inspection (certificate subject, expiry, protocol version)
- [ ] CSV / HTML report output
- [ ] Rate limiting and randomized port order
- [ ] Raw-socket SYN scan mode (Scapy)
- [ ] C++ port using POSIX sockets and `poll()` for comparison

## 📚 What I Learned

- TCP state behavior (SYN / SYN-ACK / RST) and how it maps to open/closed/filtered
- Socket programming and timeout/error semantics (including the `connect_ex` + `EAGAIN` quirk)
- Concurrency with thread pools and the speed/accuracy trade-off
- Responsible, ethical scanning practices and scoping

Author-
Linkedin- www.linkedin.com/in/bhavani-k-692a463a0

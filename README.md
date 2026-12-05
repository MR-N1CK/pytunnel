<p align="center"><img src="docs/cover.svg" alt="PyTunnel reverse tunnel research cover" width="100%"></p>

**Media guide:** No real interface recording is published yet. The cover is an editorial project graphic. A future demo should show a local lab endpoint, tunnel connection, one inspected request, and its response, with tokens and hostnames sanitized.

# 🚇 PyTunnel — Reverse Tunnel, SOCKS5 Pivot & HTTP Request Inspector

[![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![AsyncIO](https://img.shields.io/badge/Transport-AsyncIO%20%7C%20WebSockets-FF6F00?style=for-the-badge)](https://docs.python.org/3/library/asyncio.html)
[![Capabilities](https://img.shields.io/badge/Mode-HTTP%20%7C%20SOCKS5%20%7C%20UDP-4CAF50?style=for-the-badge)](#architecture)
[![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](LICENSE)

> [!NOTE]
> **Repository Scope:** This repository hosts the **architecture, capabilities, and documentation showcase** for **PyTunnel v2.1**. Source code is maintained privately for authorized security testing and lab infrastructure use.

**PyTunnel** is a self-hosted asynchronous reverse-tunneling gateway with dynamic subdomain routing, per-user access control, **UDP and SOCKS5 pivoting**, and a live **HTTP request inspector with one-click replay**—designed for exposing local web/API test targets, webhook receivers, and isolated lab services behind NAT or firewalls during authorized VAPT engagements.

---

## ⚡ Core Capabilities

- **WebSocket Reverse Tunneling:** Outbound client-initiated WebSocket connections expose local services through NAT and restrictive egress firewalls without router port forwarding.
- **Dynamic Subdomain Routing:** Maps multiple local ports/services simultaneously to clean wildcard endpoints (e.g., `api.tunnel.example.internal`, `app.tunnel.example.internal`).
- **Live HTTP Request Inspector & Replay:** Captures full HTTP requests and responses passing through the gateway for live inspection, header analysis, and one-click replay—supporting Web and API security validation workflows.
- **SOCKS5 & UDP Pivoting:** Multiplexes TCP/UDP streams and SOCKS5 proxy traffic over the encrypted tunnel for authorized internal network and lab pivoting.
- **Per-User Access Control:** Secret token handshake, per-subdomain access gating, and session isolation for multi-operator lab environments.

---

## 🏗️ Architecture

```mermaid
flowchart LR
    subgraph Tester["Authorized Operator / Reviewer"]
        CLIENT["HTTPS / API Client"]
        INSPECT["Live Request Inspector & Replay UI"]
    end

    subgraph Gateway["PyTunnel Cloud Gateway"]
        ROUTER["Wildcard Subdomain Router"]
        WS_HUB["AsyncIO WebSocket Tunnel Hub"]
        SOCKS["SOCKS5 / UDP Multiplexer"]
    end

    subgraph LocalLab["Local Test Environment (Behind NAT)"]
        AGENT["PyTunnel Client"]
        APP["Local Web App / REST API (:8000)"]
    end

    CLIENT -->|"HTTPS Request"| ROUTER
    ROUTER --> INSPECT
    ROUTER <-->|"Tunnel Stream"| WS_HUB
    WS_HUB <-->|"Outbound WSS + Auth Token"| AGENT
    AGENT <-->|"Local Forward"| APP
    SOCKS <-->|"Pivoted Traffic"| AGENT
```

---

## 💻 CLI Workflow Overview

```text
Server Mode:
  pytunnel server --port 8443 --domain tunnel.example.internal --token <AUTH_TOKEN>

Client Mode (Expose Local Web/API Service):
  pytunnel client --server wss://tunnel.example.internal:8443 --local 127.0.0.1:8000 --subdomain api-lab

Client Mode (Authorized SOCKS5 Pivot):
  pytunnel client --server wss://tunnel.example.internal:8443 --socks5 127.0.0.1:1080
```

---

## ⚖️ Legal & Ethical Policy

**PyTunnel** is built strictly for **authorized penetration testing laboratories, local API/webhook testing, and environments owned or explicitly authorized in writing**. Unauthorized tunneling or infrastructure proxying is prohibited.

**Author:** Prince Gaur ([LinkedIn](https://www.linkedin.com/in/mr-n1ck/) · [GitHub](https://github.com/Mr-N1ck))

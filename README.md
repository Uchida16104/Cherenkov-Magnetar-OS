# Cherenkov-Magnetar OS (`cherenkov-magnetar-os`)

**Cherenkov-Magnetar OS** is a zero-build, codeless-first, attribute-driven browser Operating System and Deep Packet Security Telemetry environment encapsulated strictly within two files (`index.html` and `README.md`).

Named after **Cherenkov radiation** (electromagnetic radiation emitted when a charged particle traverses a dielectric medium faster than the phase velocity of light in that medium) and **Magnetars** (neutron stars with ultra-powerful magnetic fields), the system unifies reactive hypermedia paradigms, WebAssembly/SQL compute engines, WebGL2 particle physics rendering, hardware-backed Web Crypto enclaves, and real-time L2–L7 deep packet inspection.

---

## Key Architectural Pillars

### 1. Strict Two-File Zero-Build Portability
- **`cherenkov-magnetar-os/index.html`**: Self-contained application kernel declarative in `id`, `class`, `data-*`, `<link href>`, and `<script src>` declarations—requiring zero bundlers (`Vite`, `Webpack`, `Rollup`), zero `node_modules`, and zero compilation steps.
- **`cherenkov-magnetar-os/README.md`**: Complete architectural specification, security model, and operational guide.

### 2. Codeless Reactive & Hypermedia UI Layer
- **Hypermedia & Declarative Reactivity**: Integrates `HTMX` (with WebSocket, SSE, and Preload extensions), `Alpine.js` (`Persist`, `Collapse`, `Focus`, `Intersect`, `Mask`, `Morph`, `Anchor`), `_hyperscript`, `Petite-Vue`, `Vue 3`, and `Turbo`.
- **Multi-Theme & Atomic Styling**: Combines `Tailwind CSS`, `UnoCSS Runtime`, `daisyUI`, `Open Props`, `Animate.css`, `Hover.css`, `AOS`, `Iconify`, `Lucide`, `Font Awesome`, and `Tabler Icons`.
- **5 Dynamic Chromatic Palettes**:
  1. `Magnetar Void` (Deep Space Dark Mode)
  2. `Cherenkov Solar` (High-Clarity Light Mode)
  3. `Supernova Crimson` (Red-Shift High-Contrast)
  4. `Baryon Emerald` (Matrix/Bio-Telemetry)
  5. `Pulsar Amethyst` (Ultraviolet Quantum)
- **Instant Bilingual Switching (`EN` / `JA`)**: Synchronized across `localStorage` and `BroadcastChannel API` for real-time multi-tab state replication without page reloads.

### 3. Deep Packet Inspection (DPI), IDS/XDR & Binary Dissection
- **Real-Time Telemetry & ECharts Visualization**: Live throughput (Mbps) and anomaly risk scoring across `HTTP/3 QUIC`, `gRPC / TLS 1.3`, `WebTransport`, `DNS-over-HTTPS`, `WSS`, and `IPFIX / NetFlow`.
- **Wire Serialization & Hex/Frame Dissector**: Inspects `Protocol Buffers`, `Apache Arrow`, `MessagePack`, `FlatBuffers`, `CBOR`, and `Apache Avro` frames alongside `Zeek`, `Suricata`, `eBPF XDP`, `YARA`, `Sigma`, `Falco`, and `Wazuh` rules.
- **In-Browser SQLite / WASM Query Console**: Run live SQL aggregations (`sql.js` WebAssembly with automatic JS fallback) directly over captured packet buffers.

### 4. Zero-Trust Hardening & Web Crypto Enclave
- **SubtleCrypto Hardware Operations**: Client-side CSPRNG entropy generation (`crypto.getRandomValues`), `SHA-384` / `SHA-256` cryptographic hashing, and `AES-256-GCM` ephemeral key rotation.
- **Defense-in-Depth**: Enforces Content Security Policy (`CSP`), `DOMPurify` sanitization, and multi-tab state isolation.

---

## Quick Start & Execution

1. **Direct Browser Execution**: Open `cherenkov-magnetar-os/index.html` directly in any modern browser (Chrome, Edge, Firefox, Safari) or serve via any static HTTP server:
   ```bash
   npx serve cherenkov-magnetar-os
   # or
   python3 -m http.server 8080 --directory cherenkov-magnetar-os
   ```
2. **Switch Themes & Languages**: Use the top-right OS Kernel Command Bar to toggle between the 5 color themes (`Magnetar Void`, `Cherenkov Solar`, `Supernova Crimson`, `Baryon Emerald`, `Pulsar Amethyst`), switch between **English (`EN`)** and **Japanese (`日本語`)**, or toggle the **Three.js WebGL2 Cherenkov background**.
3. **Simulate Security Anomalies**: Click **Simulate Anomaly** (`異常トラフィック模擬`) in the Deep Packet workbench to inject high-severity `JA4+` C2 or `HTTP/2 Rapid Reset` frames and inspect their L2–L7 hex dumps and SQL telemetry aggregations.
# MARL-MANET: Multi-Agent Reinforcement Learning for ECM-Resilient Tactical Mesh Networks

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Status](https://img.shields.io/badge/status-active-brightgreen.svg)
![HTML5](https://img.shields.io/badge/built%20with-HTML5%20%7C%20Canvas%20%7C%20JavaScript-orange.svg)

An interactive browser-based simulation testbed for evaluating **Multi-Agent Reinforcement Learning (MARL)** approaches to Electronic Counter-Measure (ECM) resilient routing in **Mobile Ad-hoc Networks (MANETs)**.

The testbed allows users to deploy mesh network topologies, place ECM jammers, and visually compare three routing paradigms side-by-side — demonstrating how MARL-optimized routing outperforms static and dynamic baselines under electronic warfare conditions.

<p align="center">
  <img src="assets/screenshot.png" alt="MARL-MANET Testbed Screenshot" width="900">
</p>

---

## Key Features

- **Three Routing Scenarios with Visible Differences:**
  - **Static Routing** — Shortest path through all links including jammed ones. Packets hit jammers and get disrupted with visual spark effects. No adaptation.
  - **Dynamic Routing** — Avoids jammed links reactively but still vulnerable to congestion bottlenecks. Simple hop-count optimization.
  - **MARL Routing** — Policy-weighted routing considering congestion load, jammer proximity safety margins, relay node quality, and distance heuristics. Finds optimal routes, not just shortest.

- **Interactive Mesh Topology:**
  - Deploy 15 / 30 / 45 tank nodes in formation patterns
  - Drag any node to reshape the mesh in real-time
  - Add/remove nodes and ECM jammers with click
  - Right-click to remove nodes or jammers
  - Full many-to-many mesh connectivity within communication range

- **ECM Jammer Simulation:**
  - Place jammers anywhere on the battlefield
  - Visual jammer interference zones with pulsing radius
  - Links within jammer radius are marked as disrupted
  - Static routing blindly sends through jammed links (showing failure)
  - MARL routing maintains safety buffer around jammer zones

- **Real-time Metrics & Comparison:**
  - Live PDR, Latency, Hop Count, Throughput, Resilience scores
  - Bottleneck severity gauge
  - One-click **"Compare All 3 Scenarios"** — runs identical transmission through all three routing engines and displays color-coded comparison table (green = best, red = worst)
  - System log with timestamped routing decisions

- **Ambient Data Flow:** Constant particle animation along mesh links showing the network is always alive and transmitting

---

## How It Works

### Routing Engine

Each scenario uses a modified Dijkstra's algorithm with different edge-weight functions:

| Scenario | Jammed Links | Weight Function | Behavior |
|----------|-------------|-----------------|----------|
| **Static** | Included (routes through them) | `w = 1` (hop count only) | Packets hit jammers, get disrupted, high loss |
| **Dynamic** | Excluded | `w = 1` (hop count only) | Avoids jammers but ignores congestion |
| **MARL** | Excluded + safety margin | `w = f(congestion, relay_quality, jammer_proximity, distance)` | Optimized multi-factor routing |

### MARL Weight Function

The MARL router computes edge weights using four factors learned through reinforcement learning:

```
w(u,v) = 1.0
       + traffic(u,v) × 2.5          // Congestion penalty
       - min(neighbors(v) × 0.12, 0.5) // Relay quality bonus
       + jammer_proximity(v) × 4.0    // Safety margin penalty
       + (dist_to_dest / total_dist) × 0.4  // Greedy heuristic
```

This produces routes that are **optimally balanced** across all operational factors — not merely shortest path.

---

## Quick Start

```bash
# Clone the repo
git clone https://github.com/ayushyaverma/marl-manet-testbed.git

# Open in browser — no dependencies, no build step
open index.html
```

That's it. Zero dependencies. Everything runs client-side in the browser.

---

## Usage

1. **Deploy** — Click a preset (15/30/45 nodes) and hit Deploy
2. **Place Jammers** — Click "Add Jammer" then click on the battlefield
3. **Select Source & Destination** — Use the dropdowns
4. **Switch Scenarios** — Click Static / Dynamic / MARL to see different routing behavior
5. **Send Data** — Watch packets animate along the computed route
6. **Compare** — Hit "Compare All 3 Scenarios" for side-by-side metrics

### Controls
| Action | How |
|--------|-----|
| Move a node | Click and drag |
| Remove a node | Right-click on it |
| Remove a jammer | Right-click on it |
| Place node manually | Click "Add Node" then click battlefield |
| Place jammer | Click "Add Jammer" then click battlefield |

---

## Technical Architecture

```
┌─────────────────────────────────────────────────────┐
│                 Presentation Layer                    │
│   HTML5 Canvas (60fps) · Control Panels · Metrics    │
├─────────────────────────────────────────────────────┤
│                 Simulation Engine                     │
│   Topology Manager · Link State · Packet Simulator   │
├─────────────────────────────────────────────────────┤
│                  Routing Layer                        │
│   Static Router · Dynamic Router · MARL Router       │
├─────────────────────────────────────────────────────┤
│                  Analytics Layer                      │
│   Metrics Collector · Comparator · Bottleneck Gauge  │
└─────────────────────────────────────────────────────┘
```

- **Single-file HTML** — zero server dependencies, runs fully client-side
- **Canvas rendering** with ambient data flow particles
- **O(N²) mesh construction** with configurable communication range
- **Jammer model** — midpoint + endpoint proximity evaluation

---

## Research Context

This testbed demonstrates concepts from Multi-Agent Reinforcement Learning applied to tactical MANET routing under electronic warfare conditions. The underlying framework uses:

- **MAPPO** (Multi-Agent Proximal Policy Optimization) with CTDE (Centralized Training, Decentralized Execution)
- **PPO** clipped surrogate objective for training stability
- **Composite reward function** balancing packet delivery, jammer avoidance, congestion minimization, and relay quality
- **Action masking** to prevent routing to disconnected/jammed neighbors

For the full theoretical treatment, see the accompanying architecture and simulation code documents in the `/docs` directory.

---

## Project Structure

```
marl-manet-testbed/
├── index.html              # Main testbed application (single file)
├── docs/
│   ├── Architecture.md     # System architecture document
│   └── Simulation.md       # Simulation code with AI/ML pseudo-code
├── assets/
│   └── screenshot.png      # Testbed screenshot
├── LICENSE
└── README.md
```

---

## Metrics Computed

| Metric | Description |
|--------|-------------|
| **PDR** | Packet Delivery Ratio — percentage of packets successfully delivered |
| **Latency** | End-to-end delay in milliseconds |
| **Hop Count** | Number of relay hops from source to destination |
| **Throughput** | Effective network throughput percentage |
| **Resilience** | ECM resilience score — ability to maintain connectivity under jamming |
| **Bottleneck** | Congestion severity percentage |

---

## Author

**Ayushya Verma**
- Portfolio: [techayush.pro](https://techayush.pro)
- Google Scholar: [Profile](https://scholar.google.com/citations?user=YOUR_ID)
- ORCID: [0009-0004-1292-5008](https://orcid.org/0009-0004-1292-5008)

---

## License

MIT License. See [LICENSE](LICENSE) for details.

---

## Acknowledgements

Built as part of research into MARL-based ECM resilience for mobile ad-hoc networks in contested electromagnetic environments.

If you use this testbed in your research, please cite:

```bibtex
@software{verma2026marl_manet,
  author = {Verma, Ayushya},
  title = {MARL-MANET: Multi-Agent RL for ECM-Resilient Tactical Mesh Networks},
  year = {2026},
  url = {https://github.com/ayushyaverma/marl-manet-testbed}
}
```

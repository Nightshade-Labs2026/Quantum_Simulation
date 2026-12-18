<div align="center">

# 🪙 The Spinning Coin Lab: Quantum in 60 Seconds

**An interactive visual explainer demystifying bits, qubits, superposition, measurement collapse, and wave-based search.**

[![Nightshade Labs](https://img.shields.io/badge/Lab-Nightshade%20Labs-6366f1?style=for-the-badge&logo=sparkles&logoColor=white)](#attribution--governance)
[![Category](https://img.shields.io/badge/Category-Open%20Innovation-10b981?style=for-the-badge&logo=opensourceinitiative&logoColor=white)](#attribution--governance)
[![Tech Stack](https://img.shields.io/badge/Stack-HTML5%20Canvas%20%7C%20CSS%20%7C%20JS-38bdf8?style=for-the-badge&logo=html5&logoColor=white)](#architecture--tech-stack)
[![Zero Build](https://img.shields.io/badge/Build-Single--File%20Zero--Dependency-f59e0b?style=for-the-badge&logo=lightning&logoColor=white)](#quick-start)
[![License](https://img.shields.io/badge/License-MIT-slate?style=for-the-badge)](#license)

<br />

<a href="./index.html">
  <img src="https://img.shields.io/badge/▶_Launch_Interactive_Lab-Open_index.html-0ea5e9?style=for-the-badge" alt="Launch Interactive Lab" />
</a>
<a href="#interactive-modules">
  <img src="https://img.shields.io/badge/🔬_Explore_Modules-Bit_vs._Qubit_%26_Race-4f46e5?style=for-the-badge" alt="Explore Modules" />
</a>
<a href="#benchmark--complexity-report">
  <img src="https://img.shields.io/badge/📊_View_Report-Complexity_%26_Benchmarks-059669?style=for-the-badge" alt="View Report" />
</a>
<a href="https://github.com/nightshade-labs/spinning-coin-lab/issues">
  <img src="https://img.shields.io/badge/🐛_Report_Issue-Open_Innovation_Feedback-e11d48?style=for-the-badge" alt="Report Issue" />
</a>

</div>

---

## 📌 Overview

**The Spinning Coin Lab: Quantum in 60 Seconds** is a zero-dependency, single-file educational web application developed by **Nightshade Labs** under the **Open Innovation** category.

Instead of opening with linear algebra or gate matrices, the lab anchors quantum intuition in a tactile physical metaphor:
- **Classical Bit:** A flat coin resting on a table—always locked into `0` (Heads) or `1` (Tails).
- **Quantum Qubit:** A spinning coin blending both states in superposition—with a tiltable probability bias—until you **slap your hand down to measure** and collapse the state.
- **Find the Key Race:** A side-by-side simulation pitting sequential classical search against quantum-style wave amplification (Grover's algorithm intuition).

> [!NOTE]
> **Pedagogical Disclaimer:** This application is an **educational intuition builder**, not a fault-tolerant quantum simulator. It models collapse sampling and amplitude-amplification scaling curves for visual clarity. It is only for simulation purposes.

---

## ✨ Interactive Modules

| Module | Core Interaction | Key Controls & Telemetry | Concept Taught |
| :--- | :--- | :--- | :--- |
| **🪙 Classical Bit** | Flat canvas coin rendered in `0` (Heads) or `1` (Tails) | `Flip Bit (0 ⇄ 1)` button, live state badge | Deterministic binary storage |
| **⚛️ Quantum Qubit** | HiDPI spinning coin with superposition halo & tilt | `Superposition Tilt` slider (`0%`–`100%`), `✋ Slap to Measure`, `Spin Again`, `Reset` | Superposition, bias, measurement collapse, empirical counts |
| **🔑 Find the Key Race** | Dual synchronized grids (`3×3`, `4×4`, `5×5`) | `Start Race`, `New Key`, `Search Space Size` slider, `Simulation Speed` slider | Classical $O(N)$ vs. Quantum-style $O(\sqrt{N})$ speedup |

---

## 🏗️ Architecture & Tech Stack

```mermaid
flowchart LR
    subgraph UI["Presentation Layer (index.html)"]
        H["Header & Nightshade Labs Badges"]
        C1["Classical Canvas (#classicalCoinCanvas)"]
        C2["Quantum Canvas (#quantumCoinCanvas) + Slap Overlay"]
        G["Race Grids (#classical-grid & #quantum-grid)"]
    end

    subgraph Engine["Client-Side Simulation Engine (Vanilla JS)"]
        R["HiDPI Resize & requestAnimationFrame Loop"]
        M["Weighted Collapse Sampler (probHeads)"]
        S["Race Scheduler (setInterval + Grover Curve)"]
    end

    H --> UI
    C1 <--> R
    C2 <--> R
    C2 <--> M
    G <--> S
```

- **Markup & Styling:** Semantic HTML5, Tailwind CSS (CDN), Space Grotesk & Inter typography, custom range sliders, and CSS keyframe slap animations.
- **Graphics:** Dual HTML5 `<canvas>` contexts scaled with `window.devicePixelRatio` for crisp rendering.
- **Runtime:** Pure client-side JavaScript—no bundler, no backend, no external API keys.

---

## 🚀 Quick Start

### Option 1: Open Directly in Browser
```bash
git clone https://github.com/nightshade-labs/spinning-coin-lab.git
cd spinning-coin-lab
# Open index.html in any modern browser (Chrome, Firefox, Safari, Edge)
```

### Option 2: Serve Locally (Recommended for Dev Workflows)
```bash
# Python 3
python3 -m http.server 8080

# Or Node.js
npx serve .
```
Then visit `http://localhost:8080`.

---

## 📊 Complexity & Benchmark Report

### 1. Asymptotic Scaling Graph (Search Steps vs. Grid Size $N$)

```text
Steps
 25 |                                                    ● Classical O(N)
 20 |                                            ●
 15 |                                    ●
 10 |                            ●
  5 |                   ○  ○  ○  ○  ○  ○  ○  ○  ○  ○  ○  ○ Quantum ~ (π/4)√N
  0 +---------------------------------------------------------
       0       5       9      16      25      36      49    N (Boxes)
```

### 2. Lab Reference Table

| Grid Config | Total Boxes ($N$) | Classical Worst Case ($N$) | Classical Avg. ($N/2$) | Quantum Wave Steps ($\approx \frac{\pi}{4}\sqrt{N}$) | Theoretical Step Reduction |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **3×3** | 9 | 9 | 4.5 | ~2–3 | ~3×–4× |
| **4×4** | 16 | 16 | 8.0 | ~3 | ~5× |
| **5×5** | 25 | 25 | 12.5 | ~4 | ~6× |

### 3. Qubit Measurement Convergence Report

| Tilt Setting (`|0⟩` / `|1⟩`) | Expected Collapse Ratio | Observed Behavior in Lab | Telemetry Tracked |
| :--- | :---: | :--- | :--- |
| **50% / 50%** | $1 : 1$ | Balanced Heads/Tails over many slaps | `totalMeasurements`, `headsCount`, `tailsCount` |
| **80% / 20%** | $4 : 1$ | Strongly favors `\|0⟩` while retaining `\|1⟩` tail risk | Live percentage labels + empirical counters |
| **10% / 90%** | $1 : 9$ | Dominated by `\|1⟩` collapse events | Resettable per session |

---

## 📁 Project Structure

```text
spinning-coin-lab/
├── index.html      # Complete single-file app (styles, canvases, UI, simulation logic)
└── README.md       # Documentation, diagrams, and benchmark report
```

---

## 🗺️ Roadmap & Open Innovation Ideas

- [ ] **Phase / Amplitude Indicator:** Add Bloch-sphere-inspired phase coloring during coin spin.
- [ ] **Histogram Export:** Download CSV/JSON snapshots of qubit measurement trials.
- [ ] **Noise & Decoherence Slider:** Simulate environmental damping before slapping the coin.
- [ ] **Multi-Qubit Bell Toggle:** Compare two entangled coins collapsing together.

---

## 🤝 Attribution & Governance

- **Developed by:** **Nightshade Labs**
- **Category:** **Open Innovation**
- **Contribution Model:** Community issues, educational remixes, and classroom adaptations are welcome under open-source terms.

---

## 📄 License

Released under the **MIT License**. Feel free to fork, remix, teach with, and embed in open-innovation showcases with attribution to **Nightshade Labs**.

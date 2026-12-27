# Wi-Fi Integrated Meter-Range RF Wireless Charging — Conceptual Feasibility Study

> **Project status:** Documentation repository (**conceptual proposal + literature review + engineering limitations analysis**).  
> There is **no hardware prototype, RF simulation dataset, or firmware implementation** in this repository. All claims below distinguish between what the cited literature demonstrates and what remains an unproven engineering or regulatory bottleneck.

---

## What This Project Is

This study explores the conceptual feasibility of integrating a **far-field RF wireless power transfer (RF-WPT)** module into an existing **Wi-Fi 6/7 router** (2.4 / 5 GHz ISM band) to provide meter-range, non-contact, multi-device **trickle/maintenance charging** in public spaces (libraries, cafés, transit hubs).

It asks a grounded question: *Can existing Wi-Fi beamforming hardware be reused for low-power remote charging — and if the components exist individually, why hasn't a mass-market consumer product shipped yet?*

### Repository Structure

| Path | Contents |
| --- | --- |
| [`docs/wifi-rf-wireless-charging-proposal.pdf`](./docs/wifi-rf-wireless-charging-proposal.pdf) | Original conceptual proposal report (1,553 words, 19 references) |
| [`docs/proposal.md`](./docs/proposal.md) | Clean Markdown summary of the system design, workflow, and business model |
| [`docs/literature-notes.md`](./docs/literature-notes.md) | Structured comparison of near-field, mid-field, and far-field WPT + annotated references |
| [`docs/limitations-analysis.md`](./docs/limitations-analysis.md) | Honest analysis of physical, regulatory, and commercialization constraints |

---

## Proposed System Architecture (Conceptual)

The proposal divides the system into three layers:

```mermaid
flowchart LR
    subgraph TX["Transmitter (Wi-Fi 6/7 Router)"]
        BB["Baseband & Control Unit"]
        BF["CSI-based MMSE Beamforming"]
        PA["12V GaN PA Array + MIMO Antennas"]
        PMU["Power Management"]
    end

    subgraph RX["Receiver (USB-C Adapter / Phone Case)"]
        ANT["Dual-band Patch Antenna"]
        REC["Schottky Rectifier + Impedance Matching"]
        REG["Voltage Regulator"]
        FB["Lightweight Wi-Fi Feedback Module"]
    end

    subgraph CLOUD["Cloud Management Platform"]
        AUTH["User Auth & Billing"]
        MON["Device Monitoring & Priority"]
        SAFE["Human-Exposure Safety Control"]
    end

    PA -- "RF Energy Beam (2.4/5 GHz ISM)" --> ANT
    ANT --> REC --> REG
    FB -- "CSI / SOC / P_rx Feedback (Wi-Fi)" --> BB
    BB <--> CLOUD
    BF --> PA
    PMU --> PA
```

### 4-Step Conceptual Workflow
1. **Authentication:** Device connects to Wi-Fi and completes identity/service verification.
2. **Localization:** Router estimates device direction/channel state via Wi-Fi CSI signals.
3. **Adaptive Beamforming:** MMSE-based beamforming focuses RF energy toward the target receiver.
4. **Closed-Loop Feedback & Safety Scheduling:** Receiver sends periodic packets (`received power`, `battery SOC`, `position updates`). A TDMA scheduler allocates time slots across multiple devices and backs off or steers the beam away when human-exposure thresholds approach limits.

---

## Why This Isn't a Commercial Product Yet (Honest Limitations)

A candid look at the physics and regulations explains why leading vendors (e.g., Xiaomi Mi Air Charge and Motorola's 1 m demo) have only shown engineering prototypes rather than shipping router-integrated chargers:

| Constraint | Reality / Engineering Impact |
| --- | --- |
| **Free-space path loss (Friis)** | RF power density drops with $1/d^2$. At meter scale (2.4/5 GHz), path loss severely limits usable power reaching a smartphone-sized patch antenna unless antenna gain or transmit power is very large. |
| **Regulatory EIRP caps (FCC / ETSI)** | Unlicensed ISM bands strictly cap transmit power (e.g., FCC Part 15 limits in the US). Under legal consumer limits, delivered power is typically in the **milliwatt to sub-watt range** — suitable for slowing battery drain or trickle-charging IoT nodes, **not** smartphone fast charging. |
| **End-to-end efficiency** | Combining DC-to-RF power amplifier efficiency, beam spillover, propagation loss, antenna mismatch, and RF-to-DC Schottky rectifier loss leaves end-to-end efficiency far below wired charging (15–100 W+) or near-field Qi2 (15–25 W). |
| **Human exposure & safety (ICNIRP)** | Reliable real-time human detection and automatic beam-steering/power backoff are required to stay within RF exposure guidelines in crowded public venues, adding certification complexity. |
| **Wi-Fi throughput trade-offs** | Reusing the same RF front-end and spectrum for both energy transfer and data creates TDMA scheduling overhead, co-channel interference, and heat-dissipation constraints. |
| **Receiver hardware friction** | Current phones do not natively include 2.4/5 GHz rectennas; requiring an external USB-C dongle or bulky phone case undermines the zero-friction user experience. |

**Bottom line:** As analyzed in the proposal, this concept is **not** a replacement for wired fast charging or magnetic pads. Its realistic niche is **battery-level maintenance / ultra-low-power trickle charging** in public venues—and even that requires hardware prototyping, link-budget testing, and strict regulatory certification.

---

## Key Takeaway

Writing this proposal reinforced a core engineering principle: **component maturity does not automatically imply system viability**. Individual building blocks (Wi-Fi 6/7 MIMO chipsets, GaN PAs, Schottky RF rectifiers) exist, but physics (path loss), regulations (EIRP/ICNIRP), and UX friction (external receiver) jointly determine the true product boundary.

See [`docs/limitations-analysis.md`](./docs/limitations-analysis.md) for a back-of-the-envelope link-budget perspective and open engineering questions.

---

## Author

**Wen Tongxiang** — BEng in Financial Engineering (Extended Major in AI), The Hong Kong University of Science and Technology (HKUST)  
GitHub: [@TonyWen2006](https://github.com/TonyWen2006)

> *Note on original PDF:* Figure 1 in `docs/wifi-rf-wireless-charging-proposal.pdf` was generated with Doubao AI (cited as `[18]` in the report) as an illustrative concept graphic. The Mermaid diagram in this README provides a clean, typo-free engineering schematic.

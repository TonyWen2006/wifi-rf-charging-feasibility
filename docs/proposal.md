# Conceptual Proposal Summary

**Title:** Wi-Fi Integrated Meter-Range RF Wireless Charging Module Conceptual Prototype  
**Author:** Wen Tongxiang  
**Date:** March – April 2026  
**Source PDF:** [`wifi-rf-wireless-charging-proposal.pdf`](./wifi-rf-wireless-charging-proposal.pdf)

> This document summarizes the original 1,553-word conceptual report in clean Markdown and separates **proposed ideas** from **validated facts**.

---

## 1. Problem Statement & Motivation

Battery anxiety in public spaces (libraries, cafés, airports) remains common. Existing charging modes leave a practical gap:

- **Wired charging:** High power and efficiency, but tethers the device and wears out ports.
- **Near-field magnetic induction (e.g., Qi2):** 15–25 W within `< 1 cm`, but requires physical contact/alignment and adds bulk when used as a magnetic power bank.
- **Mid-field magnetic resonance:** Supports mid-distance and multi-device charging, but requires large coils and high cost, making it hard to miniaturize for phones (mostly used in EVs).

The proposal investigates whether **far-field RF energy transfer** integrated into **standard Wi-Fi 6/7 routers** (sharing the 2.4/5 GHz ISM band and MIMO beamforming hardware) could bridge this gap for low-power, non-contact battery maintenance.

---

## 2. Proposed System Design

The conceptual architecture contains three components:

1. **Transmitter Module (Integrated into Wi-Fi 6/7 Router)**
   - Reuses router antenna array and multi-channel baseband chipset.
   - Adds a 12 V-powered GaN power amplifier array for precise RF output control.
   - Uses CSI-based Minimum Mean Square Error (MMSE) adaptive beamforming to focus energy.
2. **Receiver Module (USB-C Adapter or Dedicated Phone Case)**
   - Dual-band patch antenna + impedance matching network.
   - Low-loss Schottky rectifier IC converting RF to DC.
   - Voltage regulation circuit + lightweight Wi-Fi feedback module.
3. **Cloud Management Platform**
   - Handles user authentication, subscription/billing, device monitoring, and safety control policies.

---

## 3. Workflow & Multi-Device Scheduling

1. Device authenticates to the Wi-Fi network.
2. Router estimates approximate device position using Wi-Fi signals / CSI.
3. Adaptive MMSE beamforming directs the RF energy beam toward the receiver.
4. Feedback packets report received power, battery state of charge (SOC), and location updates. A **TDMA** scheduler dynamically allocates charging time slots based on SOC and priority, while Wi-Fi-based human presence detection triggers power reduction or beam steering to comply with exposure limits.

---

## 4. Commercial Framing (Exploratory)

- **Target venue:** Public spaces with existing Wi-Fi infrastructure (cafés, libraries, lounges).
- **Proposed business model:** "Wi-Fi + Paid Maintenance Charging" subscription for venues/operators, positioned as a low-CapEx alternative to shared power-bank rentals.
- **Important caveat:** The report does **not** include unit-economics modeling, BOM pricing, or hardware cost-benefit calculations. Any commercial viability claim depends heavily on solving the efficiency and regulatory bottlenecks detailed in [`limitations-analysis.md`](./limitations-analysis.md).

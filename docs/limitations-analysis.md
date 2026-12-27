# Physical, Regulatory & Engineering Limitations Analysis

This note explicitly breaks down **why meter-range Wi-Fi RF wireless charging has not reached mainstream consumer adoption** despite mature individual components.

---

## 1. Free-Space Path Loss (Friis Transmission Equation)

In the far field, received RF power decays rapidly with distance $d$ and frequency $f$:

$$P_r = P_t \cdot G_t \cdot G_r \cdot \left(\frac{\lambda}{4 \pi d}\right)^2$$

At **2.4 GHz** ($\lambda \approx 0.125\text{ m}$), even in unobstructed free space at $d = 2\text{ m}$:
- Free-space path loss alone is roughly **$-46\text{ dB}$** (less than $0.0025\%$ of omnidirectional radiated power reaches an isotropic receiver).
- At **5 GHz** ($\lambda \approx 0.06\text{ m}$), path loss is roughly **$-52.4\text{ dB}$**.
- Real-world indoor environments add multipath fading, polarization mismatch, and body/object shadowing.

To push usable power up to even ~1 W at meter range would require **highly directional massive antenna arrays** and/or transmit power levels well above standard consumer Wi-Fi routers.

---

## 2. Regulatory Power Caps (EIRP) & Safety (ICNIRP)

- **Unlicensed ISM limits:** Regulators (FCC, ETSI, etc.) strictly cap Effective Isotropic Radiated Power (EIRP) in the 2.4/5 GHz bands to prevent interference. Even a router operating at its maximum legal ceiling (e.g., ~1 W conducted / 4 W EIRP in US 2.4 GHz band) leaves only **milliwatts to low hundreds of milliwatts** at the receiver after path loss and rectification—nowhere near the 5–100 W users expect for smartphone charging.
- **Human exposure limits:** ICNIRP (2020) restricts continuous RF exposure density in public areas. Detecting moving people reliably via Wi-Fi sensing and dynamically steering beams away without false negatives adds significant safety-engineering and certification risk.

---

## 3. End-to-End Conversion Efficiency

Every stage in the power chain multiplies losses:
1. AC/DC router supply $\rightarrow$ GaN PA (DC-to-RF efficiency typically ~40–65% depending on backoff).
2. Free-space propagation & beam spillover (largest loss factor).
3. Receiver antenna mismatch & orientation changes as a user holds their phone.
4. Schottky rectifier RF-to-DC conversion (efficiency drops sharply at low incident power density).
5. DC-DC boost / voltage regulation into the phone battery.

Resulting end-to-end efficiency is typically **single-digit percent or lower**, making both electricity cost and router thermal dissipation unfavorable compared with wired charging.

---

## 4. Communication Coexistence & Hardware Friction

- **Spectrum sharing:** Time-sharing between data packets and high-duty-cycle power beams reduces Wi-Fi throughput and increases latency.
- **Massive MIMO vs. consumer routers:** Academic results (e.g., Rosabal et al. 2024) assume large antenna arrays that exceed the size, cost, and RF-chain count of ordinary home/café routers.
- **Receiver form factor:** Without built-in 2.4/5 GHz rectennas inside smartphones, users must attach a USB-C dongle or custom case—solving one inconvenience (cables) by introducing another.

---

## 5. Realistic Scope & Open Questions

**What this concept *can* realistically target:**
- Ultra-low-power IoT tags, ESL (electronic shelf labels), or environmental sensors (mW scale).
- Experimental slow battery-drain mitigation in tightly controlled testbeds (not standalone fast charging).

**What future work would be needed to move beyond a conceptual proposal:**
1. Quantitative link-budget simulation across realistic antenna array sizes ($4\times4$, $8\times8$, $16\times16$) and distances (0.5 m – 3 m).
2. Hardware-in-the-loop measurement of Schottky rectifier efficiency across realistic incident power densities.
3. Coexistence benchmark measuring Wi-Fi 6/7 throughput and latency degradation under TDMA energy slots.
4. Explicit unit-economics modeling (BOM cost per router + receiver dongle vs. power delivered).

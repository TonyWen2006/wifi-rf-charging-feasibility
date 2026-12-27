# Literature Notes & Annotated References

A structured breakdown of the wireless power transfer (WPT) modalities reviewed in the conceptual proposal, followed by the full reference list from the report.

---

## 1. Comparison of Wireless Charging Technologies

| Technology | Typical Range | Typical Power | Multi-Device | Key Strengths | Key Limitations |
| --- | --- | --- | --- | --- | --- |
| **Near-Field Magnetic Induction** (e.g., Qi2) | `< 1 cm` | 15–25 W | No | High efficiency, mature consumer standard | Requires contact/alignment; movement breaks coupling |
| **Mid-Field Magnetic Resonance** | Sub-meter to ~1 m | Medium–High (EV scale) | Yes | Tolerates larger gaps and multiple coils | Large coil size, high cost, alignment & radiation safety hurdles |
| **Far-Field RF Wireless Power Transfer (RF-WPT)** | Meter-range (1–few m) | Very low (mW–sub-W under ISM caps) | Yes (TDMA / beamforming) | Non-contact, compact antennas, shares Wi-Fi ISM band | Severe path loss, low end-to-end efficiency, EIRP & ICNIRP limits |

---

## 2. Notable Industry & Academic Precedents

- **Xiaomi Mi Air Charge (2021)** `[11]` & **Motorola 1 m Demo (2021)** `[12]`: Demonstrated directional far-field RF power delivery at meter range, validating the engineering concept in controlled demos, though neither became a mass-market consumer product.
- **Powercast Powerharvester®** `[10][13]`: Commercial RF-to-DC rectifier chips validated for ultra-low-power IoT sensors and wireless devices (mW scale).
- **Mohanti et al., *WiFED Mobile* (IEEE INFOCOM 2021)** `[5]`: Showed that closed-loop feedback mechanisms can improve multi-device energy delivery efficiency in Wi-Fi-friendly RF transfer scenarios.
- **Rosabal et al. (IEEE Trans. Wireless Commun. 2024)** `[14]`: Validated energy-efficient beamforming for RF-WET in massive MIMO configurations — noting that academic massive-MIMO arrays have far more antenna elements than a typical consumer router.
- **ICNIRP Guidelines (2020)** `[15]`: Defines international human RF exposure limits across 100 kHz – 300 GHz, establishing hard safety constraints for public deployments.

---

## 3. Full Reference List (from Original Proposal)

1. International Air Transport Association (IATA), "Safe Travel with Lithium Batteries." [Link](https://www.iata.org/en/youandiata/travelers/batteries/)
2. Market Research Future, "Portable Charger Market Size, Share, Growth Report 2035," 2025. [Link](https://www.marketresearchfuture.com/reports/portable-charger-market-21831)
3. P. Vishnuram et al., "Review of Wireless Charging System: Magnetic Materials, Coil Configurations, Challenges, and Future Perspectives," *Energies*, vol. 16, no. 10, Art. no. 4020, May 2023. [Link](https://www.mdpi.com/1996-1073/16/10/4020)
4. H. S. E. Mansour et al., "Wireless Charging Systems for Electric Vehicles: Review," *e-Prime – Advances in Electrical Engineering, Electronics and Energy*, Art. no. 1215, 2025. [Link](https://www.sciencedirect.com/science/article/pii/S2773153725001215)
5. S. Mohanti et al., "WiFED Mobile: Wi-Fi Friendly Energy Delivery With Mobile Nodes," in *Proc. IEEE INFOCOM*, 2021, pp. 1–10.
6. A. Badawi et al., "A Review on Near-Field and Far-Field Wireless Power Transfer Technologies," *Energies*, vol. 19, no. 1, Art. no. 157, 2025. [Link](https://www.mdpi.com/1996-1073/19/1/157)
7. C. Rong et al., "Magnetically coupled resonant wireless power transfer for the IoT perception layer," *e-Prime – Advances in Electrical Engineering, Electronics and Energy*, 2025.
8. M. Kallumottakkal et al., "Radio frequency energy harvesting: A review on progress, challenges, and future directions," *e-Prime – Advances in Electrical Engineering, Electronics and Energy*, Art. no. 2209, 2025.
9. Wireless Power Consortium, "Qi2 Standard Overview," 2025. [Link](https://www.wirelesspowerconsortium.com/)
10. Powercast Corporation, "RF Wireless Power Technology Overview," 2025. [Link](https://www.powercastco.com/)
11. Xiaomi, "Mi Air Charge Technology," Xiaomi Global, 2021. [Link](https://www.mi.com/global/discover/article?id=1653)
12. M. Rahman, "Motorola demos wireless charging that can power devices 100cm away," *XDA Developers*, Jan. 28, 2021. [Link](https://www.xda-developers.com/motorola-no-contact-wireless-charging/)
13. Powercast Corporation, "Powerharvester® RF-to-DC Converter Chips," 2025. [Link](https://www.powercastco.com/products/rf-power)
14. O. M. Rosabal et al., "Energy-Efficient Analog Beamforming for RF-WET With Massive MIMO," *IEEE Trans. Wireless Commun.*, 2024.
15. ICNIRP, "Guidelines for limiting exposure to electromagnetic fields (100 kHz to 300 GHz)," *Health Phys.*, vol. 118, no. 5, pp. 483–524, May 2020.
16. Research and Markets, "RF GaN Market Report 2026–2036," Jan. 2026. [Link](https://www.researchandmarkets.com/reports/)
17. Nisshinbo Micro Devices Inc., "Development of Radio Frequency Rectifier IC Focused on Microwave Wireless Power Transfer Systems," Apr. 2024. [Link](https://www.nisshinbo-microdevices.co.jp/en/about/info/20240220.html)
18. ByteDance, *Doubao AI* (Version 2.0), accessed Mar. 9, 2026 — used to generate Figure 1 in the original PDF.
19. MarketsandMarkets, "Wi-Fi Chipset Market — Global Size, Share & Industry Analysis," 2025. [Link](https://www.marketsandmarkets.com/Market-Reports/wi-fi-chipset-market-42186393.html)

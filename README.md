# Half and Full-Wave Rectifier & Filter 

Experimental comparison of half-wave and full-wave bridge rectifiers with 10 µF and 100 µF filter capacitors across a 1 kΩ load (2.5 Vpk, 60 Hz input; Keysight InfiniiVision MSOX2002A oscilloscope with `Math = Ch2 - Ch1`).

## Report
- [Lab Report (PDF)](docs/eet2010-lab2-rectifiers.pdf)

## Ripple Factor Summary
| Topology | 10 µF Filter | 100 µF Filter |
| :--- | :--- | :--- |
| Half-Wave (Circuit 1) | ~35% | ~4.8% |
| Full-Wave Bridge (Circuit 2) | 13.5% | 2.3% |

## Key Takeaways
- **Diode Drop:** Measured ~0.607 V forward drop on the half-wave stage (1.644 V output vs. 2.251 V peak reference) and dual-diode drop behavior on the bridge.
- **Filter Impact:** Increasing capacitance from 10 µF to 100 µF sharply reduced ripple voltage, and full-wave rectification halved the discharge interval (120 Hz effective ripple).
- **Load Dependency:** Removing the load and filters left only probe loading, confirming rectification requires a complete current path.
```[cite: 23, 24, 25, 26, 29]

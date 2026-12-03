# Results: Basic 8T vs Power-Gated 8T

Technology: gpdk090 (90 nm CMOS) | VDD = 1 V | Temperature = 27 °C | Tool: Cadence Virtuoso (Spectre)

| Parameter | Basic 8T | Power-gated 8T |
| --- | --- | --- |
| Write-1 delay | 6.661 ps | 17.25 ps |
| Write-0 delay | 8.992 ps | 9.03 ps |
| Read delay (RWL rise to RBL 50 % fall) | 50.83 ps | 70.99 ps |
| Average power (5–80 ns) | 63.33 nW | 62.36 nW |
| Leakage power, SLEEP = 1 | ≈ 59 nW | 56.46 nW |
| Leakage power, SLEEP = 0 | ≈ 59 nW (no sleep device) | 43.42 nW |
| Energy, write-1 window (5–15 ns) | 191 aJ | 198.9 aJ |
| HSNM | ≈ 281 mV | 270 mV |
| RSNM | ≈ 281 mV | 270 mV |
| WSNM | ≈ 379 mV | ≈ 359 mV |
| PDP (Pavg × write-1 delay) | 0.42 aJ | 1.08 aJ |
| Transistor count | 8 | 9 |

Values marked ≈ are approximate (see Section VII-A of the paper).

## Power-delay product of the gated cell

| Operation | Delay (ps) | PDP (aJ) |
| --- | --- | --- |
| Write-1 | 17.25 | 1.08 |
| Write-0 | 9.03 | 0.56 |
| Read | 70.99 | 4.43 |

## Leakage cross-check in hold

| SLEEP | Transient at 18 ns (nW) | DC operating point (nW) | Low-node voltage |
| --- | --- | --- | --- |
| 1 | 56.46 | 56.46 | 205.6 µV |
| 0 | 43.42 | 43.38 | 409.6 mV |

## Key takeaways

- Leakage drops by about 23 % inside the gated cell (56.46 nW to 43.42 nW) and about 28 % compared with the basic 8T cell.
- Cost: one extra transistor (12.5 % more devices), slower write-1 and read.
- Data is retained in standby, but the low node rises to about 0.41 V, so the retention margin is small and must be checked.
- Layout: 0 DRC violations, LVS clean, post-layout waveforms follow pre-layout waveforms.

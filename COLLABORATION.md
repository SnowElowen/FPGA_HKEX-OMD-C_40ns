# SnowSakura-FPGA — Current Progress

**2026-11-26 — Golden GTH IP Frozen**

Scrambled RAW32 is running live across the SFP+ optical path on ZU15EG, with HKEX OMD-C frames captured, aligned, and decoded. Building on the July GTH Top bring-up, the November Golden GTH freeze locks the reusable dual-buffer-bypass transceiver baseline for HKEX and subsequent CME, LSE, and NASDAQ builds.

> **Next focus:** 43 ns-class Line A/B market-data path + independent KU040 hardware nanosecond timestamping.

---

## Active Hardware Baseline

| Parameter | Configuration |
|---|---|
| Device &amp; Toolchain | `xczu15eg-ffvb1156-2-i`, Vivado 2022.2, GT Wizard 1.7 |
| Serial Interface | `10.3125 Gb/s`, RAW32 TX &amp; RX |
| Optical Path | `X0Y6/SFP2 TX → OM4 → X0Y7/SFP1 RX` |
| GT Channels / Master | `X0Y6` &amp; `X0Y7`; `X0Y7` TX/RX master |
| GT Buffers | **TX &amp; RX Buffer Bypass** (RX bypass `MULTI`) |
| Reference / PLL | `125 MHz` MGTREFCLK → QPLL0; `200 MHz` freerun |
| User Clock Sources | `TXPROGDIVCLK` / `RXOUTCLKPMA` |
| Nominal RAW32 Clock | `322.265625 MHz` (`≈ 3.103030 ns`) |
| Fabric STA Over-Constraint | `322.56 MHz` |
| Traffic Source | Scrambled RAW32 HKEX OMD-C frames |

Frozen IP definition: Golden GTH recreation Tcl + XCI (matching top, XDC, and scrambler retained alongside).

---

## 43 ns A/B Latency Budget

| Stage | Allocation | Basis |
|---|---:|---|
| GTH PMA/PCS + physical path | `≈ 18 ns` | Transceiver budget |
| Fabric baseline (upstream launch → TX release) | `6 cycles ≈ 18.62 ns` | Routed STA + post-route SDF |
| Line A/B arbitration | `2 cycles ≈ 6.21 ns` | 2-cycle integration target |
| **Integrated wire-to-wire target** | **≈ 42.82 ns (43 ns class)** | **Target — KU040 P50/P99/P99.9 pending** |

---

## Completed Milestones

- [x] ZU15EG board bring-up and GTH Top milestone.
- [x] Golden GTH IP freeze with TX/RX dual buffer bypass.
- [x] External native PRBS31 board check (dual-bypass diagnostic build): `ila_checker=0x95`, `good_count=0xFFFFF` (`~2^20` RX cycles / `3.25 ms`), 0 current errors, 0 error/loss-of-lock sticky flags.
- [x] Scrambled RAW32 optical TX, RX capture, and OMD-C packet decode.
- [x] Optical RX alignment and framing.
- [x] HKEX OMD-C Add Order message-header decode in captured-stream simulation.
- [x] Post-route STA and post-implementation SDF timing simulation.
- [x] July RX Buffer ON build: OMD-C parsing, order-state update, price-level aggregation, top-of-book, and snapshot export.

---

## Latest Evidence (2026-11-26)

| Capture | Key Metrics / Observation | Scope |
|---|---|---|
| [Physical implementation &amp; RX timing](img/Snipaste_2026-11-26_04-58-17.png) | RX clk group: setup **`+1.223 ns`**, hold **`+0.012 ns`**, pulse-width **`+0.564 ns`**. GTH RX → first capture FF: setup **`+1.316 ns`**, delay **`1.708 ns`**, `0` logic levels | Fixed-phase routed STA |
| [RX-to-parser simulation](img/Snipaste_2026-11-26_05-04-33.png) | Cursor interval **`9.320 ns`**; `locked=1`, `marker_error=0`, `size=0x0020`, `type=0x001E`, parser-valid | Captured-stream XSim (RX→parser) |
| [RX optical ILA](img/Snipaste_2026-11-26_05-45-35.png) | Live RAW32 RX words, normalized output activity, and probe flags | On-board RX ILA |
| [TX scrambled RAW32 ILA](img/Snipaste_2026-11-26_05-45-46.png) | Live scrambled RAW32 words at TX probe | On-board TX ILA |

---

## Next Targets

- [ ] **Line A/B arbitration:** message-level sequence tracking, ordering, duplicate suppression, conflict handling, and gap/recovery within the 2-cycle budget.
- [ ] **10GbE NIC replay:** drive market-data stimulus via an independent replay path.
- [ ] **KU040 hardware timestamping:** independent nanosecond timestamping rig.
- [ ] **Latency distribution:** wire-to-wire `P50 / P99 / P99.9`.
- [ ] **Long-duration BER:** extended link testing beyond the `3.25 ms` PRBS31 window.
- [ ] **Multi-market expansion:** reuse Golden GTH baseline for **CME, LSE, and NASDAQ**.

---

## Earlier Baseline (July 2026 — RX Buffer ON)

The July RX Buffer ON build validated programmed TX, optical RX, bounded alignment, OMD-C parsing, order-state/aggregation/TOB/snapshot export, Eye Scan, routed STA, and post-implementation timing simulation:

- **STA:** `WNS +0.239 ns` | `WHS +0.017 ns`
- **Post-Impl Sim:** `12.420 ns` across 4 intervals (5 registered boundaries)

Full captures &amp; build index: **[Evidence Chain](EVIDENCE_CHAIN.md)** · Architecture &amp; log: **[README](README.md)**.

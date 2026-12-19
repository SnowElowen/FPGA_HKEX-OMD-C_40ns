# SnowSakura-FPGA — Hardware & Timing Evidence

**2026-11-26 — HKEX OMD-C RX/TX & Line A/B Arbitration Completed**

Index of routed STA, post-implementation SDF, XSim, and on-board ILA captures across the frozen Golden GTH dual-bypass path and the earlier July RX Buffer ON baseline. Architecture and engineering log: **[README](README.md)**.

> **Next:** 10GbE NIC replay, independent KU040 nanosecond timestamping (`P50 / P99 / P99.9`), and CME / LSE / NASDAQ builds on the Golden GTH baseline.

---

## Golden GTH Build Identity

| Parameter | Configuration |
|---|---|
| Repository | `SnowElowen/FPGA_HKEX-OMD-C_40ns` |
| Device | `xczu15eg-ffvb1156-2-i` |
| Vivado / IP | Vivado 2022.2 / GT Wizard 1.7 |
| Serial Rate &amp; Width | `10.3125 Gb/s`, RAW32 TX &amp; RX |
| Optical Path | `X0Y6/SFP2 TX → OM4 → X0Y7/SFP1 RX` |
| GT Lanes / Master | `X0Y6` &amp; `X0Y7`; `X0Y7` TX/RX master |
| Buffers | **TX &amp; RX Buffer Bypass** (RX bypass `MULTI`) |
| Reference &amp; PLL | `125 MHz` MGTREFCLK → QPLL0; `200 MHz` freerun |
| User Clocks | `TXPROGDIVCLK` / `RXOUTCLKPMA` |
| Nominal RAW32 Clock | `322.265625 MHz` (`≈ 3.103030 ns`) |
| Fabric Over-Constraint | `322.56 MHz` |
| Traffic Source | Scrambled RAW32 HKEX OMD-C stream |

Reusable IP baseline defined by the frozen Golden GTH XCI and recreation Tcl.

---

## November 2026 — Silicon & Vivado Evidence

| Artifact | Key Result | Build / Layer |
|---|---|---|
| [ZU15EG implementation &amp; RX timing](img/Snipaste_2026-11-26_04-58-17.png) | RX clk group: setup **`+1.223 ns`**, hold **`+0.012 ns`**, pulse-width **`+0.564 ns`**; GTH RX → `raw0_q_reg`: setup **`+1.316 ns`**, delay **`1.708 ns`**, `0` logic levels | Fixed-phase routed STA (`3.1 ns` req) |
| [RX-to-parser waveform](img/Snipaste_2026-11-26_05-04-33.png) | **`9.320 ns`** cursor; `locked=1`, `marker_error=0`; Add Order decoded (`size=0x0020`, `type=0x001E`, parser-valid) | Captured-stream XSim (RX→parser, not wire-to-wire) |
| [RX optical ILA](img/Snipaste_2026-11-26_05-45-35.png) | Live RAW32 RX data, normalized output activity, RX probe flags; capture decoded to original OMD-C packet | On-board RX ILA + decode |
| [TX scrambled RAW32 ILA](img/Snipaste_2026-11-26_05-45-46.png) | Live scrambled RAW32 words at TX probe | On-board TX ILA |
| External native PRBS31 (`2026-11-10`) | `ila_checker=0x95`, `good_count=0xFFFFF` (`~2^20` RX cycles / `3.25 ms`), 0 current errors, 0 error/loss-of-lock sticky | Dual-bypass diagnostic build (board) |
| Single-path SDF (`2026-02`) | Registered fast path and routed timing verified | Post-implementation SDF sim |

---

## Line A/B Arbitration — On-Board ILA Evidence

| Case | Scenario | Outcome |
|---|---|---|
| Case 1 | Line A only | **PASS** — advances through arbitration to TX |
| Case 2 | A/B same-cycle duplicate | **PASS** — arbitrated and released once |
| Case 3 | A/B one-cycle-late duplicate | **PASS** — late duplicate suppressed, message advances to TX |
| Case 4 | Payload conflict | **PASS** — conflict detected, arbitration halts |

### Case 1 — Line A Only
![Line A only](img/2026-11-26_ab_case1_line_a_only.png)

### Case 2 — A/B Same-Cycle Duplicate
![A/B same-cycle duplicate](img/2026-11-26_ab_case2_same_cycle_duplicate.png)

### Case 3 — A/B One-Cycle-Late Duplicate
![A/B one-cycle-late duplicate](img/2026-11-26_ab_case3_one_cycle_late_duplicate.png)

### Case 4 — Conflict Detection & Arbitration Stop
![Conflict detection and arbitration stop](img/2026-11-26_ab_case4_conflict_stop.png)

---

## 43 ns A/B Latency Budget (`@ 322.265625 MHz`)

| Stage | Allocation | Basis |
|---|---:|---|
| GTH PMA/PCS + physical path | `≈ 18 ns` | Transceiver budget |
| Fabric baseline (upstream launch → TX release) | `6 cycles ≈ 18.62 ns` | Routed STA + post-route SDF |
| A/B arbitration | `2 cycles ≈ 6.21 ns` | 2-cycle registered arbiter |
| **Integrated wire-to-wire target** | **≈ 42.82 ns (43 ns class)** | **Target — KU040 P50/P99/P99.9 pending** |

---

## Status & Next Targets

- [x] ZU15EG bring-up &amp; GTH Top milestone
- [x] Golden GTH IP freeze (TX/RX dual buffer bypass)
- [x] External native PRBS31 board check (`3.25 ms` / `~2^20` cycles, 0 errors)
- [x] Scrambled RAW32 optical TX &amp; RX capture / decode
- [x] Automatic RX alignment, framing, and on-board OMD-C parsing
- [x] HKEX OMD-C Add Order decode in captured-stream simulation
- [x] Post-route STA &amp; post-implementation SDF timing simulation
- [x] On-board Line A/B arbitration, duplicate suppression, and conflict stop (Cases 1–4)
- [ ] 10GbE NIC market-data replay (independent validation path)
- [ ] Independent KU040 hardware nanosecond timestamping
- [ ] Integrated wire-to-wire latency distribution (`P50 / P99 / P99.9`)
- [ ] Multi-market builds reusing Golden GTH: **CME, LSE, NASDAQ**

---

## July 2026 — Earlier RX Buffer ON Baseline

| Boundary | Capture | Observation | Layer |
|---|---|---|---|
| Golden top TX launch | [TX frame launch](img/2026-07-25_ila_tx_frame_launch.png) | Frame start, busy transition, first programmed word | On-board ILA |
| Golden top full TX frame | [Complete frame](img/2026-07-25_ila_tx_complete_frame.png) | Sequential word indices &amp; programmed words before idle | On-board ILA |
| Optical RX margin | [IBERT Eye Scan](img/2026-07-23_ibert_eye_scan_open_ui_77_78.png) | Open UI `77.78%`, open area `6720`, `1e-10` dwell BER | On-board RX sampler |
| RAW32 RX / alignment | [RX capture](img/2026-07-23_rx_capture_parser_fields.png) | `align_locked = 1`, registered 12-word capture | On-board RXUSRCLK ILA |
| Packet → parser contract | [Valid-chain capture](img/2026-07-23_packet_valid_parsed_valid.png) | Capture index `0…11`, packet-valid &amp; parsed-valid pulses, 0 parsed error | On-board ILA |
| Multi-packet handling | [Continuous parser](img/2026-07-23_continuous_multi_packet_parser.png) | Continuous Add/Modify across two-message, Heartbeat, and one-message frames | On-board ILA |
| Parser → book state | [Book closure](img/2026-07-23_exchange_simulator_book_closure.png) | Registered order-state updates, `position_error = 0` | On-board ILA |
| Registered book export | [Snapshot closure](img/2026-07-23_exchange_simulator_snapshot_closure.png) | Version `1`, offer level `0x12`, price `0x00007A12`, qty `0x3E8` | On-board ILA |
| 5 registered boundaries | [Post-Impl Timing Sim](img/2026-07-25_post_impl_rx3_parser1_tx1.png) | **`12.420 ns`** across 4 intervals (`RX3 + Parser1 + TX1`) | Post-impl SDF sim |
| Full implemented timing | [Timing summary](img/2026-07-25_post_impl_timing_summary.jpeg) | **`WNS +0.239 ns`**, **`WHS +0.017 ns`**, `0` failing endpoints | Post-route STA |
| RX registered boundary | [`0.900 ns` path audit](img/2026-07-25_rx_registered_path_0900ns.png) | `0` LUT levels, `0.546 ns` total, **`+0.379 ns`** slack | Post-route STA |

---

## HKEX OMD-C Packet Arithmetic

| Frame Type | Byte Layout | Encoded Header |
|---|---|---|
| Add Order | `16B` Packet Header + `32B` Msg30 | `PktSize = 16'h0030`, `MsgCount = 1` |
| Heartbeat | `16B` Packet Header (no payload) | `PktSize = 16'h0010`, `MsgCount = 0` |
| Add + Modify | `16B` Packet Header + `32B` Msg30 + `28B` Msg31 | `PktSize = 16'h004C`, `MsgCount = 2` |

> When `MsgCount = 0` (Heartbeat), no `MsgType` exists; any retained value on the `MsgType` bus is ignored.

# SnowSakura-FPGA

**43 ns-class A/B Market-Data Path — HKEX OMD-C on ZU15EG**

Custom ultra-low-latency FPGA market-data pipeline built from the transceiver pins up: `10.3125 Gb/s` GTH RAW32, deterministic RX framing, fixed-offset HKEX OMD-C parsing, 2-cycle Line A/B arbitration, and TX release.

> **Latest milestone (2026-11-26):** Frozen Golden GTH IP (RX/TX dual buffer bypass), optical scrambled RAW32 RX/TX, auto-alignment, OMD-C parser, and 4-case Line A/B arbitration running on ZU15EG silicon.  
> **Next:** 10GbE NIC replay + independent KU040 hardware nanosecond timestamping (`P50 / P99 / P99.9`).

---

## Architecture & Spec

```text
GTH RAW32 (X0Y6/X0Y7, Dual Bypass)
   │
   ▼
RX Capture / Auto-Align / Framing ──► HKEX OMD-C Parser ──► 2-Cycle A/B Arbiter ──► TX Release
```

| Parameter | Value |
|---|---|
| Target FPGA | `XCZU15EG-FFVB1156-2-I` (plus `VU9P` physical-scaling study) |
| Line Interface | `10.3125 Gb/s` GTH RAW32, SFP+ optical |
| Golden GTH IP | Vivado 2022.2 / GT Wizard 1.7, `X0Y6 / X0Y7` (`X0Y7` TX/RX master), RX & TX Buffer Bypass, `125 MHz` QPLL0 |
| Nominal User Clock | `322.265625 MHz` (`3.103030 ns` / cycle) |
| Fabric STA Constraint | `322.56 MHz` over-constraint |
| A/B Wire-to-Wire Target | **~43 ns** (`42.82 ns` budget) |
| Next Target Protocols | CME, LSE, NASDAQ (reusing Golden GTH baseline) |

### 43 ns Latency Budget

| Stage | Allocation | Basis |
|---|---:|---|
| GTH PMA/PCS + physical path | `~18 ns` | Transceiver budget |
| Fabric baseline (launch-to-TX-release) | `6 cycles ≈ 18.62 ns` | Routed STA + post-route SDF (single-path) |
| Line A/B arbitration | `2 cycles ≈ 6.21 ns` | 2-cycle registered arbiter budget |
| **Total A/B wire-to-wire** | **≈ 42.82 ns (43 ns class)** | **Architecture target — KU040 P50/P99/P99.9 pending** |

### Core Design Rules

- **Deterministic clocking:** RX/TX dual buffer bypass, same-domain payload datapath, explicit clock/reset ownership. No Triple-FF on multi-bit payloads (1-bit status/control only).
- **Bounded fast path:** Fixed-field parsing, registered pipeline boundaries, `<= 2` LUT levels on the GTH RX data path.
- **Physical-first closure:** Fanout (`> 12` on critical control nets reviewed/replicated), LUT depth, Pblock locality, and routing geometry verified in post-route `report_timing` and SDF — never trusted from RTL or synthesis alone.
- **Arbitration discipline:** 2-cycle chunked replicated one-hot arbiter keyed by `SeqNum` (never raw packet-byte equality); precomputed eligibility before final mux, replicated per-chunk selects, separated `out_valid`/TX release control.

---

## Silicon Proof (2026-11-26)

### 1. Line A/B Arbitration — On-Board Hardware Cases

| Case | Scenario | Outcome |
|---|---|---|
| Case 1 | Line A only | **PASS** — advances through arbitration to TX |
| Case 2 | A/B same-cycle duplicate | **PASS** — arbitrated and released once |
| Case 3 | A/B one-cycle-late duplicate | **PASS** — late duplicate suppressed, message advances to TX |
| Case 4 | Payload conflict | **PASS** — conflict detected, arbitration halts |

#### Case 1 — Line A Only
![Line A only](img/2026-11-26_ab_case1_line_a_only.png)

#### Case 2 — A/B Same-Cycle Duplicate
![A/B same-cycle duplicate](img/2026-11-26_ab_case2_same_cycle_duplicate.png)

#### Case 3 — A/B One-Cycle-Late Duplicate
![A/B one-cycle-late duplicate](img/2026-11-26_ab_case3_one_cycle_late_duplicate.png)

#### Case 4 — Conflict Detection & Arbitration Stop
![Conflict detection and arbitration stop](img/2026-11-26_ab_case4_conflict_stop.png)

Full hardware and timing archive: **[Evidence Chain](EVIDENCE_CHAIN.md)**.

---

### 2. Golden GTH IP & Optical RAW32 Bring-Up

Frozen on 2026-11-26 (building on the 2026-07-14 GTH Top milestone): scrambled RAW32 transmitted over SFP+, captured on RX, aligned, and reconstructed into the original OMD-C packet.

#### Routed Timing (`3.1 ns` fixed-phase requirement)

| Path / Group | Metric | Result |
|---|---|---:|
| RX clock group | Setup slack | `+1.223 ns` |
| RX clock group | Hold slack | `+0.012 ns` |
| RX clock group | Pulse-width slack | `+0.564 ns` |
| GTH RX → first capture FF | Setup slack | `+1.316 ns` |
| GTH RX → first capture FF | Data path delay | `1.708 ns` |
| GTH RX → first capture FF | Logic levels | `0` |

![ZU15EG physical implementation and RX timing](img/Snipaste_2026-11-26_04-58-17.png)

#### Captured-Stream RX-to-Parser Simulation

`9.320 ns` RX-to-parser cursor interval (XSim, not wire-to-wire): `locked=1`, `marker_error=0`, valid Add Order decoded (`size = 0x0020`, `type = 0x001E`).

![HKEX OMD-C RX-to-parser simulation](img/Snipaste_2026-11-26_05-04-33.png)

#### Optical Hardware ILA (RX & TX)

RX ILA shows live raw GTH traffic, normalized words, and probe flags decoded back to the original OMD-C packet; TX ILA shows the live scrambled RAW32 stream feeding GTH TX.

![RX optical hardware ILA](img/Snipaste_2026-11-26_05-45-35.png)

![TX scrambled RAW32 hardware ILA](img/Snipaste_2026-11-26_05-45-46.png)

---

## Milestones

- [x] RTL architecture and functional simulation
- [x] 10,000-packet stress-test simulation (`10,000 / 10,000` zero-loss)
- [x] Post-route STA and SDF timing simulation
- [x] ZU15EG board bring-up and GTH Top architecture
- [x] Golden GTH IP — RX/TX Dual Buffer Bypass
- [x] Scrambled RAW32 optical TX and RX recovery
- [x] Automatic RX alignment and packet framing on optical link
- [x] HKEX OMD-C parser and optical RX/TX on hardware
- [x] Line A/B arbitration, duplicate suppression, and conflict stop on hardware
- [ ] 10GbE NIC market-data replay
- [ ] Independent KU040 hardware nanosecond timestamping
- [ ] Wire-to-wire latency distribution (`P50 / P99 / P99.9`)

---

## Engineering Log (2026-03 – 2026-08)

<details>
<summary><strong>2026-08-14 — 40 ns Research Blade Resumed &amp; Python A/B Reference Model</strong></summary>

- Restored the dated engineering-log baseline from **2026-07-07 22:55:54 +08:00** (commit `873df2f0f747b98e43f364358faa6bdc6fd45cbf`, RX Buffer ON baseline + V1 40 ns research blade).
- Committed self-owned dual-line A/B reference simulation at `a962a69a38468b3421142d4a2d086cd358a63229` (**2026-08-14 15:52:23 UTC**); positive, payload-conflict, and missing-sequence paths all pass.
- **Reference contract:**
  - Keyed by `SeqNum`, never raw packet-byte equality.
  - Single release on A/B duplicates; stale duplicates dropped explicitly.
  - Missing expected `SeqNum` blocks `SeqNum + 1` (no silent gap skipping).
  - A/B payload disagreement triggers terminal conflict stop (Fast Candidate model).
  - Fixed 2-cycle decision-to-visible boundary with gap-wait cycles accounted separately.
- **2-cycle (`6.21 ns`) hardware constraints:** no full 32-bit sequence compare inside the final mux cycle; no wide `if/else` priority chains; no unreplicated select nets driving 64-bit/96-bit muxes; chunked replicated one-hot AND-OR muxing verified post-route.

</details>

<details>
<summary><strong>2026-07-07 — RX Buffer ON Bring-Up Baseline</strong></summary>

- Brought up an **RX Buffer ON + TX Buffer Bypass** baseline on ZU15EG to isolate RX clocking, reset, alignment, and link stability independently before locking dual buffer bypass in the November Golden GTH freeze.

</details>

<details>
<summary><strong>2026-07-03 — Real Hardware Phase Begins (ZU15EG + 10G Optical Setup)</strong></summary>

Ordered the ZU15EG board and 10G optical test gear to move from simulation and STA into silicon bring-up: GTH PHY validation, PRBS31/BER, Eye Scan, Raw Mode, RX Buffer ON baseline, TX Buffer Bypass, post-route STA/SDF, and single-lane optical market-data bring-up.

![FPGA](img/FPGA.jpg)

</details>

<details>
<summary><strong>2026-06-24 — Deterministic Pipeline &amp; Post-Route SDF Update</strong></summary>

- Locked fixed-cycle RX normalization, parser, arbitration, and TX release boundaries with transceiver latency budgeted explicitly.
- Evaluated the fabric pipeline via post-route SDF simulation and upgraded the testbench for packet-validity handling, RX ownership, and physical-layer modeling ahead of July board delivery.

</details>

<details>
<summary><strong>2026-05-18 — 100% Zero-Loss Simulation (10,000 / 10,000) &amp; Zero-Detour Routing | WNS +0.593 ns</strong></summary>

Completed Phase 1 (pre-university simulation target) with **10,000 / 10,000** packets captured and **0 added pipeline cycles**.

- **Routed STA:** `WNS +0.593 ns` (critical control paths), logic delay `~0.176 ns`, `1` logic level on tested paths.
- **Root-cause fixes that eliminated the final 2.2% loss:**
  1. Replaced generic elastic buffering with deterministic phase/alignment ownership; banned Triple-FF on multi-bit payload buses.
  2. Flattened critical combinational cones to `<= 2` LUT levels on the GTH RX data path.
  3. Locked fast-path locality with TCL Pblocks configured to fail loudly if endpoints go missing.
- **Zero-detour routing:** cut Manhattan distance and switchbox hops directly, verified by `report_timing`.

![tcl](img/tclover2.png)

![device](img/device1.png)

![pysim3](img/pysim3.png)

![Vivado_routing1](img/routing1.png)

![Vivado_routing2](img/routing2.png)

</details>

<details>
<summary><strong>2026-05-15 — IEEE 802.3 Refactor (v0.7-Alpha: 10% → 71.3%) &amp; Public Stress Test (9,974 / 10,202 = 97.8%)</strong></summary>

### Public Stress Test (`9,974 / 10,202` — `97.8%`)

Injected clock skew / ppm offset, ps-scale random jitter, and sub-ns phase perturbation against raw HKEX OMD-C binary traffic to isolate the final `2.2%` loss tail.

```text
/sim/tb_omdc_top.v   : physical-layer stress testbench
/sim/raw_data.hex    : HKEX OMD-C raw binary stream dataset
```

![Vivado_Sim_1](img/12sim3_.png)

![Vivado_Sim_2](img/13sim3_2.png)

![Vivado_Sim_3](img/14sim3_3.png)

### First Public Simulation Release (`v0.7-Alpha`, `~10% → 71.3%`)

Refactored into an IEEE 802.3 / OMD-C simulation framework, jumping packet capture from `~10%` to **71.3%** and exposing real FSM / packet-validity bugs.  
*Acknowledgement: Frank Bruno’s high-speed serial-interface work was a key reference during this stage.*

![Overview](img/over1.png)

![Python_Sim_1](img/pythonsim2.png)

![Python_Sim_2](img/pythonsim2_2.png)

</details>

<details>
<summary><strong>Early Exploration &amp; VU9P Matrix Scaling | VU9P WNS +2.011 ns, Cross-Module WNS +0.511 ns</strong></summary>

### Early Architecture Notes &amp; Historical STA

- Explored GTH PMA/PCS bypass, 128-to-64 sliding-window alignment, parallel preamble/SFD sniffing (kept in alignment only — never as steady-state critical-path load), and `CARRY8` validation (kept only where post-route timing improves).
- **STA (1.2 ns cross-module deadline):** `WNS +0.511 ns` | `WHS +0.009 ns` | `0` logic levels.

![SIM](img/pythontest_1.png)

### VU9P SLR Isolation &amp; High-Fanout Control

- **VU9P STA:** `WNS +2.011 ns` | `WHS +0.159 ns` | Net Delay `0.760 ns` | Logic Delay `0.217 ns`.
- Interconnect and SLR crossings dominate logic delay; control fanout (`packet_valid`, `sof_detect`, parser enable, arbiter select) above `~12` triggers replication rather than bridging distant CLEM/CLB columns.
- Even `0`-logic-level paths carry route delay, clock uncertainty, setup, and hold — always verify Device View routes with `report_timing`.

![Output_Waveform](img/tkyou_6.png)

![rooting](img/shio_7.png)

![new_art](img/utou_8.png)

![new_art](img/yuki_9.png)

![SIM](img/10sim2_1.png)

![SIM](img/11sim2_2.png)

</details>

<details>
<summary><strong>2026-04-29 — Phase 3 Single-Channel RX-Parser-TX Validation | WNS +0.472 ns, 0 / 542 Failing</strong></summary>

- **STA:** `WNS +0.472 ns` | `WHS +0.030 ns` | `0 / 542` failing endpoints.
- Audited waveform determinism from SOP to parser valid under GTH Raw Mode assumptions and inspected synthesis schematics for FDRE ownership, parser LUT depth, routing detours, and debug-port isolation.

![Physical_Mapping](img/enasim4x2_.png)

![Manual_Routing](img/朽木冬子_5.png)

</details>

<details>
<summary><strong>2026-03-18 — Initial ZU15EG Physical Timing Log | WNS +0.708 ns → +0.472 ns @ 322 MHz</strong></summary>

- **Stage 1 (Routing &amp; Net Delay):** Logic delay `< ~1 ns`, while net delay (`~1.5 ns`) dominated — placement locality matters as much as RTL.
- **Stage 2 (Pblock Floorplan):** `WNS +0.708 ns` | `WHS +0.024 ns` | `0` failing endpoints.
- **Stage 3 (Full Pipeline @ 322 MHz):** `WNS +0.472 ns` | `WHS +0.030 ns` | `0 / 542` failing endpoints.

![data](img/s1_routing.jpg)

![Data_Path_Logic](img/s2_floorplan.jpg)

![Timing_Summary](img/s3_timing.jpg)

![Clock_Tree](img/4ltigoriena_sim1.png)

</details>

---

## Background

Started solo on **2026-02-10** — no university lab, no professor, no research group, no company backing. Just one laptop, one desk lamp, one pen, vendor documentation, and relentless iteration against real FDREs, LUTs, routing wires, GTH configuration, CDC boundaries, and post-route timing reports.

---

## Repository Scope

| Public (This Repo) | Private Lab |
|---|---|
| Architecture &amp; latency budgets | Raw Mode production RTL |
| Timing, SDF, and on-board ILA evidence | XDC/TCL placement &amp; Pblock coordinates |
| Simulation stress-test direction (`/sim`) | LOC/BEL mappings &amp; proprietary constraints |
| Engineering logs &amp; [Evidence Chain](EVIDENCE_CHAIN.md) | Phase/alignment calibration scripts |

---

## Contact & Collaboration

Open to adversarial technical review, deep-dive engineering discussions, and advisory work on FPGA market-data infrastructure, transceiver bring-up, and nanosecond timing closure.

From my **second-year summer** onward, I am open to **IP-isolated internships** and **NDA-based technical engagements** with prop firms, hedge funds, and specialist recruiters in **Hong Kong** or **Singapore**.

**Email:** `ruansheng333@gmail.com`

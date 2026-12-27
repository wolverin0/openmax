<!-- doc-head: Public sanitized summary of verified 2026-12-27 lab bench wins, refutations, and open limits vs stock OpenWrt 25.12 and airOS 8. -->
Public sanitized lab-bench summary (2026-12-27): behind-CPE UL `104.07 Mb/s` (`106.95 Mb/s` peak soak, `33.33–35.14% sirq`), 3-STA PtMP + DSCP EF `+43.96%` mean (`51.52/48.67 Mb/s`), `numgen mod >= 4` refuted on legacy TCP Reno, and honest open limits.
<!-- /doc-head -->

# Verified Lab Bench Wins vs Stock OpenWrt & airOS 8 (2026-12-27)

All figures below come from counterbalanced, RAM-only lab bench experiments with verified rollback on Ubiquiti airMAX AC hardware (`Rocket Prism 5AC Gen2` AP, `PowerBeam 5AC Gen2` routed CPE, `LiteBeam 5AC Gen2` `airOS 8.7.25` client, and `NanoStation 5AC loco`). No customer data, site identifiers, addresses, credentials, or proprietary artifacts are included.

## 1. Key Confirmed Wins (`CONFIRMED · HARDWARE`)

### Behind-CPE Stacked Datapath (no single-port bridges + pending-table opt-in + per-flow ACK pacing)

Stacking bridge removal (`no_both`), the `ath10k` pending-table opt-in (`fmx_tx_pending_table=Y`), and zero-`numgen` per-flow `nftables` bridge ACK pacing (`update @fmx_ack_flows ... limit rate over 400/second burst 8 packets`, matching strictly unfragmented pure TCP ACKs of `40 B` or `52 B` with `NOP+NOP+TS` `@th,160,32 == 0x0101080a` and `ip dscp != ef`):

| Run | Mode | Dir | Throughput (`Mb/s`) | Retrans | CPE `sirq / idle` | Notes |
| --- | --- | :---: | :---: | :---: | :---: | --- |
| Baseline A1 | Stock bridges, raw | UL | `80.158` | `12` | `52.81% / 44.08%` | Reference baseline |
| Baseline A2 | Stock bridges, rollback | UL | `84.734` | `12` | `53.31% / 43.24%` | Post-rollback check |
| Baseline DL | Stock bridges, raw | DL | `118.626` | `5` | `82.93% / 14.52%` | Reference DL |
| Stacked B1 | `no_both` + pending table + `pace400` | UL | **`104.069`** | **`2`** | **`35.14% / 63.11%`** | `+29.83%` vs A1, `+22.82%` vs A2 |
| Stacked rep | `no_both` + pending table + `pace400` | UL | **`103.174`** | **`2`** | **`33.33% / 64.77%`** | `-8.86..-10.67 pp` below `airOS 8` `44%` |
| Stacked DL | `no_both` + pending table + `pace400` | DL | **`120.061`** | `4` | **`65.95% / 32.03%`** | `-16.98 pp` `sirq`, `2.21x` idle |
| 10-burst soak | `10 x 14 s` UL (`1,271,587` ops `1:1`) | UL | **`104.725`** avg (**`106.945`** peak) | `2` (7/10) | — | `SUnreclaim` flat `7684..7704 KiB` (`+12 KiB` burst 1→10) |

- Every active drop rule hit exact `52.00 B/pkt` (`40 B` rule = `0` drops, `479,471` cumulative drops across the 10-burst soak).
- Residual UL gap vs `airOS 8` behind the same `LiteBeam 5AC Gen2` client (`114–115 Mb/s`) shrank from `29.3–34.8 Mb/s` to **`7.055–8.055 Mb/s` peak** (`9.275–10.275 Mb/s` mean).
- Zero `dmesg` errors/Oops/OOM; full reboot rollback restored stock bridges and verified unchanged flash partitions.

### 3-STA PtMP + Real VoIP DSCP EF (`preair-v5.1` Exact Table)

Using the exact emitted `preair-v5.1` `balanced` table (zero `numgen`, shared named `limit` on the slow tier, strict dual ACK matcher excluding `DSCP EF`):

| Arm | Total (`Mb/s`) | Jain | Slow STA (`Mb/s`) | Weak Fast STA EF `p50/p95/p99` (loss) | AP `sirq` (%) |
| --- | :---: | :---: | :---: | :---: | :---: |
| `A1_raw` | `34.729` | `0.6351` | `23.788` | `6.76 / 15.61 / 20.31 ms` (`1.11%`) | `24.76` |
| `B1_balanced` | **`51.524`** (`+48.36%`) | **`0.8568`** | `9.504` | **`6.06 / 13.98 / 18.01 ms` (`0.67%`)** | `28.31` |
| `A2_raw` | `34.865` | `0.6725` | `23.018` | `6.84 / 15.36 / 21.49 ms` (`2.22%`) | `24.86` |
| `B2_balanced` | **`48.667`** (`+39.59%`) | **`0.8984`** | `10.598` | **`5.98 / 14.48 / 19.67 ms` (`1.33%`)** | `26.45` |
| `A3_rollback` | `34.087` | `0.5876` | `24.720` | `6.89 / 15.87 / 21.11 ms` (`1.56%`) | `21.54` |

- Mean gain `B1/B2` vs `A1/A2`: **`+43.96%`** aggregate throughput (`34.797 -> 50.096 Mb/s`), `6/6` drop counters exact `52.0 B/pkt`.
- Honest trade-offs: AP `sirq` increased `+3.55 / +1.59 pp` (`idle` remained `68.4–68.6%`), and the slow-tier station was capped from `~23–24` to `~9.5–10.6 Mb/s` by design.

### Earlier 3-STA OpenWrt vs `airOS 8` & Radio Fixes (`CONFIRMED`)

- **3-STA latency (3 counterbalanced blocks, `18/18` valid):** idle ping p95 **`2.14` vs `6.4 ms`**, DL small-packet wait **`40` vs `205 ms`**, UL small-packet wait **`150` vs `425 ms`**, cross-traffic wait **`200` vs `885 ms`**, triple-play VoIP EF p95 **`42.8` vs `960 ms`** (`>22x`), voice TCP **`20` vs `870 ms`** (`>43x`).
- **Routed CPE baseline gains:** `flow_offloading=1` `+85.9%` UL / `+68.9%` DL; removing single-port bridges `-13.2 / -15.2 pp` `sirq` and `>3x` idle DL CPU.
- **AP driver interrupt coalescing (`H1`, `1/1000 us` opt-in):** `udp_4p5k_dl` `busy -10.42 pp`, `athIRQ -94.0%`, `CPU/pkt -27.7%` (`1/500 us` `REFUTED`).
- **AirPrism bypass fix (`5825 MHz`):** `+34 dB` instantaneous RX jump (`26 -> 52 Mb/s`), zero drops.

## 2. Refuted Approaches (`REFUTED`)

- **`numgen inc mod >= 4` ACK thinning with legacy `airOS 8` (`Linux 2.6.32.68` TCP Reno):** collapses throughput to `1.32–5.53 Mb/s` (`retrans 34–96`). Replaced permanently by zero-`numgen` per-flow dynamic-set pacing.
- **Loose timestamp ACK matching (`safe_ts <= 52 B` without `@th,160,32` option check):** risks matching non-timestamp options or payloads. Replaced by exact `NOP+NOP+TS` matching + fragment exclusion.
- **`eth0` `pfifo_fast` replacing `fq_codel`:** worsens gateway p95 `2.20 -> 18.70 ms` and endpoint p99 `+43.87 ms` with negligible CPU gain.
- **`ag71xx` GRO / NAPI weight 64:** increases CPE `sirq` despite fewer softnet polls.
- **Live `CSA` `20 -> 40 MHz` width change on `ath10k-ct`:** stalls TX datapath; use configuration reload instead.
- **`frame_mode=2` / `RX_FLAG_8023`:** unsupported on QCA988x WMI `10.1` with WDS 4-addr.

## 3. Open Honest Limits (`UNKNOWN` / Open)

- **`airOS 8` still leads** in routed CPE downlink `sirq` (`33–36%` vs `65.95%` stacked) and saturated IPTV loss (`0.1%` vs `2.0%`).
- **Long-duration pending-table memory behavior:** flat `SUnreclaim` (`7684..7704 KiB`) is proven over `10 x 14 s` bursts (`1.27M` ops), but multi-hour/multi-day mixed-traffic slab aging remains `UNKNOWN` because stock OpenWrt hides `/proc/slabinfo`.
- **Provenance note:** an earlier `49.6% sirq` figure belonged to an OpenWrt bridge-less CPE run, not stock `PowerBeam` `airOS 8` (which remains `UNKNOWN`); comparisons cite measured `LiteBeam 5AC Gen2` `airOS 8` (`44%`).
- **Real-world multi-sector deployment gains:** remain `UNKNOWN`; all numbers above are controlled lab bench measurements.

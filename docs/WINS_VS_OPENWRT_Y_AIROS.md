<!-- doc-head: Public sanitized summary of verified 2026-12-30 lab bench wins (1,108 experiments, Soft-TDMA K=16 v9 + H1 996 beating airOS 8 flex on 3-STA UL + Triple-Play Test #120), refutations, and open limits. -->
Public sanitized lab-bench summary (2026-12-30): pure `mac80211` `Soft-TDMA K=16 v9` + `H1 996` hits `75.22 Mb/s` mean (`76.65 Mb/s` peak, `+89.7%`, `+4.7 Mb/s` above `airOS 8 flex`), `101.6–102.5 Mb/s` 2-STA UL (`paced=0`, `-93.6%` IRQs), VoIP EF intact + 10-cycle flat `SUnreclaim` (`-0.29 KiB/cycle`), zero `nftables`.
<!-- /doc-head -->

# Verified Lab Bench Wins vs Stock OpenWrt & airOS 8 (2026-12-30)

All figures below come from counterbalanced, RAM-only lab bench experiments with verified rollback on Ubiquiti airMAX AC hardware (`Rocket Prism 5AC Gen2` AP, `PowerBeam 5AC Gen2` routed CPE, `LiteBeam 5AC Gen2` `airOS 8.7.25` client, and `NanoStation 5AC loco`). No customer data, site identifiers, addresses, credentials, or proprietary artifacts are included.

## 1. Pure `mac80211` `Soft-TDMA K=16 v9` + `H1 996` (ZERO `nftables`/`ebtables`)

`Soft-TDMA K=16 v9` scales to 16 active STAs, measures per-STA RX airtime via an integer EWMA + 2-sample hysteresis (eliminating false pacing on fast STAs), and paces only slow clients' TCP ACKs directly inside `mac80211`. Paired with `H1 996` (`ath10k-ct` NAPI defer `1/1000 us`), `ack_coalesce=0`:

- **3-STA `VHT20` mixed cell UL (2 fast + 1 slow, `#118`, `20/20` exact conservation):**
  - Stock: `39.64 Mb/s` (`AA=2.23`, `IRQ=4790`)
  - `20d0` (lossless, `pu=0`): **`58.18 Mb/s`** (`+46.8%`, `IRQ -79.1%`, `p99 36.9/50.9/16.0 ms`)
  - `15d1`: **`69.52 Mb/s`** (`+75.4%`, `B2=71.02`, `IRQ -84.7%`)
  - **`12d1` (all-time `VHT20` record, `+4.7 Mb/s` above `airOS 8 flex` `70.5 Mb/s`):** **`75.22 Mb/s` mean** (`B1=73.78 / B2=76.65`, **`+89.7%`**), `IRQ=590` (**`-87.7%`**), `pu=3/1`, `p99 33–37 / 35–38 / 19–21 ms` (vs stock `56–96 / 149–287 / 39–48 ms`), `0%` ping loss.
- **3-STA `VHT20` BIDIR (`#116–#118`):** `51–56 -> 73.5–79.5 Mb/s` (**`80.42 Mb/s` peak**), `IRQ -65%`, `p99 90–128 ms`.
- **2-STA fast cell (`#118`, `fb=1, nslow=0, paced=0, pu=0` on `3/3`):**
  - UL: `94.62 -> 101.56 Mb/s` (`+7.3%`; `#117` `102.47 Mb/s`), `IRQ 5511->354` (**`-93.6%`**), `busy 85.78->60.71%`
  - BIDIR: `114.63 -> 115.73 Mb/s` (`+1.0%`, `IRQ -77.4%`)
  - DL: `102.52 -> 103.45 Mb/s` (`+0.9%`, `IRQ -76.1%`)
- **VoIP DSCP EF + 10-cycle memory soak (`#119`, `15d1`, `cons=18/18`, `0` Oops/collisions, `max_pending=0`, recovery `89.1 s`):**
  - Phase A (`nft` DSCP EF verified `21/21` pkts in all 8 windows): UL `39.21 -> 69.83 Mb/s` (**`+78.1%`**, `IRQ -85.1%`, `BE p99 278–287 -> 115–139 ms`, `EF p99 7.7–30.5 ms`); BIDIR `53.47 -> 68.20 Mb/s` (`+27.5%`, `IRQ -61.9%`, `EF p99 18.7–46.5 ms`).
  - Phase B (`10` alternating UL/BIDIR cycles): `SUnreclaim` flat `6460..6496 KiB` (`first=6468`, `last=6476`, `slope=-0.2909 KiB/cycle`), `MemAvailable min=56,564 KiB`, `C10 BIDIR=73.59 Mb/s`.
- **Triple-Play live bench (`#120`: VoIP EF + 3×6 Mb/s UDP TV + TCP DL/UL, `6/6` exact conservation, `0` dmesg warnings, recovery `90.5 s`):**
  - Stock `off` (`A1/A2`): `tcp=26.60 Mb/s` (`tv_loss=0.00%`, `IRQ=9107.5`).
  - `20d0` (`B1/B2`): `tcp=28.08 Mb/s` (`+5.6%`), `tv_loss=0.00%/0.00–0.04%/0.00%`, `IRQ=2542.5` (`-72.1%`), `pu=0/0`.
  - `15d1` (`B1/B2`): **`tcp=32.63 Mb/s` (`+22.7%`; `~50.6 Mb/s` concurrent w/ `18 Mb/s` UDP TV)**, **`tv_loss=0.00%/0.00%/0.12–0.29%`** (matches `airOS 8` `0.1%`), **`EF p50=5.0–10.8 ms` / `EF p99=12.2–64.9 ms`** (vs `airOS 8` `960 ms` p95), `IRQ=2547.5` (`-72.0%`), `pu=0/0`.

## 2. Head-to-Head vs Stock `airOS 8` (Same `Rocket Prism 5AC Gen2`, `VHT20`, 3 STAs)

| Metric | Stock `airOS 8` | OpenWrt `25.12.7+993` (`26/12`, TCP Reno) | `openMAX v9 + H1` (`30/12`, `iperf3`) | Winner |
| --- | :---: | :---: | :---: | --- |
| Idle ping p95 | `6.4 ms` | **`2.14 ms`** | *not re-run* | OpenWrt (`3x` lower) |
| 3-STA DL total | **`105.2 Mb/s`** | `96.2 Mb/s` | *2-STA `103.5` / 1-STA `127–131`* | `airOS` (`+9%` 3-STA) |
| DL loaded small-flow wait | `205 ms` | **`40 ms`** | *not re-run* | OpenWrt (`5x` lower) |
| **3-STA UL total (2 fast + 1 slow)** | `70.5 Mb/s` | `38.8 Mb/s` | **`75.2` mean / `76.7` peak** | **`openMAX v9` (`+4.7 Mb/s`)** |
| UL loaded small-flow / p99 | `425 ms` | `150 ms` | **`33–38 / 19–21 ms`** | **`openMAX` / OpenWrt** |
| 3-STA BIDIR total | **`95.2 Mb/s`** | `61.3 Mb/s` | `73.5–79.5` (`80.4` peak) | `airOS` (`+15..22 Mb/s`) |
| BIDIR loaded wait / p99 | `885 ms` | `200 ms` | `90–128 ms` | **`openMAX` / OpenWrt** |
| Triple-play VoIP EF p95 / p99 | `960 ms` (p95) | **`42.8 ms`** (p95) | **`5.0–10.8 ms` p50 / `12.2–64.9 ms` p99** | **`openMAX` (`>15x` lower)** |
| Triple-play voice TCP | `870 ms` | **`20 ms`** | *not re-run (TCP Reno harness)* | OpenWrt (`>43x` lower) |
| Triple-play data / TV loss | **`78.7 Mb/s`** / `0.1%` | `27.3 Mb/s` / `2.0%` | **`32.6 Mb/s` TCP + `18 Mb/s` TV / `0.00–0.29%`** | `airOS` data · **tie TV loss (`0.1%` vs `0.00–0.29%`)** |
| Routed CPE UL / `sirq` | `114–115` / `44%` | `95–96` / `50%` | `104–107` / **`33–35%`** | `airOS` `+8 Mb/s` · `openMAX` lower CPU |
| Routed CPE DL `sirq` | **`33–36%`** | `72.9%` | unchanged | `airOS` |

*(Methodology note: `26/12` runs used the exact same TCP Reno multi-flow harness as `airOS 8`; `30/12` `v9` runs used `iperf3 -P 4 / --bidir -P 2` for UL/BIDIR and concurrent TCP DL/UL + 3×6 Mb/s UDP TV + VoIP EF probes for `#120` Triple-Play on the same 3-STA `VHT20` cell.)*

## 3. Additional Confirmed Hardware Wins (`CONFIRMED · HARDWARE`)

- **Behind-CPE stacked datapath (`no_both` + pending-table + zero-`numgen` per-flow pacing):** **`104.069 Mb/s` UL** (`34-min / 6.07M-op` soak: flat `SUnreclaim` `7632..7640 KiB`, slope `-0.093 KiB/cycle`, peak **`106.945 Mb/s`**), `sirq` **`33.33–35.14%`** (below `airOS 8` `44%`), DL **`120.061 Mb/s`**.
- **OpenWrt `25.12.7` + patch `993`:** eliminates `TID 00 RX=0` cold-boot/reload CCMP replay drop bug (**`32/32` clean transitions**, `87 -> 120 Mb/s`).
- **Stock `airOS 8` CPE admission:** hybrid vendor-IE admitter achieved **`10/10` admissions** (`5.58 s` median, `50/50` pings `0%` loss, zero drops to existing clients).
- **AirPrism filter fix (`5825 MHz`):** live GPIO bypass (`0110 -> 1101`) gained **`+34 dB` RX** (`26 -> 52 Mb/s`), zero disconnects.
- **Dynamic per-STA channel width (`R111`, `40 -> 20 MHz`, zero disconnect):** peer DL jumped **`+52.2%` (`89.4 -> 136.1 Mb/s`)**, `ath10k` IRQs **`-31.8%`**.
- **Auto-Channel CSA + manual `100 ms` Spectral TLV (`93 B`):** `30/30` pings `0%` loss across live channel change.

## 4. Refuted Approaches (`REFUTED`)

- **TCP ACK coalescing inside `mac80211`:** `-12%` on 3-STA BIDIR (`ack_coalesce=0` stays off).
- **Patched Xtensa radio firmware (`PB-040/050/060`):** booted cleanly on real silicon, no steady-state win over stock.
- **WMM/EDCA tuning via WMI `0x9009`:** skewed BIDIR DL/UL and raised BE p50 by `+18 ms`.
- **`WMI_PEER_PARAM_FIXED_RATE` (param 9) & RX-full TX credit:** accepted/compiled cleanly, zero effect in fw `10.1`.
- **`numgen inc mod >= 4` ACK thinning:** collapses legacy `Linux 2.6.32.68` TCP Reno CPEs to `1.32–5.53 Mb/s`.
- **`ag71xx` GRO / NAPI weight 64:** increases CPE `sirq` (`+11..+13 pp`).
- **`eth0` `pfifo_fast` replacing `fq_codel`:** worsens gateway p95 `2.20 -> 18.70 ms` and endpoint p99 `+43.87 ms`.
- **Blind `PDEV 500` in PtMP:** hurts Jain fairness (`0.99 -> 0.79`).
- **IPTV `CS4`/`AC_VI` marking:** increases saturated TV loss.
- **Live `CSA` `20 -> 40 MHz` width change on `ath10k-ct`:** stalls TX datapath; use configuration reload.
- **`frame_mode=2` / `RX_FLAG_8023`:** unsupported on QCA988x WMI `10.1` with WDS 4-addr.
- **`tcp_timestamps=0`:** neutral; keep default `1`.

## 5. Open Honest Limits (`UNKNOWN` / Open)

- **`airOS 8` still leads** 3-STA BIDIR (`95.2` vs `73.5–80.4 Mb/s`), routed CPE DL `sirq` (`33–36%` vs `65.95%`), and raw Triple-Play TCP data (`78.7 Mb/s` in `26/12` harness vs `32.6 Mb/s TCP + 18 Mb/s TV` in `#120`, while `#120` matched `0.1%` TV loss at `0.00–0.29%` and kept `EF p99 12.2–64.9 ms`).
- **Multi-day slab aging:** flat `SUnreclaim` is verified across `10` cycles (`#119`) and `34 min / 6.07M` ops (`#293`), but multi-day mixed-traffic aging remains `UNKNOWN` without readable `/proc/slabinfo`.
- **Real-world multi-sector canary:** `v9` numbers above are controlled RAM-only lab bench runs; staged canary validation on live production hardware is next (RAM + autonomous watchdog first, one node at a time).

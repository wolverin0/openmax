<!-- doc-head: Copyable bilingual Reddit mega-update draft (EN + ES) covering Stage824A through 2026-12-30 (1,108 registered tests, Soft-TDMA K=16 v9 beating airOS 8 flex on 3-STA UL + Triple-Play Test #120). Draft only; nothing posted automatically. -->
<!-- /doc-head -->

# openMAX Reddit Mega Update (Stage824A -> 2026-12-30)

Repository: `https://github.com/wolverin0/openmax`  
Status: copyable bilingual drafts (EN + ES). No customer data, site identifiers, addresses, MACs, credentials, or proprietary binaries included. All numbers below are real-metal lab-bench measurements on Ubiquiti airMAX AC hardware (`Rocket Prism 5AC Gen2` AP + `PowerBeam 5AC Gen2` / `LiteBeam 5AC Gen2` / `NanoStation 5AC loco` CPE/STA) with explicit rollback and honest limits.

---

## EN copyable mega update (`r/wisp` / `r/ubiquiti` / `r/openwrt`)

```text
Title: openMAX Update (1,108 tests): Pure mac80211 Soft-TDMA K=16 v9 hits 76.7 Mbps 3-STA UL on VHT20 (beats stock airOS 8 flex at 70.5 Mbps), zero nftables, VoIP EF + IPTV intact, -93% IRQs

Hey everyone — huge update on openMAX (https://github.com/wolverin0/openmax), our open R&D project running custom OpenWrt + kernel/mac80211/ath10k-ct patches on existing Ubiquiti airMAX AC hardware.

Since our last update (Stage824A), we crossed **1,108 registered experiments** (real-metal counterbalanced A1-B1-A2-B2 bench runs + static/offline verification) and finally cracked our biggest open problem against airOS 8: **the 802.11 CSMA/CA uplink anomaly in heterogeneous PtMP cells** — completely inside `mac80211` with ZERO `nftables` or `ebtables` rules on the AP or CPEs.

### 1. The Big Breakthrough: Pure mac80211 `Soft-TDMA K=16 v9` + `H1 996` NAPI defer
Previously, one slow CPE (`NanoStation 5AC loco` at lower MCS/signal) choked two fast `PowerBeam 5AC Gen2` clients down to ~39 Mbps total UL on VHT20 (vs ~70.5 Mbps on stock airOS 8 flex).

`Soft-TDMA K=16 v9` supports up to 16 active STAs, measures per-STA RX airtime with an integer EWMA + 2-sample hysteresis (so fast STAs are never falsely throttled), and paces only the offending slow client's TCP ACKs right inside `mac80211`. Paired with `H1 996` (1/1000 us `ath10k-ct` NAPI defer):
- **3-STA VHT20 mixed cell UL (2 fast + 1 slow):** `39.6 -> 75.2 Mbps mean` (**`76.7 Mbps peak`, `+89.7%`**) — **+4.7 Mbps ABOVE stock airOS 8 flex (70.5 Mbps)**. Tail p99 dropped from `149-287 ms` down to `33-38 ms` (slow peer `19-21 ms`), `ath10k` IRQs **`-87.7%`**, `0%` ping loss.
- **3-STA BIDIR:** `51-56 -> 73.5-79.5 Mbps` (**`80.4 Mbps peak`, `+31% to +54%`**), IRQs **`-65%`**.
- **2-STA fast cell:** `93-95 -> 101.6-103.5 Mbps` UL (**`+7% to +10%`**), **zero false pacing (3/3)**, IRQs **`-93%`**, CPU busy **`-26 to -34 pp`**.
- **VoIP DSCP EF + 10-cycle soak (18/18 exact queue conservation):** `0` Oops, `0` slot collisions, `pending=0->0` on every window, VoIP EF p99 preserved (`7.7-30.5 ms` UL / `18.7-46.5 ms` BIDIR) while BE p99 fell `>2x` (`278-287 -> 115-139 ms`), and `SUnreclaim` stayed flat (`6460..6496 KiB`, slope `-0.29 KiB/cycle`).
- **Triple-Play live bench (Test #120: VoIP EF + 3×6 Mbps UDP TV + TCP DL/UL, 6/6 exact conservation, 0 dmesg warnings):** **`32.6 Mbps TCP mean` (+22.7% vs stock `26.6 Mbps`; `~50.6 Mbps` concurrent with `18 Mbps` UDP TV)**, **TV loss `0.00-0.29%`** (down from `2.0%` prior OpenWrt; matches stock airOS `0.1%`), **VoIP EF p50 `5.0-10.8 ms` / p99 `12.2-64.9 ms`** (vs stock airOS `960 ms` p95), `ath10k` IRQs **`-72.0%`**, `purged=0` on all 6 windows.

### 2. OpenWrt 25.12.7 + Patch 993 (Fixed the Cold-Boot / Reload Drop Bug)
- Killed the `TID 00 RX=0` race where `DELBA reason=38` dropped incoming A-MPDUs as exact CCMP replays (`120 -> 87 Mbps` after reboot/reload). Result: **32/32 clean cold-boot and wifi-reload transitions**.
- Verified **10/10 stock airOS 8 CPE admissions** onto an OpenWrt AP via our hybrid vendor-IE admitter (`5.58 s` median, `50/50` pings `0%` loss, zero drops to existing clients).

### 3. Routed CPE Performance Stack
- Removing single-port bridges (`no_both`) + `flow_offloading=1`: **`+85.9%` UL / `+68.9%` DL**, **`>3x` free CPU in DL**.
- Stacking `no_both` + pending-table opt-in + zero-`numgen` per-flow ACK pacing behind a real `airOS 8.7.25` client: **`104.1 Mbps` UL** (34-minute / `6.07M`-op soak: flat `SUnreclaim`, slope `-0.09 KiB/cycle`), CPE `sirq` **`33-35%`** (below `airOS 8`'s `44%`).

### 4. RF & Operations Wins on Real Hardware
- **AirPrism GPIO filter fix (5825 MHz):** fixed stuck cavity mask (`0110 -> 1101`) live with zero disconnects — **`+34 dB` RX jump**, link doubled **`26 -> 52 Mbps`**.
- **Dynamic per-STA channel width (`R111`, 40 -> 20 MHz, zero disconnect):** peer DL jumped **`+52.2%` (`89.4 -> 136.1 Mbps`)**, `ath10k` IRQs **`-31.8%`**.
- **Auto-Channel CSA + manual 100 ms Spectral TLV (93 B):** `30/30` pings `0%` loss during live channel switch without stalling the radio.

### 5. Honest Head-to-Head vs Stock airOS 8 (Same Rocket Prism 5AC Gen2, VHT20, 3 STAs)
| Metric | Stock airOS 8 | OpenWrt 25.12.7+993 (26/12) | openMAX v9 + H1 (30/12) | Winner |
| --- | :---: | :---: | :---: | --- |
| Idle ping p95 | `6.4 ms` | `2.14 ms` | *not re-run* | OpenWrt (`3x` lower) |
| 3-STA DL total | `105.2 Mbps` | `96.2 Mbps` | *2-STA `103.5` / 1-STA `127-131`* | airOS (`+9%` 3-STA) |
| DL loaded small-flow wait | `205 ms` | `40 ms` | *not re-run* | OpenWrt (`5x` lower) |
| **3-STA UL total (2 fast + 1 slow)** | `70.5 Mbps` | `38.8 Mbps` | **`75.2` mean / `76.7` peak** | **openMAX v9 (`+4.7 Mbps`)** |
| UL loaded small-flow / p99 | `425 ms` | `150 ms` | **`33-38 / 19-21 ms`** | **openMAX** |
| 3-STA BIDIR total | `95.2 Mbps` | `61.3 Mbps` | `73.5-79.5` (`80.4` peak) | airOS (`+15..22 Mbps`) |
| BIDIR loaded wait / p99 | `885 ms` | `200 ms` | `90-128 ms` | **openMAX** |
| Triple-play VoIP EF p95 / p99 | `960 ms` (p95) | `42.8 ms` (p95) | **`5.0-10.8 ms` p50 / `12.2-64.9 ms` p99** | **openMAX (`>15x` lower)** |
| Triple-play voice TCP | `870 ms` | `20 ms` | *not re-run (TCP Reno harness)* | OpenWrt (`43x` lower) |
| Triple-play data / TV loss | `78.7 Mbps / 0.1%` | `27.3 Mbps / 2.0%` | **`32.6 Mbps TCP + 18 Mbps TV / 0.00-0.29%`** | airOS data · **tie TV loss (`0.1%` vs `0.00-0.29%`)** |
| Routed CPE UL / `sirq` | `114-115 / 44%` | `95-96 / 50%` | `104-107 / 33-35%` | airOS `+8 Mbps` · openMAX lower CPU |
| Routed CPE DL `sirq` | `33-36%` | `72.9%` | unchanged | airOS |

*(Methodology note: 26/12 runs used the exact same TCP Reno multi-flow harness as airOS 8; 30/12 `v9` runs used `iperf3 -P 4 / --bidir -P 2` for UL/BIDIR and concurrent TCP DL/UL + 3×6 Mbps UDP TV + VoIP EF probes for Test #120 Triple-Play on the same 3-STA VHT20 cell.)*

### 6. Graveyard of Refuted Ideas (So You Don't Waste Time)
- **TCP ACK coalescing inside mac80211:** `-12%` on 3-STA BIDIR (`ack_coalesce=0` stays off).
- **Patched Xtensa radio firmware (`PB-040/050/060`):** booted cleanly on real silicon, no steady-state win over stock.
- **WMM/EDCA tuning via WMI `0x9009`:** skewed BIDIR DL/UL and raised BE p50 by `+18 ms`.
- **`WMI_PEER_PARAM_FIXED_RATE` (param 9) & RX-full TX credit:** accepted/compiled cleanly, zero real effect in fw 10.1.
- **`numgen mod >= 4` ACK thinning:** collapses legacy `Linux 2.6.32` TCP Reno CPEs to `1.3-5.5 Mbps`.
- **`ag71xx` GRO (`+11..13 pp sirq`), `eth0 pfifo_fast` (p95 `2.2 -> 18.7 ms`), blind `PDEV 500` in PtMP (hurts fairness), IPTV `CS4`/`AC_VI` marking (worse TV loss), `tcp_timestamps=0` (neutral).**

### Honest Limits
- Multi-day slab-leak soak without readable `/proc/slabinfo` remains `UNKNOWN` (we have 10-cycle and 34-minute flat `SUnreclaim` checks).
- `airOS 8` still leads 3-STA BIDIR (`95.2` vs `74-80 Mbps`) and routed CPE DL `sirq` (`33-36%` vs `66-73%`).
- All `v9` numbers are RAM-only bench runs with verified rollback; staged production canary starts next (RAM + autonomous watchdog first, one node at a time).

Full sanitized tables and methodology: https://github.com/wolverin0/openmax · https://github.com/wolverin0/openmax/blob/main/docs/WINS_VS_OPENWRT_Y_AIROS.md
Happy to answer questions on `mac80211`, `ath10k-ct`, `airOS 8` interop, or what broke along the way!
```

---

## ES texto para copiar (`r/wisp` / comunidad)

```text
Título: Avance openMAX (1.108 pruebas): Soft-TDMA K=16 v9 en mac80211 puro logra 76,7 Mb/s en subida 3-STA VHT20 (supera a airOS 8 flex: 70,5 Mb/s), cero nftables, voz EF + TV intactas y -93% interrupciones

Hola a todos — actualización grande de openMAX (https://github.com/wolverin0/openmax), nuestro proyecto abierto que corre OpenWrt + parches propios de kernel/`mac80211`/`ath10k-ct` sobre equipos Ubiquiti airMAX AC reales.

Desde la última publicación (`Stage824A`) ya superamos las **1.108 pruebas registradas** (bancos A1-B1-A2-B2 en hardware real + verificación offline) y resolvimos nuestro mayor problema contra airOS 8: **el colapso de subida en celdas multipunto heterogéneas** — todo dentro de `mac80211`, **sin reglas `nftables` ni `ebtables`**.

### Qué logramos (verificado en hardware real)
1. **`Soft-TDMA K=16 v9` + `H1 996` (hasta 16 clientes, EWMA entero + histéresis de 2 muestras):**
   - **3 antenas VHT20 subida (2 rápidas + 1 lenta):** `39,6 -> 75,2 Mb/s` media (**`76,7 Mb/s` pico, `+89,7%`**) — **`+4,7 Mb/s` por encima de airOS 8 flex (`70,5 Mb/s`)**, demora p99 de `149–287 ms` a `33–38 ms` (`19–21 ms` en la lenta), interrupciones **`-87,7%`**, `0%` pérdida.
   - **3 antenas ida y vuelta:** `51–56 -> 73,5–79,5 Mb/s` (`80,4` pico), interrupciones **`-65%`**.
   - **2 antenas rápidas:** `93–95 -> 101,6–103,5 Mb/s` subida (`+7–10%`), **cero falsos frenos (`3/3`)**, interrupciones **`-93%`**, CPU **`-26` a `-34` pts**.
   - **Voz prioritaria (DSCP EF) + soak de 10 ciclos (`18/18`):** `0` Oops, `0` colisiones, voz EF p99 preservada (`7,7–30,5 ms` UL / `18,7–46,5 ms` BIDIR) mientras BE p99 bajó **`>2×`**, y `SUnreclaim` plano (`-0,29 KiB/ciclo`).
   - **Triple-Play vivo (`Test #120`, Voz EF + 3×6 Mb/s TV UDP + TCP ida y vuelta, `6/6`, `0` avisos en `dmesg`):** **`32,6 Mb/s` TCP (`+22,7%` vs `26,6` stock; `~50,6 Mb/s` concurrentes con `18 Mb/s` TV)**, pérdida TV **`0,00–0,29%`** (iguala `airOS 0,1%`), voz EF **`5,0–10,8 ms` p50 / `12,2–64,9 ms` p99** (vs `960 ms` airOS), interrupciones **`-72,0%`**, `purged=0`.
2. **OpenWrt `25.12.7` + parche `993`:** eliminó la caída `120 -> 87 Mb/s` tras reiniciar/recargar radio (`32/32` ciclos limpios) + **`10/10` admisiones de clientes airOS 8 de fábrica**.
3. **Antena de casa enrutada:** quitar puentes de 1 puerto + `flow_offloading=1` (**`+85,9%` UL / `+68,9%` DL**, `>3×` CPU libre en bajada) y stack `no_both + pace400`: **`104–107 Mb/s` UL** con `33–35%` de CPU `sirq` (por debajo del `44%` de airOS 8), soak de `34 min` plano (`-0,09 KiB/ciclo`).
4. **RF y operación:** corrección AirPrism (`+34 dB` RX / `26 -> 52 Mb/s`, `0` cortes), ancho dinámico por cliente `R111` `40 -> 20 MHz` (`+52,2%` bajada al vecino, `-31,8%` IRQ, sin desconexión) y Auto-Channel CSA (`30/30` pings `0%`) + Spectral manual `100 ms`.

### Qué probamos y descartamos (honesto)
Compactar ACKs (`-12%` en ida y vuelta), firmware Xtensa parcheado (arrancó pero sin mejora en régimen), tuning WMM/EDCA, tasa fija `WMI_PEER_PARAM_FIXED_RATE` (sin efecto en el chip), `numgen mod >= 4` (rompe TCP Reno `2.6.32`), `ag71xx GRO` (`+11..13 pp` CPU), `eth0 pfifo_fast`, ráfaga `PDEV 500` ciega en PtMP, marcar TV `CS4`/`AC_VI` y quitar `tcp_timestamps`.

### Límites honestos (dónde todavía gana airOS 8)
- Ida y vuelta 3 antenas: `airOS 95,2 Mb/s` vs nuestro `73,5–80,4 Mb/s` (con demora `90–128 ms` vs `885 ms`).
- CPU en bajada de antena de casa enrutada: `airOS 33–36%` vs nuestro `66–73%`.
- Carga Triple (Voz+TV+Datos): con `v9 + H1` (`#120`, arnés `iperf3`), igualamos pérdida TV (`0,00–0,29%` vs `0,1%`) y mantenemos voz EF **`12,2–64,9 ms` p99** (vs `960 ms` p95 airOS), pero airOS siguió arriba en datos TCP crudos en el arnés `26/12` (`78,7 Mb/s`).
- Fuga de memoria multi-día sin `/proc/slabinfo` sigue `UNKNOWN`.

Tablas completas y metodología: https://github.com/wolverin0/openmax
```

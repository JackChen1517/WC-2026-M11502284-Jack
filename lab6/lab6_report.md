# Lab 6 — NTN Initial Access and RRC Connection Setup

**Environment:** Ubuntu · OpenAirInterface (OAI) **v2.4.0** · RFsimulator with the `SAT_LEO_TRANS` channel model · OAI 5G Core (docker) · Wireshark 4.x (MAC-NR-FRAMED decoding enabled)
**Evidence (all from one run on 2026-12-02):** [`Lab6-NTN-ue.log`](logs/Lab6-NTN-ue.log) · [`Lab6-NTN-gnb.log`](logs/Lab6-NTN-gnb.log) · [`Lab6-NTN-macnr.pcap`](logs/Lab6-NTN-macnr.pcap) · [`Lab6-NTN.raw`](logs/Lab6-NTN.raw)

> **Lab objective:** Use the OAI RFsimulator to create a transparent LEO satellite channel and observe how a UE performs synchronization, reads system information (including the NTN-specific **SIB19**), completes Random Access and establishes an RRC connection under long propagation delay and large Doppler shift. The lab ends at `RRCSetupComplete` / `RRC_CONNECTED`.

```text
Load the LEO satellite channel model
→ Cell search / initial synchronization
→ MIB / SIB1 / SIB19
→ Msg1 PRACH
→ Msg2 RAR
→ Msg3 RRCSetupRequest
→ Msg4 RRCSetup
→ RRCSetupComplete
→ RRC_CONNECTED
```

---

## Summary of findings

| Item | Source | Value |
|---|---|---|
| LEO channel | UE log L70 / L78 / L86 | `SAT_LEO_TRANS`, orbit **600 km**, configured delay **20 ms**, first DL delay **18.885 ms**, Doppler **57.341 kHz** |
| Initial sync | UE log L99 | successful, **PCI = 0** |
| MIB / SIB1 | Wireshark frames **1** / **2** | BCH / DL-SCH, TAC **40960** (0x00a000) |
| SIB19 | Wireshark frame **2592** (SFN 273) ↔ UE log L111 | Koffset **40**, ta-Common **4622838**, ta-CommonDrift **−230429**, `positionVelocity-r17` |
| NTN timing pre-compensation | UE log L114 | `k_offset = 40 slots`, total TA **37.648 ms** (289108 samples) |
| Msg1 PRACH | UE log L117 / L120 | **2** transmissions: 273.4 preamble 33 (no RAR) → **287.4 preamble 53** (success) |
| PRACH (gNB tracer) | Wireshark frame **2609** | RAPID **53**, attempt 0 |
| Msg2 RAR | Wireshark frame **2610** | RA-RNTI 0x003f, RAPID 53, TA 0, **TC-RNTI 0x43b7** |
| Msg3 RRCSetupRequest | Wireshark frame **2617** (292.9) | RNTI 0x43b7, randomValue, mo-Signalling — **48 slots after Msg2** (Koffset) |
| Msg4 RRCSetup | Wireshark frame **2618** (293.8) | RNTI 0x43b7, Contention Resolution, transaction ID 1, SRB1 |
| RRCSetupComplete | Wireshark frame **2639** (309.0) | RNTI 0x43b7, transaction ID 1, selectedPLMN-Identity 1 |
| RA success / RRC state | UE log L127 / L128 / L130 / L133 | RA succeeded → RRCSetup received → `NR_RRC_CONNECTED` → RRCSetupComplete generated |

---

## 4. Start the NTN System and Collect Data

The OAI 5G Core was started first (`docker compose up -d` in `oai-cn5g/`) so that the normal SA UE procedure could run; the Core is not analysed in this lab. All RAN commands were run from the OAI root directory (`~/wc_2026/openairinterface5g-v2.4.0`), in three terminals, in the order of the handout: **A** gNB → **B** T-tracer recorder → **C** NR UE.

### 4.1–4.3 gNB and T-tracer (exactly as in the handout)

```bash
mkdir -p lab6-artifacts

# Terminal A
sudo -E env RFSIMULATOR=server stdbuf -oL -eL \
  ./cmake_targets/ran_build/build/nr-softmodem \
  -O ci-scripts/conf_files/gnb.sa.band254.u0.25prb.rfsim.ntn-leo.conf \
  --rfsim \
  --gNBs.[0].plmn_list.[0].mcc 208 \
  --gNBs.[0].plmn_list.[0].mnc 95 \
  --gNBs.[0].tracking_area_code 40960 \
  --gNBs.[0].amf_ip_address.[0].ipv4 192.168.70.133 \
  --gNBs.[0].NETWORK_INTERFACES.GNB_IPV4_ADDRESS_FOR_NG_AMF 192.168.70.129 \
  --gNBs.[0].NETWORK_INTERFACES.GNB_IPV4_ADDRESS_FOR_NGU 192.168.70.129 \
  --T_stdout 2 \
  2>&1 | tee lab6-artifacts/Lab6-NTN-gnb.log

# Terminal B
./cmake_targets/ran_build/build/common/utils/T/tracer/record \
  -d common/utils/T/T_messages.txt \
  -o lab6-artifacts/Lab6-NTN.raw \
  -on WIRESHARK
```

### 4.4 NR UE — two adjustments required by OAI v2.4.0

```bash
# Terminal C
sudo -E stdbuf -oL -eL \
  ./cmake_targets/ran_build/build/nr-uesoftmodem \
  -O targets/PROJECTS/GENERIC-NR-5GC/CONF/ue.conf \
  --band 254 -C 2488400000 --CO -873500000 -r 25 --numerology 0 --ssb 60 \
  --rfsim \
  --rfsimulator.serveraddr 127.0.0.1 \
  --rfsimulator.prop_delay 20 \
  --rfsimulator.options chanmod \
  --time-sync-I 0.1 \
  --ntn-initial-time-drift -46 \
  --autonomous-ta \
  --initial-fo 57340 \
  --cont-fo-comp 2 \
  2>&1 | tee lab6-artifacts/Lab6-NTN-ue.log
```

All parameter values are the same as in the handout. Two problems came up during the first runs and were fixed by troubleshooting. Problem 1 has since been corrected in the handout itself (course repo commit `ce98813`, 2026-12-02), and the command above matches the corrected handout. Problem 2 is the only remaining difference: the extra `--autonomous-ta` flag.

| # | Symptom with the handout command | Root cause | Fix |
|---|---|---|---|
| 1 | UE printed `[CONFIG] unknown option: --rfsimulator.[0].serveraddr` (also `prop_delay`, `options`), kept `synch Failed`, then exited | In OAI v2.4.0 the RFsimulator section is a single (non-indexed) section — option names are `rfsimulator.serveraddr`, `rfsimulator.prop_delay`, `rfsimulator.options` (`radio/rfsimulator/simulator.c:94-102`). The indexed `[0]` form belongs to newer OAI. Because the options were rejected, neither the 20 ms delay nor the LEO channel model was loaded. | Drop the `.[0]` index (same values, same effect — proven by UE log L70–L78: `SAT_LEO_TRANS`, `propagation delay 20 ms`). **The TA later made the same correction in the handout** (`ce98813`), so this is no longer a deviation. |
| 2 | Sync, SIB1 and SIB19 succeeded, but **all 214 PRACH attempts failed**: `Received RAR preamble (46) doesn't match the intended RAPID (45)` (off by 1–3 every time); after T300 expiry the UE re-synchronised and crashed: `UL__actor: segfault … in nr-uesoftmodem` ([`logs/troubleshooting-ue-segfault.txt`](logs/troubleshooting-ue-segfault.txt)) | Without autonomous TA update the UE's uplink timing drifts by ≈ −92 µs/s (twice the −46 µs/s DL drift) between SIB19 reception and the PRACH occasion. A timing error larger than the preamble cyclic shift makes the gNB correlate the sequence as a *neighbouring* preamble index, so every RAR carried the wrong RAPID. | Add `--autonomous-ta`, which the OAI v2.4.0 documentation requires for LEO (`doc/RUNMODEM.md:143` and `:359`; official example command at `:370`; excerpt in [`logs/troubleshooting-oai-runmodem-leo.txt`](logs/troubleshooting-oai-runmodem-leo.txt)). With it, RA succeeded on the second PRACH. |

Before the successful run, all three components were stopped and the old artifacts deleted, so the log, raw and PCAP files below all come from **one clean run**.

### 4.5 Confirm the RRC Setup result

```bash
grep -nE \
'SAT_LEO|propagation delay|Doppler|Initial sync successful|SIB1 decoded|SIB19|4-Step RA procedure succeeded|Received NR_RRCSetup|State = NR_RRC_CONNECTED|Generating RRCSetupComplete' \
lab6-artifacts/Lab6-NTN-ue.log
```

All six mandatory lines are present (full output: [`logs/sec4.5-rrc-setup-check.txt`](logs/sec4.5-rrc-setup-check.txt)):

```text
99:[PHY]    Initial sync successful, PCI: 0
111:[NR_RRC] Found SIB19
127:[MAC]    [UE 0][293.8][RAPROC] 4-Step RA procedure succeeded. CBRA: Contention Resolution is successful.
128:[NR_RRC] [UE0][RAPROC] Logical Channel DL-CCCH (SRB0), Received NR_RRCSetup
130:[NR_RRC] State = NR_RRC_CONNECTED
133:[NR_RRC] [UE 0][RAPROC] Logical Channel UL-DCCH (SRB1), Generating RRCSetupComplete (bytes32)
```

### 4.6–4.7 Stop and convert

Stopped with `Ctrl+C` in the order UE → recorder → gNB, then converted with the handout command:

```bash
./cmake_targets/ran_build/build/common/utils/T/tracer/macpdu2wireshark \
  -d common/utils/T/T_messages.txt \
  -i lab6-artifacts/Lab6-NTN.raw \
  -no-bind \
  -to-file lab6-artifacts/Lab6-NTN-macnr.pcap
ls -lh lab6-artifacts/Lab6-NTN*
```

```text
-rw-rw-r-- 1 ubuntu ubuntu  58K Dec  2 01:05 Lab6-NTN-gnb.log
-rw-rw-r-- 1 ubuntu ubuntu 1.1M Dec  2 01:06 Lab6-NTN-macnr.pcap
-rw-rw-r-- 1 ubuntu ubuntu 1.1M Dec  2 01:05 Lab6-NTN.raw
-rw-rw-r-- 1 ubuntu ubuntu  41K Dec  2 01:05 Lab6-NTN-ue.log
```

The PCAP holds 10 430 packets over 132.6 s. Wireshark setup used: **Analyze → Enabled Protocols** → `mac_nr_framed`; **Preferences → Protocols → MAC-NR** → decode BCCH/PCCH/CCCH with NR RRC and dissect SRB SDUs; **RLC-NR** → call PDCP for SRB, call RRC for CCCH, reassemble AM frames.

> Note on Wireshark context: the tracer labels every MAC-NR PDU `Radio Type: TDD (2)` although band 254 is FDD. This is a fixed value written by OAI's `macpdu2wireshark`; it does not affect decoding of the RRC content.

---

## Task 1: LEO Channel and Initial Synchronization — 15 points

### Step 1: Find the LEO channel and synchronization evidence

```bash
grep -nE \
'SAT_LEO_TRANS|propagation delay|Downlink delay|Initial sync successful' \
lab6-artifacts/Lab6-NTN-ue.log | head -n 10
```

![UE log: SAT_LEO_TRANS orbit height 600 km (L70, L75), propagation delay 20 ms (L78), first Downlink delay 18.885 ms with Doppler 57.341 kHz (L86), Initial sync successful PCI 0 (L99)](images/task1-leo-sync-log.png)

*Lines 70/75 show that both channel instances (`rfsimu_channel_enB0` for UL, `rfsimu_channel_ue0` for DL, lines 71/76) use the `SAT_LEO_TRANS` model at 600 km. Line 78 shows the RFsimulator delay of 20 ms (153 600 samples). Line 86 is the first time-varying output of the satellite model: DL delay 18.885 ms and Doppler 57.341 kHz. Line 99 shows initial sync succeeded on PCI 0. The later lines (88, 136, 141…) show the delay shrinking by ≈ 46 µs every second as the satellite approaches.* Full output: [`logs/task1-leo-sync.txt`](logs/task1-leo-sync.txt)

```text
Satellite orbit height        = 600 km
Configured propagation delay  = 20 ms
Observed downlink delay       = 18.885125 ms   (first "Downlink delay", line 86)
Observed DL Doppler shift     = 57.341459 kHz  (line 86)
PCI                           = 0              (line 99)
```

**Answers**

1. **`propagation delay` vs the first `Downlink delay`.**
   - **`propagation delay 20.000000 ms, 153600 samples`** (line 78) is the **static, configured** RFsimulator delay (`--rfsimulator.prop_delay 20`). At startup the simulator reserves this fixed offset in its sample buffer (20 ms × 7.68 Msps = 153 600 samples). It is an upper bound/budget, not a physical measurement.
   - **`Downlink delay 18.885125 ms`** (line 86) is the **actual, time-varying** one-way delay calculated by the `SAT_LEO_TRANS` model at that instant: gNB → satellite (feeder link) + satellite → UE (service link), from the satellite's position on its 600 km circular orbit. Doppler is computed in the same step (57.341 kHz at 2488.4 MHz corresponds to ≈ 6.9 km/s radial velocity).
   - They differ because one is a **fixed configuration value** and the other is the **geometry-dependent delay at a given moment**. The satellite moves at ≈ 7.5 km/s, so the delay changes continuously: 18.885 → 18.839 → 18.793 → 18.747 ms (lines 86, 88, 136, 141, one second apart), a drift of ≈ −46 µs/s, which is exactly the `--ntn-initial-time-drift -46` given to the UE. The 20 ms configuration only needs to be larger than any delay the model will produce.
2. **Proof of cell synchronization:** line **99 `Initial sync successful, PCI: 0`**. It is printed only after the UE has detected PSS/SSS (physical cell ID 0) and decoded the PBCH, despite the 18.9 ms delay and 57.3 kHz offset; the preceding lines in the log show `Measured Carrier Frequency offset 57341 Hz` and `UE synchronized!`. Line 104 `SIB1 decoded` confirms that downlink reception keeps working after sync.

---

## Task 2: NR and NTN System Information — 20 points

### Step 1: Find MIB and SIB1 — 8 points

Display filter:

```wireshark
nr-rrc.mib_element || nr-rrc.systemInformationBlockType1_element
```

![Wireshark frame 1: MAC-NR BCCH PDU (3 bytes, on BCH transport), Context NO-RNTI SFN 18, Transport channel BCH, BCCH-BCH-Message → mib](images/task2-step1-mib.png)

*Frame 1 is the MIB: `MAC-NR BCCH PDU (3 bytes, on BCH transport)`, `[Transport channel: BCH (0)]`, no RNTI. `mib` carries `subCarrierSpacingCommon = scs15or60` (15 kHz, numerology 0), `ssb-SubcarrierOffset = 0`, `pdcch-ConfigSIB1` (`controlResourceSetZero = 2`, `searchSpaceZero = 2`) and `cellBarred = notBarred`.*

![Wireshark frame 2: MAC-NR BCCH PDU on DL-SCH transport, SI-RNTI, BCCH-DL-SCH-Message → systemInformationBlockType1 → cellAccessRelatedInfo with trackingAreaCode 00a000](images/task2-step1-sib1.png)

*Frame 2 is SIB1: `MAC-NR BCCH PDU (107 bytes, on DL-SCH transport)` addressed to **SI-RNTI**, `BCCH-DL-SCH-Message → systemInformationBlockType1`. `cellAccessRelatedInfo` gives `trackingAreaCode = 00a000` (40960, the value passed to the gNB with `--gNBs.[0].tracking_area_code 40960`) and `cellIdentity = 000bc614e` (12345678). `si-SchedulingInfo` and `servingCellConfigCommon` (collapsed) contain the SI schedule and the band-254 FDD/RACH configuration.*

```text
MIB frame number          = 1
MIB transport channel     = BCH
SIB1 frame number         = 2
SIB1 transport channel    = DL-SCH (SI-RNTI)
SIB1 trackingAreaCode     = 0x00a000 (40960)
```

**Answers**

1. **Why MIB and SIB1 repeat:** they are **broadcast**, not sent to a particular UE. The gNB cannot know when a UE will power on, re-synchronise or arrive in the cell, so it transmits them periodically — in this capture a MIB/SIB1 pair appears about every 20–30 ms (frames 1/2, 3/4, 5/6 …; 4 344 of each in 132 s). Repetition also allows the UE to combine copies and to re-check for changes (`systemFrameNumber` changes in every MIB). In this run the UE actually started after the gNB, and it still found MIB/SIB1 immediately because they are always on the air.
2. **Why MIB and SIB1 are still mandatory in NTN:** NTN reuses the NR air interface. The **MIB** gives the SFN and the location of CORESET#0/SearchSpace#0 needed to find the PDCCH that schedules SIB1. **SIB1** tells the UE whether it may access the cell (PLMN, TAC, cell ID, `cellBarred`), gives the common UL/DL configuration and `rach-ConfigCommon` (PRACH occasions, preambles, RAR window), and contains the **SI scheduling** that tells the UE when the other SIBs — including **SIB19** — are transmitted. Without MIB → no SIB1; without SIB1 → no SIB19 and no RACH configuration, so the NTN UE cannot even begin Random Access.

### Step 2: Find SIB19 — 12 points

Display filter `nr-rrc`, then `Ctrl+F` → Packet details / String → `sib19`. The search first hits frame 18 (broadcast before the UE started); the copy shown here is **frame 2592** (SFN 273), which is exactly the SIB19 the UE decoded at UE log line 110–111 (`273:0 Decoding SI` → `Found SIB19`).

![Wireshark frame 2592: System Information [SIB19], MAC-NR BCCH PDU on DL-SCH, SFN 273, sib19-v1700 → ntn-Config-r17 with epochTime, ntn-UlSyncValidityDuration s5, cellSpecificKoffset 40, ta-Info (ta-Common 4622838, ta-CommonDrift -230429, ta-CommonDriftVariant 1107), ephemerisInfo positionVelocity-r17](images/task2-step2-sib19.png)

*Frame 2592 is a `SystemInformation` message on DL-SCH (SI-RNTI, SFN 273 slot 0) whose only item is `sib19-v1700`. Under `ntn-Config-r17`: `epochTime-r17` (SFN 273, subframe 0 — the reference time of the assistance data), `ntn-UlSyncValidityDuration-r17 = s5`, `cellSpecificKoffset-r17 = 40`, `ta-Info-r17` (`ta-Common-r17 = 4622838`, `ta-CommonDrift-r17 = −230429`, `ta-CommonDriftVariant-r17 = 1107`) and `ephemerisInfo-r17 = positionVelocity-r17` (X/Y/Z position and VX/VY/VZ velocity of the satellite).*

```text
SIB19 frame number               = 2592
Transport channel                = DL-SCH (SI-RNTI)
ntn-UlSyncValidityDuration-r17   = s5  (5 s)
cellSpecificKoffset-r17          = 40  (slots at 15 kHz = 40 ms)
ta-Common-r17                    = 4622838  (× 4.072 ns ≈ 18.824 ms)
ta-CommonDrift-r17               = -230429  (× 0.2 ns/s ≈ -46.09 µs/s)
ephemerisInfo-r17 type           = positionVelocity-r17
```

Decoded ephemeris (granularity 1.3 m / 0.06 m/s): position ≈ (0, −2 821.7, 6 381.9) km, velocity ≈ (0, 6 912.5, 3 056.2) m/s → |v| ≈ 7.56 km/s, a LEO speed. This matches the simulator's own satellite state at that time (UE log line 135: position (0, −2 816 980, 6 384 019) m, velocity (0, 6 914.7, 3 051.2) m/s).

UE-log confirmation:

```bash
grep -n -m1 'Found SIB19' \
  lab6-artifacts/Lab6-NTN-ue.log

grep -n -m1 'timing_advance_ntn:' \
  lab6-artifacts/Lab6-NTN-ue.log | fold -w 110

grep -n -m1 'k_offset' \
  lab6-artifacts/Lab6-NTN-ue.log | fold -w 110
```

![UE log: line 111 Found SIB19; handout grep for timing_advance_ntn returns nothing in OAI v2.4.0; line 114 k_offset = 40 ms (40 slots), total_ta_ms = 37.648394 ms, total_ta_drift = -92.171622 µs/s, computed timing_advance = 289108 samples](images/task2-step2-sib19-ue-log.png)

*Line 111: the UE found SIB19. The handout's second grep (`timing_advance_ntn:`) returns nothing because OAI **v2.4.0** prints the same NTN timing calculation with a different format; the third grep finds it at **line 114**: `k_offset = 40 ms (40 slots), total_ta_ms = 37.648394 ms, total_ta_drift = −92.171622 µs/s, total_ta_drift_variant = 0.044296 µs/s², ms_since_epoch = 44 ms, computed timing_advance = 289108 samples`. Line 113 (`val430:5 s, T430:5000 ms`) shows that the UE also started the UL-sync validity timer T430 from `ntn-UlSyncValidityDuration = s5`.* Saved as [`logs/task2-sib19-ue.txt`](logs/task2-sib19-ue.txt)

**Answers**

1. **What SIB19 adds beyond MIB/SIB1:** MIB/SIB1 describe the **cell** (timing, access rights, radio configuration, RACH resources). SIB19 (Rel-17 `ntn-Config-r17`) describes the **satellite link**: *where the satellite is and how it moves* (ephemeris: position/velocity at `epochTime`), *the common delay and its drift* between the gNB reference point and the satellite (`ta-Common`, `ta-CommonDrift`, `ta-CommonDriftVariant`), the *extra scheduling offset* for the long RTT (`cellSpecificKoffset`), and *how long this assistance data is valid* (`ntn-UlSyncValidityDuration`). It is uplink-synchronisation assistance information, which a terrestrial cell does not need.
2. **Why an NTN UE needs timing/drift and position/velocity:** the uplink must arrive at the gNB aligned to its slot grid. In a terrestrial cell the RTT is a few µs, so the gNB can measure it from the PRACH and send a small TA in the RAR. Here the round trip is ≈ 37.6 ms — thousands of times larger than the PRACH cyclic-prefix/cyclic-shift tolerance — so the gNB could not detect the preamble correctly if the UE transmitted without correction (this is exactly what happened in the failed run in §4.4). The UE therefore **pre-compensates** its UL timing itself: `ta-Common` covers the feeder link (gNB ↔ satellite); the **ephemeris + the UE's own position** (`position0` in `ue.conf`) give the service-link distance; the **drift terms** let it keep the timing correct as the satellite moves (here −92 µs/s). Velocity also determines the **Doppler**, which the UE must pre-compensate on the uplink (`--cont-fo-comp 2`). Line 114 is the result: `total_ta_ms = 37.648 ms` ≈ ta-Common 18.82 ms + service-link round trip ≈ 18.83 ms, applied as 289 108 samples.
3. **`cellSpecificKoffset-r17` vs `k_offset`:** yes — Wireshark frame 2592 shows `cellSpecificKoffset-r17: 40` and UE log line 114 shows `k_offset = 40 ms (40 slots)`. The UE log line is printed immediately after `Found SIB19` (line 111) for the SIB19 at SFN 273, i.e. the *same* message as frame 2592. The match proves that the UE **decoded the SIB19 that the gNB broadcast and applied its values** in its timing calculation (Koffset in slots; `total_ta_drift` ≈ 2 × `ta-CommonDrift`), rather than using defaults. The effect is visible later in Msg3 timing (Task 3/5): Msg3 is scheduled 40 slots later than it would be without Koffset.

---

## Task 3: Random Access — 20 points

### Step 1: Find Msg1 PRACH — 10 points

```bash
grep -nE 'PRACH' \
  lab6-artifacts/Lab6-NTN-ue.log
```

![UE log: two PRACH transmissions — line 117 frame.slot 273.4 preambleIndex 33 (RO symbol 4, line 116) and line 120 frame.slot 287.4 preambleIndex 53 (RO symbol 6, line 119)](images/task3-step1-prach-log.png)

*The UE transmitted PRACH twice. Line 116/117: occasion frame 273 slot 4 symbol 4, preambleIndex 33 — sent 4 slots after SIB19 was decoded at 273.0; line 118 (`RAR reception failed`) shows no matching RAR arrived. Line 119/120: occasion frame 287 slot 4 symbol 6, preambleIndex 53 — this is the successful chain (line 124 `Found RAR with the intended RAPID 53`).* Saved as [`logs/task3-prach.txt`](logs/task3-prach.txt)

```text
Number of PRACH transmissions in UE log = 2   (lines 117 and 120)
Successful-chain PRACH frame.slot       = 287.4
Successful-chain preambleIndex          = 53
```

Wireshark (no display filter, `Ctrl+F` → Packet details / String → `RACH Preamble chosen`):

![Wireshark frame 2609: MAC-LTE RACH Preamble chosen for UE 0 (RAPID=53, attempt=0), Context Uplink SFN 287 subframe 4](images/task3-step1-rach-preamble.png)

*Frame 2609 is the gNB T-tracer's PRACH event (encoded by OAI with the MAC-LTE framing, so Wireshark shows `MAC-LTE`): `RACH Preamble chosen for UE 0 (RAPID=53, attempt=0)`, uplink, SFN 287 subframe/slot 4 — the same occasion as UE log line 120. It is followed directly by the RAR (frame 2610).*

```text
PRACH tracer frame number = 2609
RAPID                     = 53
RACH Attempt Number       = 0
```

**Answers**

1. **Matching preamble:** the **second** transmission, UE log line 120 (`frame.slot 287.4, preambleIndex = 53`), matches the tracer's `RAPID = 53` at SFN 287 slot 4 (frame 2609). gNB log line 208 confirms it independently: `287.4 Initiating RA procedure with preamble 53 … delay 0 start symbol 6`. Same preamble, same frame.slot, same symbol → the UE's Msg1 at 287.4 is the one the gNB detected and answered; this is the RA chain that leads to the RAR, Msg3 and Msg4 below. `delay 0` also shows that the UE's SIB19-based timing pre-compensation was accurate: the 37.6 ms round trip was removed before the preamble reached the gNB.
2. **Can we conclude the other PRACH was never sent? — No.** The gNB tracer only records a preamble that the gNB **detected** (it emits the `RACH Preamble chosen` event when its PRACH detector finds a preamble and starts RA — gNB log has only one `Initiating RA` line, L208). UE log line 117 shows that the UE PHY actually **placed** preamble 33 in its TX buffer at 273.4. Absence at the receiver ≠ absence at the transmitter: the first preamble was transmitted only ≈ 4 ms after SIB19 was applied, and over a LEO link a small residual timing or frequency error, or the energy falling below the detection threshold, is enough for the gNB to miss it (in the failed run of §4.4 the gNB even detected such preambles as the *wrong* index). The UE treated it as an ordinary failed attempt (`RAR reception failed`, line 118) and retried at the next occasion — normal Rel-15 RA behaviour. Also note the tracer reports `attempt = 0`: the attempt counter is from the gNB's point of view, which saw only one attempt.

### Step 2: Find Msg2 RAR — 10 points

`Ctrl+F` → Packet details / String → `MAC-NR RAR`:

![Wireshark frame 2610: MAC-NR RAR, Context RA-RNTI 0x003f (63) SFN 288 slot 1, Backoff Indicator subheader, RAPID subheader with RAPID 53, Timing Advance 0, UL grant, Temporary C-RNTI 0x43b7 (17335)](images/task3-step2-rar.png)

*Frame 2610 is the Random Access Response on DL-SCH to **RA-RNTI 0x003f (63)** at SFN 288 slot 1. It has a Backoff-Indicator subPDU (BI = 5 ms) and one RAPID subPDU: **RAPID 53**, **Timing Advance 0**, the Msg3 UL grant (frequency allocation 175, time allocation 0, MCS 1, TPC 0 dB) and **Temporary C-RNTI 0x43b7 (17335)**. RA-RNTI = 1 + s_id + 14·t_id = 1 + 6 + 14·4 = 63 matches the PRACH occasion (symbol 6, slot 4) of line 119.*

```text
RAR frame number   = 2610
RA-RNTI            = 0x003f (63)
RAPID              = 53
Timing Advance     = 0
Temporary C-RNTI   = 0x43b7 (17335)
```

**Answers**

1. **RAPID vs preambleIndex:** yes — RAR `RAPID = 53` equals the successful-chain `preambleIndex = 53` (UE log L120) and the tracer RAPID 53 (frame 2609). Because the RAR is addressed to the RA-RNTI of that PRACH occasion *and* carries the RAPID of that preamble, the UE knows this response is for its own Msg1 (UE log L124: `[288.1] Found RAR with the intended RAPID 53`). The UL grant and the Temporary C-RNTI in this subPDU are therefore valid for this UE. (Contrast with the failed run in §4.4, where the RAPID did not match and the UE discarded the RAR.) The RAR TA is 0 because the UE had already applied the full NTN timing advance from SIB19 (Task 2), so the gNB measured no residual offset (gNB L211 `timing_offset = 0`).
2. **Purpose of the Temporary C-RNTI:** it is the identity the gNB provisionally assigns to the UE(s) that sent preamble 53. The UE uses it to scramble/address **Msg3** on the granted PUSCH and to monitor the PDCCH for **Msg4**. Several UEs could have picked the same preamble, so the identity is only "temporary" until contention is resolved; after a successful Msg4 it becomes the UE's **C-RNTI**. The same RNTI must appear again as the **Context RNTI of Msg3 `RRCSetupRequest`** (frame 2617), and then of **Msg4 `RRCSetup`** (frame 2618) and **`RRCSetupComplete`** (frame 2639).

---

## Task 4: RRC Connection Setup — 20 points

### Step 1: Find Msg3 RRCSetupRequest — 5 points

Display filter `nr-rrc.rrcSetupRequest_element`:

![Wireshark frame 2617: MAC-NR UL-SCH, Context Uplink RNTI 0x43b7 SFN 292 slot 9, LCID 52 CCCH (48 bits), UL-CCCH-Message → rrcSetupRequest, ue-Identity randomValue 9a88c1affe…, establishmentCause mo-Signalling](images/task4-step1-rrc-setup-request.png)

*Frame 2617 is Msg3 on the UL-SCH at SFN 292 slot 9, Context RNTI **0x43b7**. The MAC subheader is LCID 52 = CCCH (48-bit SDU, SRB0); the SDU is `UL-CCCH-Message → rrcSetupRequest` with `ue-Identity = randomValue` (39-bit random value `9a88c1affe…`, since the UE has no 5G-S-TMSI yet) and `establishmentCause = mo-Signalling`.*

```text
RRCSetupRequest frame number = 2617
Context RNTI                 = 0x43b7 (17335)
ue-Identity type             = randomValue
establishmentCause           = mo-Signalling
```

**Answers**

1. **Context RNTI vs RAR Temporary C-RNTI:** yes, both are **0x43b7**. The UE transmitted Msg3 with the Temporary C-RNTI it received in the RAR (frame 2610), on the PUSCH granted there: the gNB scheduled it in the RAR (gNB L210 `Msg3 scheduled at 292.9 (288.1 TDA 0)`) and received it at exactly that slot (gNB L212 `292.9 PUSCH with TC_RNTI 0x43b7 received correctly`; UE L126 `[292.9] RA-Msg3 transmitted`). This shows Msg3 belongs to the same RA chain as preamble 53 / RAR 2610.
2. **Is the RRC connection complete after RRCSetupRequest? — No.** Msg3 is only a *request*. At this point (i) contention is unresolved — another UE might have used the same preamble and TC-RNTI, (ii) the gNB has not yet accepted the request or created the configuration, and (iii) no SRB1 exists, so no dedicated signalling is possible. The connection requires Msg4 `RRCSetup` (contention resolution + SRB1/cell-group config) and the UE's `RRCSetupComplete` on SRB1. Indeed the UE keeps running T300 after Msg3; if Msg4 did not arrive, T300 would expire and the attempt would fail (as in the failed run of §4.4).

### Step 2: Find Msg4 RRCSetup — 6 points

Display filter `nr-rrc.rrcSetup_element`:

![Wireshark frame 2618: MAC-NR DL-SCH (Contention Resolution), Context Downlink RNTI 0x43b7 SFN 293 slot 8, UE Contention Resolution Identity 19a88c1affe6, DL-CCCH-Message → rrcSetup, rrc-TransactionIdentifier 1, radioBearerConfig → srb-ToAddModList → srb-Identity 1, masterCellGroup](images/task4-step2-rrc-setup.png)

*Frame 2618 is Msg4 on DL-SCH at SFN 293 slot 8 to RNTI **0x43b7**. The first MAC subPDU is the **UE Contention Resolution Identity** CE (LCID 62) = `19a88c1affe6`; the second is the CCCH SDU (166 bytes) carrying `DL-CCCH-Message → rrcSetup` with `rrc-TransactionIdentifier = 1`, `radioBearerConfig → srb-ToAddModList → srb-Identity = 1`, and `masterCellGroup` (RLC bearer for SRB1, MAC/PHY cell-group configuration).*

```text
RRCSetup frame number          = 2618
Context RNTI                   = 0x43b7 (17335)
rrc-TransactionIdentifier      = 1
Contention Resolution present  = Yes  (UE Contention Resolution Identity 19a88c1affe6)
SRB identity                   = 1
```

**Answers**

1. **Direction and role:** **gNB → UE** (Direction: Downlink, DL-CCCH). It is **Msg4**, the last message of the 4-step contention-based RA and, at the same time, the gNB's answer to the RRC connection request. It tells the UE that *its* Msg3 won the contention and gives it the configuration needed to enter RRC_CONNECTED. UE log L127–L128: `[293.8] 4-Step RA procedure succeeded. CBRA: Contention Resolution is successful.` → `Received NR_RRCSetup`.
2. **What the gNB completes and configures:**
   - **Completes contention resolution.** The Contention Resolution Identity `19a88c1affe6` is an echo of the first 48 bits of the UE's Msg3 CCCH SDU — byte-for-byte the SDU in frame 2617 (`19 a8 8c 1a ff e6`, which contains randomValue `9a88c1affe…`). Only the UE whose Msg3 matches keeps 0x43b7, which now becomes its **C-RNTI**; any other UE that used preamble 53 backs off.
   - **Configures the RRC connection.** `RRCSetup` with transaction ID 1 establishes **SRB1** (`srb-ToAddModList`, srb-Identity 1) and the **`masterCellGroup`** (RLC-AM bearer for SRB1 on logical channel 1, MAC and physical-layer dedicated configuration). With SRB1 the UE can now send dedicated, acknowledged signalling — the first one is RRCSetupComplete. The gNB has also created the UE context (gNB L218 `Create UE context … rnti 43b7`, L220 `Send RRC Setup`).

### Step 3: Find RRCSetupComplete — 5 points

Display filter `nr-rrc.rrcSetupComplete_element`:

![Wireshark frame 2639: MAC-NR UL-SCH, Context Uplink RNTI 0x43b7 SFN 309, RLC-NR UL AM SRB:1 last segment (3 fragments #2632, #2634, #2639), PDCP-NR SRB-1 uplink signalling, UL-DCCH-Message → rrcSetupComplete, rrc-TransactionIdentifier 1, selectedPLMN-Identity 1, dedicatedNAS-Message](images/task4-step3-rrc-setup-complete.png)

*Frame 2639: `MAC-NR UL-SCH`, Context Uplink, RNTI **0x43b7**, SFN 309 slot 0; `RLC-NR UEId=1 [UL] [AM] SRB:1` (last segment — the 38-byte RLC SDU was reassembled from frames 2632, 2634 and 2639 because the early UL grants were small); `PDCP-NR` with `[Configuration: … SRB-1 (direction=Uplink, plane=Signalling)]`, MAC-I present (NIA0 → 0x00000000, AS security not yet active); `UL-DCCH-Message → rrcSetupComplete`, `rrc-TransactionIdentifier = 1`, `selectedPLMN-Identity = 1`, and `dedicatedNAS-Message` (a 5GMM Registration request).*

```text
RRCSetupComplete frame number = 2639
Context RNTI                  = 0x43b7 (17335)
rrc-TransactionIdentifier     = 1
selectedPLMN-Identity         = 1
```

**Answers**

1. **RNTI and transaction ID match:** yes. RNTI **0x43b7** = RAR Temporary C-RNTI (frame 2610) = Msg3/Msg4 context RNTI (frames 2617/2618), and **transaction ID 1** = the `rrc-TransactionIdentifier` of RRCSetup (frame 2618). This proves that (a) the UE that won contention kept 0x43b7 as its C-RNTI and is now using it on a **dedicated** channel (UL-DCCH over SRB1, which RRCSetup created), and (b) this message is the response to *that specific* RRCSetup — the whole chain Msg1 (preamble 53) → RAR → Msg3 → Msg4 → RRCSetupComplete belongs to one UE and one procedure.
2. **Procedure completed, and is 5GC Registration complete? — No.** RRCSetupComplete completes the **RRC Connection Establishment** procedure (TS 38.331 §5.3.3) between UE and gNB (gNB L224: `Received RRCSetupComplete (RRC_CONNECTED reached)`). The `dedicatedNAS-Message` is only a **container**: the gNB forwards the NAS Registration request to the AMF in an NGAP Initial UE Message. Registration still needs authentication, NAS security mode, Registration Accept/Complete — none of which is in this capture. In fact, in this run the gNB log shows right afterwards `[NGAP] No AMF is associated to the gNB` (gNB L226), and the UE log contains no Authentication Request: the Registration request never reached the Core, yet the UE is in RRC_CONNECTED. This is concrete proof that RRC connection ≠ 5GC registration (the NAS side is outside the scope of this lab).

### Step 4: Confirm the RRC state — 4 points

```bash
grep -nE \
'4-Step RA procedure succeeded|Received NR_RRCSetup|State = NR_RRC_CONNECTED|Generating RRCSetupComplete' \
lab6-artifacts/Lab6-NTN-ue.log
```

![UE log: 127 4-Step RA procedure succeeded at 293.8, 128 Received NR_RRCSetup on DL-CCCH (SRB0), 130 State = NR_RRC_CONNECTED, 133 Generating RRCSetupComplete on UL-DCCH (SRB1)](images/task4-step4-rrc-state-log.png)

*Four lines in protocol order: RA succeeds at 293.8 (same slot as Msg4, frame 2618) → RRCSetup received on SRB0 → state NR_RRC_CONNECTED (line 129 in between: `Added srb 1`) → RRCSetupComplete generated on SRB1.* Saved as [`logs/task4-rrc-state.txt`](logs/task4-rrc-state.txt)

```text
4-Step RA procedure succeeded = line 127
Received NR_RRCSetup          = line 128
State = NR_RRC_CONNECTED      = line 130
Generating RRCSetupComplete   = line 133
```

**Answers**

1. **Why `4-Step RA procedure succeeded` is not enough:** it is a **MAC-layer** event. It proves that Msg1–Msg4 completed, contention was resolved and the UE owns C-RNTI 0x43b7 with UL synchronisation. It says nothing about the **RRC layer**: whether the RRC message in Msg4 was an `RRCSetup` (it could be an `RRCReject`), whether the UE applied it, whether SRB1 exists, and whether the UE confirmed with RRCSetupComplete. Those are lines 128, 130 and 133 (and frame 2639 / gNB L224 on the network side).
2. **What `State = NR_RRC_CONNECTED` proves:** the UE has applied RRCSetup — SRB1 and the master cell group are active (L129 `Added srb 1`), it has a dedicated C-RNTI, and it can exchange dedicated RRC signalling with the gNB, which holds a UE context (gNB L224). It does **not** prove 5GC Registration (NAS, UE ↔ AMF) or PDU Session establishment (NAS SM + NGAP + DRB setup + user plane): those happen *after* RRC_CONNECTED. At this point AS security is not even activated (PDCP shows NIA0/MAC-I 0), and in this run the Registration request was never answered (gNB L226 `No AMF is associated to the gNB`). Also note the order: the UE enters NR_RRC_CONNECTED (L130) **before** sending RRCSetupComplete (L133), so the UE-side state alone does not even prove that RRCSetupComplete reached the gNB — frame 2639 and gNB L224 do.

---

## Task 5: The Complete NTN Procedure, Compared With Terrestrial NR — 25 points

### Step 1: Draw the NTN initial access MSC — 10 points

Every piece of evidence below names the file it comes from: **`Lab6-NTN-ue.log`** and **`Lab6-NTN-gnb.log`** with a line number (as printed by the `grep -n` commands in Tasks 1–4), and **`Lab6-NTN-macnr.pcap`** with a Wireshark frame number (jump to it with `Ctrl+G`). All three files are in [`logs/`](logs/) and come from the same run.

![Lab 6 NTN Initial Access MSC: UE and gNB lifelines; LEO channel, cell search, MIB/SIB1/SIB19 broadcast, UE timing pre-compensation, failed PRACH #1, PRACH #2 preamble 53, RAR, Koffset gap, RRCSetupRequest, Contention Resolution + RRCSetup, UE NR_RRC_CONNECTED, RRCSetupComplete, RRC_CONNECTED on both ends; every step labelled with UE log line, gNB log line or Wireshark frame](images/task5-step1-ntn-msc.png)

*Two lifelines (UE, gNB). Blue = downlink (dashed = broadcast), orange = uplink, red = failed attempt, green = UE state/action. The right column gives the evidence for every message; frame.slot is in brackets. Drawn with a Python/PIL script from the values in Tasks 1–4.*

<details>
<summary>Text version of the same chart</summary>

```text
        UE                                                          gNB
         |  (1) LEO channel SAT_LEO_TRANS 600 km, prop_delay 20 ms,   |   ue.log L70/75/78/86
         |      DL delay 18.885 ms, Doppler 57.341 kHz                |   gnb.log L118–126
         |  (2) [RRC_IDLE] cell search / initial sync, PCI 0          |   ue.log L99
         |<======== (3a) MIB (BCH, broadcast) =======================|   pcap frame 1
         |<======== (3b) SIB1 (DL-SCH, SI-RNTI, TAC 40960) ===========|   pcap frame 2, ue.log L104
         |<======== (3c) SIB19 ntn-Config-r17 [273.0] ================|   pcap frame 2592, ue.log L111
         |  UE pre-compensates TA 37.648 ms, k_offset 40              |   ue.log L114
         |- - - - - (4a) Msg1 PRACH #1 preamble 33 [273.4] - - -X     |   ue.log L117/118 (not detected)
         |--------- (4b) Msg1 PRACH #2 preamble 53 [287.4] --------->|   ue.log L120, gnb.log L208, pcap frame 2609
         |<-------- (5)  Msg2 RAR RAPID 53, TA 0, TC-RNTI 0x43b7 ----|   pcap frame 2610, ue.log L124, gnb.log L211
         |              [288.1]                                       |
         |          ... Koffset: Msg3 48 slots later ...              |   gnb.log L210
         |--------- (6)  Msg3 RRCSetupRequest [292.9] -------------->|   pcap frame 2617, ue.log L126, gnb.log L212
         |<-------- (7)  Msg4 ContentionResolution + RRCSetup -------|   pcap frame 2618, ue.log L127–128, gnb.log L220
         |              [293.8] txId 1, SRB1                          |
         |  UE: State = NR_RRC_CONNECTED                              |   ue.log L130
         |--------- (8)  RRCSetupComplete [309.0] (SRB1, txId 1) --->|   pcap frame 2639, ue.log L133, gnb.log L224
         |  (9) RRC_CONNECTED on both ends                            |   ue.log L130, gnb.log L224
```

</details>

| # | Event | Direction | Evidence |
|---|---|---|---|
| 1 | LEO channel, propagation delay, Doppler | channel (both links) | `Lab6-NTN-ue.log` line 70/75 (600 km), line 78 (20 ms), line 86 (18.885 ms, 57.341 kHz)<br>`Lab6-NTN-gnb.log` lines 118–126 |
| 2 | Cell search / initial synchronization | UE (on DL) | `Lab6-NTN-ue.log` line 99 (PCI 0) |
| 3 | MIB, SIB1, SIB19 | gNB → UE (broadcast) | `Lab6-NTN-macnr.pcap` frame 1 (MIB), frame 2 (SIB1), frame 2592 (SIB19)<br>`Lab6-NTN-ue.log` line 104 (SIB1), line 111 (SIB19), line 114 (NTN TA) |
| 4 | Msg1 PRACH | UE → gNB | PRACH #1: `Lab6-NTN-ue.log` line 117 (sent), line 118 (no RAR)<br>PRACH #2: `Lab6-NTN-ue.log` line 120; `Lab6-NTN-macnr.pcap` frame 2609; `Lab6-NTN-gnb.log` line 208 |
| 5 | Msg2 RAR | gNB → UE | `Lab6-NTN-macnr.pcap` frame 2610<br>`Lab6-NTN-ue.log` line 124<br>`Lab6-NTN-gnb.log` line 211 |
| 6 | Msg3 RRCSetupRequest | UE → gNB | `Lab6-NTN-macnr.pcap` frame 2617<br>`Lab6-NTN-ue.log` line 126<br>`Lab6-NTN-gnb.log` line 212 |
| 7 | Msg4 RRCSetup / Contention Resolution | gNB → UE | `Lab6-NTN-macnr.pcap` frame 2618<br>`Lab6-NTN-ue.log` lines 127–128<br>`Lab6-NTN-gnb.log` line 220 |
| 8 | RRCSetupComplete | UE → gNB | `Lab6-NTN-macnr.pcap` frame 2639<br>`Lab6-NTN-ue.log` line 133<br>`Lab6-NTN-gnb.log` line 224 |
| 9 | `NR_RRC_CONNECTED` | state (UE, then gNB) | `Lab6-NTN-ue.log` line 130<br>`Lab6-NTN-gnb.log` line 224 |

Ordering note: the UE switches to `NR_RRC_CONNECTED` as soon as it applies RRCSetup (L130), *before* it sends RRCSetupComplete (L133); the gNB considers the UE connected only when RRCSetupComplete arrives (L224). The chart shows both, with item 9 placed last as "connected on both ends".

### Step 2: Compare against the terrestrial procedure — 10 points

![Side-by-side MSC: Lab 5 terrestrial (MIB/SIB1, one PRACH preamble 16, RAR with TA from gNB measurement, Msg2→Msg3 4.5 ms) vs Lab 6 NTN LEO (MIB/SIB1/SIB19, failed PRACH preamble 33 then preamble 53, RAR TA 0 because UE pre-compensates from SIB19, Msg2→Msg3 48 ms with Koffset 40)](images/task5-step2-lab5-vs-lab6.png)

*Left: the Lab 5 reference chart (band 78, 30 kHz SCS, no channel delay; values from my Lab 5 report: PRACH 553.19 → RAR 554.10 → Msg3 554.19 → Msg4 555.10). Right: this Lab 6 run. Red text marks what NTN changed.*

| Item | Lab 5 (terrestrial) | Lab 6 (NTN LEO) | Same or different | Your Lab 6 evidence |
|---|---|---|---|---|
| Message sequence and message names | Cell search → MIB/SIB1 → Msg1 PRACH → Msg2 RAR → Msg3 RRCSetupRequest → Msg4 RRCSetup + Contention Resolution → RRCSetupComplete | Identical messages with identical names and directions (UL-CCCH RRCSetupRequest, DL-CCCH RRCSetup, UL-DCCH RRCSetupComplete) | **Same** | `Lab6-NTN-macnr.pcap` frames 2609 → 2610 → 2617 → 2618 → 2639<br>`Lab6-NTN-ue.log` lines 120, 124, 126, 127–128, 133 |
| System information the UE must read | MIB + SIB1 (SIB1 holds the RACH configuration) before RA | MIB + SIB1 **+ SIB19** (`ntn-Config-r17`); the UE starts RA only after SIB19 is decoded and the NTN timing computed | **Different** | `Lab6-NTN-macnr.pcap` frame 1 (MIB), frame 2 (SIB1), frame 2592 (SIB19)<br>`Lab6-NTN-ue.log` line 104 (SIB1) → line 111 (SIB19) → line 114 (TA computed) → line 115 (`Initialization of 4-Step CBRA`) |
| Timing relationship between Msg2 and Msg3 | RAR 554.10 → Msg3 554.19: **9 slots × 0.5 ms = 4.5 ms** (K2 + Δ only) | RAR 288.1 → Msg3 292.9: **48 slots × 1 ms = 48 ms** = normal K2/Δ (≈ 8 slots) + **cellSpecificKoffset 40** | **Different** | `Lab6-NTN-macnr.pcap` frame 2610 (SFN 288 slot 1) → frame 2617 (SFN 292 slot 9); frame 2592 `cellSpecificKoffset-r17: 40`<br>`Lab6-NTN-ue.log` line 124 → line 126; line 114 `k_offset = 40`<br>`Lab6-NTN-gnb.log` line 210 `Msg3 scheduled at 292.9 (288.1 TDA 0)` |
| Number of Msg1 transmissions | **1** (preamble 16 at 553.19) | **2** (preamble 33 at 273.4 not answered; preamble 53 at 287.4 successful); gNB detected only the second | **Different** (outcome of this run, not a new procedure) | `Lab6-NTN-ue.log` lines 117, 118, 120 (two PRACH, first without RAR)<br>`Lab6-NTN-macnr.pcap` frame 2609 is the only `RACH Preamble chosen`<br>`Lab6-NTN-gnb.log` line 208 is the only `Initiating RA` |
| Source of the timing advance | **gNB closed-loop**: gNB measures the preamble arrival time and sends TA in the RAR (0 here because rfsim had no delay) | **UE open-loop pre-compensation** from SIB19 (`ta-Common` + service-link delay from ephemeris and UE position + drift, kept up to date by `--autonomous-ta`): 37.648 ms; the RAR TA (= 0) only corrects the small residual | **Different** | `Lab6-NTN-macnr.pcap` frame 2592 `ta-Info-r17`, `ephemerisInfo-r17`; frame 2610 `Timing Advance: 0`<br>`Lab6-NTN-ue.log` line 114 `total_ta_ms = 37.648394 ms … computed timing_advance = 289108 samples`<br>`Lab6-NTN-gnb.log` line 208 `delay 0`, line 211 `timing_offset = 0` |
| Final RRC state | `RRC_CONNECTED` | `NR_RRC_CONNECTED` (UE) / `RRC_CONNECTED reached` (gNB) | **Same** | `Lab6-NTN-ue.log` line 130<br>`Lab6-NTN-gnb.log` line 224<br>`Lab6-NTN-macnr.pcap` frame 2639 |

### Step 3: Separate protocol differences from parameter differences — 5 points

1. **Procedure vs. parameter/timing/channel differences**
   - **Row 1, message sequence — no difference.** The same RRC/MAC messages are exchanged in the same order, so NTN did not change the access procedure itself.
   - **Row 2, system information — procedure difference.** The UE has an extra *mandatory* step, acquiring SIB19 (a Rel-17 NTN message) before RA, and it must keep re-reading it before T430 expires (UE L113 `T430:5000 ms`, L148/L165 … `Found SIB19`). This is new behaviour, not just a different value.
   - **Row 5, source of the timing advance — procedure difference.** The UE computes and applies its own timing advance from broadcast assistance data (TA = N_TA + UE-specific + common NTN TA, TS 38.213 §4.2) before Msg1. Terrestrial NR has no such step and relies only on the gNB-measured TA in the RAR. The RAR format is unchanged.
   - **Row 3, Msg2 → Msg3 timing — parameter/timing difference.** The same grant/Msg3 relationship is used, only shifted by `cellSpecificKoffset` (40 slots) to absorb the ≈ 37.6 ms round trip; the 30 → 15 kHz SCS change also doubles the slot length. The messages and their contents are unchanged.
   - **Row 4, number of Msg1 transmissions — channel/run-dependent, not a protocol change.** Preamble retransmission after a missing RAR is standard Rel-15 RA behaviour. Here it happened because the first preamble was not detected over the LEO link. In another run (or in Lab 5) one attempt may be enough.
   - **Row 6, final RRC state — no difference.** Both end in the same RRC state.
2. **Does `RRC_CONNECTED` mean the same in both labs?**
   - **What it proves (both labs):** RRC Connection Establishment is complete. Contention is resolved, the UE has a C-RNTI, SRB1 and the master cell group are configured, and the gNB holds a UE context, so dedicated RRC signalling is possible.
   - **What it does not prove (both labs):** it says nothing about the 5G Core. It does not show 5GC Registration, authentication, NAS/AS security, DRB or PDU Session setup, or user-plane traffic. This run demonstrates it: the UE is RRC_CONNECTED, but the Registration request was not forwarded (gNB L226 `No AMF is associated to the gNB`).
   - **What is extra in NTN:** in Lab 6 the state also depends on the UE *maintaining* its self-computed uplink synchronisation while the satellite moves. The assistance data is valid only for `ntn-UlSyncValidityDuration = 5 s` (T430), so the UE must keep re-acquiring SIB19 (UE log shows `Found SIB19` again every ≈ 3 s, per `sib19_timer:3000 ms` at L113) and keep updating TA and Doppler (`--autonomous-ta`, `--cont-fo-comp 2`). If T430 expires without new SIB19, the UE loses UL sync even though it is "connected". In Lab 5 the terrestrial UE needed no such maintenance beyond normal TA commands.
   - **Conclusion:** the same state name, with the same RRC meaning, but in NTN it holds only as long as the UE keeps its satellite-based uplink sync up to date.

---

## Appendix: Additional evidence files

| File | Content |
|---|---|
| [`logs/gnb-ra-crosscheck.txt`](logs/gnb-ra-crosscheck.txt) | gNB-side RA chain: L208 preamble 53 at 287.4, L210 Msg3 scheduled at 292.9, L211 RAR, L212 Msg3 received, L220 RRCSetup sent, L222 Msg4 ACK, L224 RRC_CONNECTED reached |
| [`logs/ue-ra-excerpt-110-135.txt`](logs/ue-ra-excerpt-110-135.txt) | UE log lines 110–135, from SIB19 reception through RRCSetupComplete |
| [`logs/troubleshooting-ue-segfault.txt`](logs/troubleshooting-ue-segfault.txt) | Kernel record of the UE crash in the run without `--autonomous-ta` |
| [`logs/troubleshooting-oai-runmodem-leo.txt`](logs/troubleshooting-oai-runmodem-leo.txt) | OAI v2.4.0 documentation for the LEO UE parameters |

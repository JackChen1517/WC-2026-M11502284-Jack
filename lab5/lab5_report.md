# Lab 5 — From Initial Access to RRC Connection Setup

**Environment:** Ubuntu · OpenAirInterface (OAI) v2.4.0 · RFsimulator · Wireshark (MAC-NR-FRAMED decoding enabled)
**Evidence:** [`Lab5-ue.log`](logs/Lab5-ue.log) · [`Lab5-gnb.log`](logs/Lab5-gnb.log) · [`Lab5.pcap`](Lab5.pcap) (supplied by the TA, all from the same successful OAI run)

> **Lab objective:** Move the observation point earlier than Lab 1. Before registering with the Core network, how does a UE find a gNB, obtain cell system information, perform Random Access, and finally establish an RRC connection?

```text
Cell search / initial synchronization
→ MIB / SIB1
→ Msg1 PRACH
→ Msg2 RAR
→ Msg3 RRCSetupRequest
→ Msg4 RRCSetup
→ RRCSetupComplete
→ RRC_CONNECTED
```

This lab ends at `RRC_CONNECTED`. NAS Registration, Authentication, and PDU Session establishment belong to the Core network scope covered in Lab 1.

---

## Summary of findings

| Item | Source | Value |
|---|---|---|
| Initial sync | UE log line 63 | **successful**, **PCI = 0** |
| MIB / SIB1 | Wireshark | MIB **frame 2**, SIB1 **frame 1** (both repeat every ~44 ms) |
| Msg1 PRACH | UE log line 81 | **frame.slot = 553.19**, **preambleIndex = 16** |
| PRACH (gNB tracer) | Wireshark frame 489 | `MAC-LTE RACH Preamble chosen`, **RAPID = 16** |
| Msg2 RAR | Wireshark frame 490 | **RAPID = 16**, **Temporary C-RNTI = 0xf21e (61982)** |
| Msg3 RRCSetupRequest | Wireshark frame 491 | **Context RNTI = 0xf21e (61982)** |
| Msg4 RRCSetup | Wireshark frame 492 | **Context RNTI = 0xf21e**, **rrc-TransactionIdentifier = 1**, Contention Resolution present |
| RRCSetupComplete | Wireshark frame 498 | **Context RNTI = 0xf21e**, **rrc-TransactionIdentifier = 1** |
| RA success / RRC state | UE log lines 87 / 88 / 90 / 93 | RA succeeded → RRCSetup received → `NR_RRC_CONNECTED` → RRCSetupComplete generated |

---

## 3. Learning objectives

After completing this lab, you should be able to:

1. Explain the UE procedure from Cell Search to `RRC_CONNECTED` in the correct order.
2. Distinguish the roles of broadcast system information, Random Access, and RRC Connection Setup.
3. Obtain complementary evidence from a UE log and a Wireshark MAC-NR trace.
4. Explain the meaning of `RRC_CONNECTED` and how it differs from 5GC Registration.

## 4. Open the Supplied Files

The three supplied files were placed in `lab5-artifacts/` under the `openairinterface5g` repository root:

```text
lab5-artifacts/Lab5-ue.log
lab5-artifacts/Lab5-gnb.log
lab5-artifacts/Lab5.pcap
```

Wireshark setup used (once): **Analyze → Enabled Protocols…** → enable `MAC-NR-FRAMED`; **Preferences → Protocols → MAC-NR** → enable NR RRC decoding for BCCH/CCCH; **Preferences → Protocols → RLC-NR** → enable RRC decoding for CCCH and AM reassembly; then reopen the PCAP.

---

## Task 1: From Cell Search to Msg2 RAR — 35 points

### Step 1: Find Cell Search and Initial Synchronization — 8 points

> Run the grep command on `Lab5-ue.log`. Record whether UE synchronization succeeded and the PCI value. Explain: after completing initial synchronization, what is the UE able to do?

```bash
grep -nE 'Starting cell search|Initial sync successful' lab5-artifacts/Lab5-ue.log
```

```text
56:[NR_PHY] Starting cell search with center freq: 3619200000, bandwidth: 106. Scanning for 1 number of GSCN.
63:[PHY]    Initial sync successful, PCI: 0
```

![UE log: cell search starts at line 56, initial sync successful with PCI 0 at line 63](images/task1-step1-cell-search.png)

*Line 56 shows the UE starting cell search at the center frequency 3619.2 MHz (106 PRBs); line 63 shows that initial synchronization succeeded and the detected cell has PCI 0.* Full output: [`logs/task1-step1-cell-search.txt`](logs/task1-step1-cell-search.txt)

| Item | Value |
|---|---|
| Synchronization succeeded? | **Yes** (`Initial sync successful`, line 63) |
| PCI | **0** |

**What can the UE do after initial synchronization?**
During cell search the UE detects the SSB: PSS/SSS give it symbol/slot timing and the Physical Cell ID (PCI = N_ID¹·3 + N_ID²), and the PBCH DM-RS gives the SSB index (lines 58–62: `pbch decoded sucessfully, ssb index 0`, `In synch`, CFO 2 Hz measured). Once the UE is time- and frequency-synchronized to the cell and knows its PCI, it can:

- decode the **PBCH → MIB**, which gives the SFN and tells it where CORESET#0 / SearchSpace#0 are;
- monitor the PDCCH for SI-RNTI and decode **SIB1** on the PDSCH (line 71: `SIB1 decoded`);
- read the cell-specific reference signals (descrambled with the PCI) and measure the cell (RSRP).

It is still in **RRC_IDLE** and has no dedicated resources — it can only *receive* broadcast information. It cannot transmit until SIB1 has given it the RACH configuration.

### Step 2: Find MIB and SIB1 — 8 points

> In Wireshark, enter `nr-rrc`. Find one `MIB` packet and one `SIB1` packet. Record the frame number of each and provide screenshots. Briefly explain the purpose of MIB and SIB1 for UE access.

Display filter: `nr-rrc`

| Message | Frame number | Transport / RNTI |
|---|---|---|
| **MIB** | **2** | BCCH on BCH, NO-RNTI |
| **SIB1** | **1** | BCCH on DL-SCH, SI-RNTI |

![Wireshark frame 2: MAC-NR BCCH PDU on BCH, BCCH-BCH-Message → mib](images/task1-step2-mib.png)

*Frame 2 is the MIB, carried on the BCH (PBCH) with no RNTI. It shows `subCarrierSpacingCommon = scs30or120`, `ssb-SubcarrierOffset = 0`, `pdcch-ConfigSIB1` (`controlResourceSetZero = 11`, `searchSpaceZero = 0`) and `cellBarred = notBarred`.*

![Wireshark frame 1: MAC-NR BCCH on DL-SCH with SI-RNTI, BCCH-DL-SCH-Message → systemInformationBlockType1](images/task1-step2-sib1.png)

*Frame 1 is SIB1 (`MAC-NR BCCH PDU … on DL-SCH transport`, `BCCH-DL-SCH-Message → systemInformationBlockType1`). `cellAccessRelatedInfo` carries the PLMN (MCC 208 / MNC 95), `trackingAreaCode` 0x00a000 and `cellIdentity` 0x000bc614e (12345678). Under `servingCellConfigCommon → uplinkConfigCommon → initialUplinkBWP → rach-ConfigCommon` it gives the RACH configuration: `prach-ConfigurationIndex = 98`, `preambleReceivedTargetPower = -104 dBm`, `preambleTransMax = n10`, `powerRampingStep = dB2`, `ra-ResponseWindow = sl20`, `ra-ContentionResolutionTimer = sf64`, `msg1-SubcarrierSpacing = 30 kHz`. (`tdd-UL-DL-ConfigurationCommon`, collapsed here, holds the 5 ms TDD pattern with 7 DL / 2 UL slots that the UE log reports at line 75.)*

MIB and SIB1 alternate throughout the capture (frames 1/2, 3/4, 5/6, … — 4 653 of the 5 135 frames match `nr-rrc`, almost all of them MIB/SIB1; the ~44 ms spacing in the capture timestamps reflects RFsimulator running slower than real time, the configured `ssb-PeriodicityServingCell` is 20 ms), which shows they are **repeatedly broadcast** to every UE in the cell, not sent to one particular UE.

**Purpose for UE access**

- **MIB** (PBCH, fixed position inside the SSB): the minimum the UE needs to read anything else — SFN, common subcarrier spacing, SSB subcarrier offset, DMRS position, and `pdcch-ConfigSIB1` that tells the UE where to look for the PDCCH scheduling SIB1. It also says whether the cell is barred.
- **SIB1** (PDSCH, scheduled by PDCCH with SI-RNTI): tells the UE whether it may camp on and access the cell (PLMN, TAC, cell ID, cell selection parameters) and gives the common configuration needed for access: initial DL/UL BWP, TDD UL/DL pattern, and **`rach-ConfigCommon`** (which PRACH occasions/preambles to use, target power, RAR window, contention-resolution timer). Without SIB1 the UE does not know when or how to send Msg1.

### Step 3: Find Msg1 PRACH — 8 points

> Run `grep -nE 'PRACH'` on the UE log, record the Msg1 log line number, `frame.slot` and `preambleIndex`. In Wireshark (no filter, `Ctrl+F`, Packet details) search for `RACH Preamble chosen` and record `RAPID`. Submit one UE-log screenshot and one Wireshark screenshot and answer: (1) Which Random Access message is this PRACH transmission? (2) At which `frame.slot` and with which `preambleIndex` does the UE log show transmission? (3) Does the Wireshark `RAPID` match the UE-log `preambleIndex`? What does this show?

```bash
grep -nE 'PRACH' lab5-artifacts/Lab5-ue.log
```

```text
79:[NR_MAC] [UE 0] selected PRACH occasion: start_symbol 4 fdm 0 slot 19 format 162
80:[NR_MAC] PRACH scheduler: Selected RO Frame 553, Slot 19, Symbol 4, Fdm 0
81:[PHY]    PRACH [UE 0] in frame.slot 553.19, placing PRACH in position 2828, Msg1/MsgA-Preamble frequency start 0 (k1 0), preamble_offset 3, first_nonzero_root_idx 0, preambleIndex = 16
```

![UE log: PRACH occasion selected (lines 79–80) and PRACH transmitted at 553.19 with preambleIndex 16 (line 81)](images/task1-step3-prach-log.png)

*Lines 79–80 show the MAC choosing a RACH occasion (frame 553, slot 19, symbol 4); line 81 is the PHY actually transmitting the preamble.* Full output: [`logs/task1-step3-prach.txt`](logs/task1-step3-prach.txt)

| Item | Value |
|---|---|
| Msg1 log line number | **81** |
| frame.slot | **553.19** |
| preambleIndex | **16** |

Wireshark: cleared filter → `Ctrl+F` → **Packet details** → `RACH Preamble chosen` → found **frame 489**:

```text
MAC-LTE RACH Preamble chosen for UE 0 (RAPID=16, attempt=0)
RAPID = 16
```

![Wireshark frame 489: MAC-LTE RACH Preamble chosen for UE 0, RAPID = 16, attempt 0](images/task1-step3-rach-preamble.png)

*Frame 489 is the PRACH event recorded by the gNB tracer (shown in the OAI tracer's MAC-LTE event format): the gNB detected preamble RAPID 16, first attempt (attempt = 0).*

| Item | Value |
|---|---|
| Wireshark frame | **489** |
| RAPID | **16** |

**Answers**

1. **Which RA message is this?** It is **Msg1** of the 4-step contention-based Random Access (CBRA): the UE sends a PRACH preamble on the RACH occasion configured in SIB1 (`Initialization of 4-Step CBRA procedure`, line 78).
2. **frame.slot and preambleIndex:** the UE log shows the preamble transmitted at **frame.slot 553.19** with **preambleIndex = 16**.
3. **Does RAPID match preambleIndex?** **Yes — RAPID 16 = preambleIndex 16.** This shows that the preamble the UE transmitted was really received and detected by the gNB (the gNB log agrees: line 186 `553.19 Initiating RA procedure with preamble 16`). Because the UE picked this preamble at random, the RAPID is how the gNB — and later the UE when reading the RAR — identifies *which* preamble the next steps refer to. (The tracer reuses the LTE MAC event format, so its `[Context]` carries an LTE-style SFN/subframe rather than the NR `553.19` frame.slot; the preamble is therefore matched by RAPID, which is identical on both sides.)

### Step 4: Find Msg2 RAR in Wireshark — 11 points

> Clear the display filter, `Ctrl+F` (Packet details), search for `RAR` or `Random Access Response`. Record its frame number and find `RAPID` and `Temporary C-RNTI` in `MAC-NR RAR`.

Wireshark: cleared filter → `Ctrl+F` → **Packet details** → `RAR` → found **frame 490**:

```text
MAC-NR RAR (RA-RNTI=271) (BI=0) (RAPID=16 TA=0 Temp C-RNTI=61982)
```

![Wireshark frame 490: MAC-NR RAR on RA-RNTI 271, BI subheader and RAPID 16 subheader with UL grant and Temporary C-RNTI 0xf21e](images/task1-step4-rar.png)

*Frame 490 is the Random Access Response, sent on the DL-SCH to RA-RNTI 0x010f (271) at SFN 554 slot 10. It contains a Backoff Indicator subPDU and one RAPID subPDU with Timing Advance 0, the Msg3 UL grant (frequency allocation 742, time allocation 0, MCS 1, TPC 0 dB) and the Temporary C-RNTI.*

| Item | Value |
|---|---|
| Frame number | **490** |
| RAPID | **16** |
| Temporary C-RNTI | **0xf21e (61982)** |

**Explanation:** This is **Msg2**. The RAR is addressed to the RA-RNTI, which is computed from the time/frequency of the RACH occasion, so every UE that used that occasion reads it; a UE takes the subPDU whose **RAPID equals its own preamble (16)** — the UE log confirms `Found RAR with the intended RAPID 16` (line 85). From the RAR the UE obtains (1) the **timing advance** to align its uplink, (2) the **UL grant** for Msg3, and (3) a **Temporary C-RNTI (0xf21e)** that identifies it on the PDCCH/PUSCH from Msg3 onwards. At this point the identity is still only *temporary*: another UE that chose the same preamble in the same occasion would have read the same RAR.

---

## Task 2: Complete Random Access and RRC Connection Setup — 40 points

### Step 1: Find RRCSetupRequest — 10 points

> Filter `nr-rrc.rrcSetupRequest_element`, expand `UL-CCCH-Message → rrcSetupRequest`, record Frame number and Context RNTI. Answer: (1) Does the `Context RNTI` match the `Temporary C-RNTI` in the RAR? What does this show? (2) Can you claim that the RRC connection has been established after seeing only `RRCSetupRequest`? Why or why not?

Display filter: `nr-rrc.rrcSetupRequest_element`

![Wireshark frame 491: MAC-NR UL-SCH, Context RNTI 0xf21e, CCCH LCID 52, UL-CCCH-Message → rrcSetupRequest with randomValue and establishmentCause mo-Signalling](images/task2-step1-rrc-setup-request.png)

*Frame 491 is Msg3: an uplink MAC-NR UL-SCH PDU (SFN 554 slot 19 — exactly the slot the gNB scheduled for Msg3) carrying a 48-bit CCCH SDU (LCID 52). Inside, `UL-CCCH-Message → rrcSetupRequest` contains `ue-Identity: randomValue = c8e65ea60e` (39 bits) and `establishmentCause: mo-Signalling`.*

| Item | Value |
|---|---|
| Frame number | **491** |
| Context RNTI | **0xf21e (61982)** |

**Answers**

1. **Does Context RNTI match the Temporary C-RNTI in the RAR?** **Yes — 0xf21e = 0xf21e.** The UE transmitted Msg3 on the PUSCH grant given in the RAR, using the Temporary C-RNTI the gNB assigned there. It shows that this is the same RA procedure continuing: the gNB can link Msg3 back to preamble 16 / RAR frame 490.
2. **Is the RRC connection established after RRCSetupRequest?** **No.** RRCSetupRequest is only the UE's *request*, sent on SRB0 (CCCH) while the UE is still in RRC_IDLE. At this point (a) contention is not yet resolved — another UE that chose the same preamble could also have sent a Msg3 on the same grant; (b) the gNB has not yet accepted the request nor configured SRB1 and the cell group; and (c) the UE has not confirmed anything. The connection is established only after the UE receives RRCSetup with matching Contention Resolution (Msg4) and enters RRC_CONNECTED, and then confirms it with RRCSetupComplete.

### Step 2: Find RRCSetup — 10 points

> Filter `nr-rrc.rrcSetup_element`, expand `DL-CCCH-Message → rrcSetup`, record Frame number, Context RNTI and `rrc-TransactionIdentifier`; check whether `Contention Resolution` also appears. Answer: (1) Which message is this in four-step Random Access? (2) What does it mean that `Contention Resolution` and `RRCSetup` appear in the same downlink message?

Display filter: `nr-rrc.rrcSetup_element`

![Wireshark frame 492: MAC-NR DL-SCH (Contention Resolution), UE Contention Resolution Identity 1c8e65ea60e6, DL-CCCH-Message → rrcSetup with rrc-TransactionIdentifier 1](images/task2-step2-rrc-setup.png)

*Frame 492 is a downlink MAC-NR DL-SCH PDU to RNTI 0xf21e (SFN 555 slot 10). It contains two MAC subPDUs: a **UE Contention Resolution Identity** MAC CE (LCID 62, value `1c8e65ea60e6`) and a CCCH SDU (LCID 0, 139 bytes) with `DL-CCCH-Message → rrcSetup` (`rrc-TransactionIdentifier = 1`, `radioBearerConfig` adding SRB1, and `masterCellGroup` with the RLC-AM/MAC configuration).*

| Item | Value |
|---|---|
| Frame number | **492** |
| Context RNTI | **0xf21e (61982)** |
| rrc-TransactionIdentifier | **1** |
| Contention Resolution present? | **Yes** — `MAC-NR DL-SCH (Contention Resolution)`, UE Contention Resolution Identity `1c8e65ea60e6` |

**Answers**

1. **Which message is this in 4-step RA?** **Msg4** (contention resolution message), which here also carries the RRC message **RRCSetup** on SRB0/CCCH.
2. **What does it mean that Contention Resolution and RRCSetup are in the same DL message?** The UE Contention Resolution Identity MAC CE is a **copy of the first 48 bits of the CCCH SDU the UE sent in Msg3** (the raw 6-byte CCCH SDU of frame 491 is `1c 8e 65 ea 60 e6` — the RRCSetupRequest containing randomValue `c8e65ea60e` — byte-for-byte identical to the identity in Msg4). The UE compares it with what it sent: if it matches, this UE has **won contention** — the Temporary C-RNTI 0xf21e becomes its **C-RNTI** and the 4-step RA is complete (UE log line 87: `4-Step RA procedure succeeded. CBRA: Contention Resolution is successful`). A UE that collided on the same preamble would see a different identity and discard the PDU. Sending RRCSetup in the same transport block means the gNB **resolves contention and accepts/configures the RRC connection in one step**: the RRCSetup is applied only by the UE that won, and that UE immediately gets SRB1 and its cell group configuration without an extra round trip.

### Step 3: Find RRCSetupComplete — 12 points

> Filter `nr-rrc.rrcSetupComplete_element`, verify that `MAC-NR UL-SCH` appears at the top, expand `RLC-NR → PDCP-NR → NR RRC → UL-DCCH-Message → message: c1` and confirm `rrcSetupComplete`. Record Frame number, Context RNTI and `rrc-TransactionIdentifier`. Answer: (1) Does the `Context RNTI` still match the `Temporary C-RNTI` in the RAR? (2) Does the `rrc-TransactionIdentifier` match the `RRCSetup` in Step 2? What is the purpose of this comparison?

Display filter: `nr-rrc.rrcSetupComplete_element`

![Wireshark frame 498: MAC-NR UL-SCH at top, RLC-NR AM SRB1 → PDCP-NR → NR RRC → UL-DCCH-Message → c1 → rrcSetupComplete, rrc-TransactionIdentifier 1](images/task2-step3-rrc-setup-complete.png)

*Frame 498 starts with `MAC-NR UL-SCH` (uplink, RNTI 0xf21e, SFN 557 slot 17). Unlike Msg3 it is not on CCCH but on **LCID 1 = SRB1**: `RLC-NR [UL] [AM] SRB:1 SN=0 → PDCP-NR (SN=0) → NR RRC → UL-DCCH-Message → message: c1 → rrcSetupComplete` with `rrc-TransactionIdentifier = 1`, `selectedPLMN-Identity = 1` and a `dedicatedNAS-Message` that contains the NAS **Registration request**.*

| Item | Value |
|---|---|
| Frame number | **498** |
| Context RNTI | **0xf21e (61982)** |
| rrc-TransactionIdentifier | **1** |

**Answers**

1. **Does Context RNTI still match the Temporary C-RNTI in the RAR?** **Yes — 0xf21e.** After successful contention resolution the Temporary C-RNTI was promoted to the UE's C-RNTI, so the same RNTI is used for all dedicated traffic from now on (RAR → Msg3 → Msg4 → RRCSetupComplete all use 0xf21e).
2. **Does rrc-TransactionIdentifier match RRCSetup?** **Yes — both are 1.** The transaction identifier pairs a response with the request it answers: the gNB can confirm that this RRCSetupComplete is the reply to *its* RRCSetup (frame 492) and that the UE applied that configuration, not some other or older RRC procedure. Together with the RNTI match, it proves that frames 490 → 491 → 492 → 498 belong to one UE and one RRC connection setup procedure.

The protocol stack also shows the change of state: Msg3/Msg4 used **SRB0 (CCCH, no RLC header/PDCP)**, while RRCSetupComplete uses **SRB1 (DCCH, RLC-AM + PDCP)** — the bearer that was just configured by RRCSetup.

### Step 4: Confirm the Final Random Access and RRC Connection Result — 8 points

> Run the grep command on the UE log, record the four line numbers, submit a screenshot and answer: (1) In log order, what are the three events from successful Random Access to generating `RRCSetupComplete`? (2) What do `4-Step RA procedure succeeded` and `State = NR_RRC_CONNECTED` each prove?

```bash
grep -nE '4-Step RA procedure succeeded|Received NR_RRCSetup|RRCSetupComplete|State = NR_RRC_CONNECTED' \
  lab5-artifacts/Lab5-ue.log
```

```text
87:[NR_MAC] [UE 0][555.10][RAPROC] 4-Step RA procedure succeeded. CBRA: Contention Resolution is successful.
88:[NR_RRC] [UE 0] RNTI 0xf21e [RAPROC] Logical Channel DL-CCCH (SRB0), Received NR_RRCSetup
90:[NR_RRC] [UE 0] RNTI 0xf21e State = NR_RRC_CONNECTED
93:[NR_RRC] [UE 0] RNTI 0xf21e [RAPROC] Logical Channel UL-DCCH (SRB1), Generating RRCSetupComplete (bytes33)
```

![UE log: RA succeeded (line 87), RRCSetup received (88), state NR_RRC_CONNECTED (90), RRCSetupComplete generated (93)](images/task2-step4-rrc-connected-log.png)

*The four lines show, in order, the MAC finishing RA, RRC receiving RRCSetup on SRB0, RRC switching to CONNECTED, and RRC generating RRCSetupComplete on SRB1.* Full output: [`logs/task2-step4-rrc-connected.txt`](logs/task2-step4-rrc-connected.txt)

| Event | Line |
|---|---|
| 4-Step RA procedure succeeded | **87** |
| Received NR_RRCSetup | **88** |
| State = NR_RRC_CONNECTED | **90** |
| Generating RRCSetupComplete | **93** |

**Answers**

1. **Three events from RA success to RRCSetupComplete (log order):**
   ① **Received NR_RRCSetup** on DL-CCCH/SRB0 (line 88) → ② **State = NR_RRC_CONNECTED** (line 90; between them line 89 `Added srb 1`) → ③ **Generating RRCSetupComplete** on UL-DCCH/SRB1 (line 93). So the UE enters RRC_CONNECTED as soon as it applies RRCSetup, and *then* sends RRCSetupComplete on the newly created SRB1.
2. **What each line proves:**
   - **`4-Step RA procedure succeeded`** (MAC layer, at 555.10 — the same slot as Msg4 frame 492) proves that Msg1–Msg4 completed and **contention resolution succeeded**: the identity in Msg4 matched this UE's Msg3, so the UE now owns C-RNTI 0xf21e and is uplink-synchronized with a dedicated identity in the cell.
   - **`State = NR_RRC_CONNECTED`** (RRC layer) proves that the UE has an **RRC connection with the gNB**: SRB1 and the cell-group configuration are active and the gNB holds a UE context (gNB log line 205: `Received RRCSetupComplete (RRC_CONNECTED reached)`). It does **not** prove 5GC registration — that is a NAS procedure with the AMF. The Registration request is only *carried* inside RRCSetupComplete (frame 498); Authentication, Security Mode and Registration Accept come afterwards (UE log line 95 shows the Authentication Request arriving), i.e. the Lab 1 scope.

**gNB-side cross-check** (supplementary, from `Lab5-gnb.log`; saved as [`logs/task2-step4-gnb-crosscheck.txt`](logs/task2-step4-gnb-crosscheck.txt)):

```bash
grep -nE 'Initiating RA procedure|Generating RA-Msg2|PUSCH with TC_RNTI|Send RRC Setup|Received Ack of Msg4|RRC_CONNECTED reached' \
  lab5-artifacts/Lab5-gnb.log
```

```text
186:[NR_PHY] [RAPROC] 553.19 Initiating RA procedure with preamble 16, energy 60.5 dB (I0 0, thres 200), delay 0 start symbol 4 freq index 0
190:[NR_MAC] UE f21e: 554.10 Generating RA-Msg2 DCI, RA RNTI 0x10f, state 1, preamble_index(RAPID) 16, timing_offset = 0 (estimated distance 0.0 [m])
191:[NR_MAC]  554.19 PUSCH with TC_RNTI 0xf21e received correctly
201:[NR_RRC] [DL] (cellID bc614e, UE ID 1 RNTI f21e) Send RRC Setup
203:[NR_MAC]  555.17 UE f21e: Received Ack of Msg4. CBRA procedure succeeded (UE Connected)
205:[NR_RRC] [UL] (cellID bc614e, UE ID 1 RNTI f21e) Received RRCSetupComplete (RRC_CONNECTED reached)
```

| Step | UE log | gNB log | Wireshark |
|---|---|---|---|
| Msg1 | L81 · 553.19 · preambleIndex 16 | L186 · 553.19 · preamble 16 | frame 489 · RAPID 16 |
| Msg2 | L85 · RAR found at 554.10, RAPID 16 | L190 · 554.10 · RA-RNTI 0x10f, RAPID 16 | frame 490 · SFN 554 slot 10 |
| Msg3 | L86 · Msg3 at 554.19 | L191 · 554.19 · TC-RNTI 0xf21e | frame 491 · SFN 554 slot 19 |
| Msg4 | L87–88 · 555.10 | L201–203 · Msg4 ACK at 555.17 | frame 492 · SFN 555 slot 10 |
| RRCSetupComplete | L93 | L205 · RRC_CONNECTED reached | frame 498 · SFN 557 slot 17 |

All three independent sources agree on the same preamble (16), the same RNTI (0xf21e) and the same frame.slot timing for every step.

---

## Task 3: Draw an Initial Access MSC Diagram — 25 points

> Using the log and Wireshark evidence found in Tasks 1 and 2, draw your own Message Sequence Chart (MSC) with two vertical lifelines, `UE` and `gNB`, and the six messages MIB/SIB1, Msg1, Msg2, Msg3, Msg4 and `RRCSetupComplete`, in the correct order and direction, with a one-sentence purpose next to each arrow.

![Initial Access MSC: UE and gNB lifelines, RRC_IDLE → RRC_CONNECTED, six messages with direction, evidence and purpose](images/task3-msc.png)

*Two lifelines (UE, gNB). The UE starts in **RRC_IDLE** after cell search and enters **RRC_CONNECTED** after applying RRCSetup in Msg4, before sending RRCSetupComplete. Blue arrows are downlink (gNB → UE; dashed = broadcast), orange arrows are uplink (UE → gNB). Under each arrow is the evidence from Tasks 1–2; the right column gives each message's purpose.*

<details>
<summary>Text version of the same chart</summary>

```text
        UE                                                         gNB
         |  [RRC_IDLE]  cell search, PSS/SSS sync, PCI = 0          |
         |                                                          |
         |<========= (1) MIB (PBCH) / SIB1 (PDSCH) — broadcast =====|  get SFN, CORESET 0, PLMN, TDD & RACH config
         |                                                          |
         |---------- (2) Msg1: PRACH preamble 16 @ 553.19 --------->|  announce access attempt, let gNB measure timing
         |                                                          |
         |<--------- (3) Msg2: RAR (RAPID 16, TA, UL grant, --------|  timing advance + Msg3 grant + temporary ID
         |                    TC-RNTI 0xf21e)                       |
         |                                                          |
         |---------- (4) Msg3: RRCSetupRequest (SRB0) ------------->|  request RRC connection, send contention ID
         |                                                          |
         |<--------- (5) Msg4: ContentionResolution + RRCSetup -----|  resolve contention, configure SRB1/cell group
         |                    (SRB0, transaction ID 1)              |
         |  [RRC_CONNECTED]                                         |
         |                                                          |
         |---------- (6) RRCSetupComplete (SRB1, trans. ID 1) ----->|  confirm setup, carry NAS Registration request
         |                                                          |
```

</details>

| # | Message | Direction | Evidence | Purpose |
|---|---|---|---|---|
| 1 | MIB / SIB1 | gNB → UE (broadcast) | WS frames 2 / 1 | Give the UE the system information and RACH configuration it needs to access the cell. |
| 2 | Msg1 PRACH | UE → gNB | UE log L81, WS frame 489 | Signal an access attempt with a randomly chosen preamble (16) so the gNB can detect the UE and measure its timing. |
| 3 | Msg2 RAR | gNB → UE | WS frame 490 | Answer preamble 16 with timing advance, an uplink grant for Msg3, and Temporary C-RNTI 0xf21e. |
| 4 | Msg3 RRCSetupRequest | UE → gNB | WS frame 491 | Request an RRC connection and send the UE's random identity for contention resolution. |
| 5 | Msg4 RRCSetup + Contention Resolution | gNB → UE | WS frame 492, UE log L87–88 | Resolve contention (the UE keeps 0xf21e as C-RNTI) and configure SRB1 and the cell group. |
| 6 | RRCSetupComplete | UE → gNB | WS frame 498, UE log L93 | Confirm the RRC connection on SRB1 and carry the first NAS message (Registration request). |

**UE states:** the UE is in **RRC_IDLE** from cell search through Msg3 and moves to **RRC_CONNECTED** when it applies RRCSetup (Msg4), before it sends RRCSetupComplete (UE log L88 → L90 → L93).

---

## 7. Optional: Reproduce the Log and PCAP Files

Not required for this assignment. All analysis above uses the files supplied by the TA (same successful OAI run). The handout's reproduction procedure is: gNB with `--T_stdout 2`, T tracer `record -on WIRESHARK`, UE in RFsimulator, then `macpdu2wireshark -to-file`).

# IEC 60870-5-104 Conformance / Interoperability List

This list follows the structure of the standard IEC 60870-5-104 interoperability list
(IEC 60870-5-104, Annex A / companion IEC 60870-5-101 Annex A) and documents exactly what
`IEC104_Server` / `IEC104_Connection` implement, as opposed to what the protocol allows in
general. Rows not applicable to a TCP/IP (104) station (e.g. serial link-layer options) are
omitted. "Y" = implemented, "N" = not implemented, "n/a" = not applicable to this profile.

Referenced from [README.md](README.md). Line numbers below refer to `IEC104_Server.xml` and
`IEC104_Connection.xml` as of this writing; re-check them after any protocol-level change.

## 1. System / device

| | |
|---|---|
| System definition | Controlled station (server / slave), TCP/IP, IEC 60870-5-104 |
| Controlling station (master) function | Not implemented (this project is a server only) |
| Controlled station (slave) function | Implemented — `IEC104_Server` |

## 2. Network configuration

| Configuration | Supported |
|---|---|
| Point-to-point | Y |
| Multiple point-to-point | Y (up to 8 whitelisted client IPs, `Whitelist[0..7]`) |
| Redundancy group | Y — exactly 2 concurrent TCP connections (`Conn1`/`Conn2`), one Active (receives cyclic/spontaneous data) and one Standby at a time; both answer GI/commands independently |
| More than 2 simultaneous connections | N — a 3rd connection attempt finds no listening socket and is refused |

## 3. Physical layer

| | |
|---|---|
| Transmission medium | Ethernet / TCP-IP (`TLS_SOCKET_2`, plain TCP — `START_TLS := FALSE`) |
| TCP port | Configurable (`Port` input), default 2404 (IANA-registered) |
| Transport security (TLS, IEC 62351-3) | N — plain TCP only; access control is via IP whitelist, not encryption/authentication |

## 4. Link layer / APCI

| | |
|---|---|
| Frame format | I/S/U-frame APCI per IEC 60870-5-104 (start byte 0x68, length, control octets) |
| STARTDT_ACT / STARTDT_CON | Y — station replies CON on ACT, enters data-transfer state |
| STOPDT_ACT / STOPDT_CON | Y — station replies CON on ACT, leaves data-transfer state (spontaneous/periodic data stops); TCP connection stays open |
| TESTFR_ACT / TESTFR_CON, station→master | Y — sent autonomously after t3 of link idle time |
| TESTFR_ACT / TESTFR_CON, master→station | Y — station replies CON on received ACT |
| Sequence numbers V(S)/V(R) | Y — persist across a STOPDT/STARTDT cycle within the same TCP session; reset only on a new TCP connection |
| N(R) validation | Y — an N(R) outside last acknowledged N(R)..V(S) closes the connection |
| t1 (send/ack timeout) | Y, configurable (`T1_ms`, default 15000); supervised per frame from its actual transmit time (oldest unacknowledged I-frame, and own TESTFR act separately); connection is force-closed on expiry |
| t2 (acknowledge delay) | Y, configurable (`T2_ms`, default 10000) |
| t3 (idle test frame interval) | Y, configurable (`T3_ms`, default 20000); measured from the last frame (I, S or U) transmitted by the station, so no TESTFR is sent while the station keeps transmitting |
| k (max outstanding unacked I-frames) | Y, configurable (`K`, default 12; effective maximum 256) |
| w (receive window before forcing an S-frame) | Y, configurable (`W`, default 8) |

## 5. Application layer — structuring

| | 1 octet | 2 octets | 3 octets |
|---|---|---|---|
| COMMON ADDRESS of ASDU | | ✓ (fixed, `CommonAddress` input) | |
| Information object address | | | ✓ (fixed, structured as `<Type>_IoaBase + index`, no sub-structuring) |
| Cause of transmission | | ✓ (fixed — 1 octet cause + 1 octet originator address) | |

Originator address (`OriginatorAddress` input, default 0) is echoed on every outgoing ASDU;
the station does not filter incoming commands by originator address.

## 6. Selection of standard ASDUs

### Process information in monitor direction

| Type ID | Name | Supported | Notes |
|---|---|---|---|
| 1 | M_SP_NA_1 | Y | GI response only (COT=20), ≤60 objects/ASDU, as many ASDUs as needed |
| 3 | M_DP_NA_1 | Y | GI response only (COT=20), ≤60 objects/ASDU, as many ASDUs as needed |
| 13 | M_ME_NC_1 | Y | GI response only (COT=20), ≤30 objects/ASDU, as many ASDUs as needed |
| 30 | M_SP_TB_1 | Y | Spontaneous (COT=3), CP56Time2a, ≤22 objects/ASDU |
| 31 | M_DP_TB_1 | Y | Spontaneous (COT=3), CP56Time2a, ≤22 objects/ASDU |
| 36 | M_ME_TF_1 | Y | Spontaneous (COT=3), CP56Time2a, ≤16 objects/ASDU |
| 37 | M_IT_TB_1 | Y | Periodic, once/minute at `Rtc.Seconds = 0`; coded with **COT=3 (spontaneous)**, not COT=1/2 (periodic/background) — known, intentional deviation (see §8); not part of GI |
| others (M_SP_NA_1 w/o GI, M_ME_NA/NB_1, M_ST_NA_1, M_BO_NA_1, M_IT_NA_1, M_EP_*, M_ME_ND_1, …) | | N | not implemented |

### Process information in control direction

| Type ID | Name | Supported | Notes |
|---|---|---|---|
| 45 | C_SC_NA_1 | Y | direct execute, no select/execute; QU selects pulse (1=short, 2=long) or persistent (else) |
| 46 | C_DC_NA_1 | Y | same as C_SC_NA_1 |
| 47 | C_RC_NA_1 | N | regulating step command — not implemented |
| 48 | C_SE_NA_1 | N | normalized setpoint — not implemented |
| 49 | C_SE_NB_1 | N | scaled setpoint — not implemented |
| 50 | C_SE_NC_1 | Y | short floating-point setpoint, direct execute, no select/execute |
| 51 | C_BO_NA_1 | N | bitstring 32 bit — not implemented |
| 58/59/64 | C_SC/DC/SE_TA_1 etc. (time-tagged commands) | N | not implemented |

### System information / system commands

| Type ID | Name | Supported | Notes |
|---|---|---|---|
| 70 | M_EI_NA_1 (end of initialization) | Y | sent once per connection as the first ASDU after that connection's STARTDT completes; COT=4, IOA=0, COI = `COI` input (default 0). Not resent on a later reconnect of the same connection unless the station itself restarts |
| 100 | C_IC_NA_1 (general/station interrogation) | Y | QOI=20 only; other QOI values get a negative confirmation, no data |
| 101 | C_CI_NA_1 (counter interrogation) | N | **not implemented** — answered as an unknown type (COT=44, see below); see §8. Integrated Totals are only ever sent periodically, never on request |
| 102 | C_RD_NA_1 (read command) | N | not implemented |
| 103 | C_CS_NA_1 (clock synchronization) | N | not implemented — wall-clock time is supplied externally via the `Rtc`/`IsDst` inputs, not synchronized over IEC 104 |
| 104 | C_TS_NA_1 (test command, application layer) | N | not implemented (distinct from the link-layer U-frame TESTFR, which *is* supported, see §4) |
| 105 | C_RP_NA_1 (reset process command) | N | not implemented |
| 106 | C_CD_NA_1 (delay acquisition command) | N | not implemented |
| 110–113 | Parameter loading/activation (P_ME_*, P_AC_NA_1) | N | not implemented |
| 120–126 | File transfer (F_FR/FA/SC/LS/AF/SG/SR_NA_1) | N | not implemented |

Any received ASDU whose type ID is not marked Y above is mirrored back unchanged except for the
cause of transmission: COT=44 (unknown type identification) with P/N=1 (the T bit is kept). It
has no other effect.

## 7. Basic application functions

| Function | Supported | Notes |
|---|---|---|
| Station initialization | Y | M_EI_NA_1, see §6 |
| Cyclic (periodic) data transmission | partial | only Integrated Totals, once/minute, coded COT=3 instead of COT=1 (see §8); SP/DP/MV have no periodic refresh, only spontaneous-on-change |
| Read procedure | N | C_RD_NA_1 not implemented |
| Spontaneous transmission | Y | SP/DP/MV on value or validity change, CP56Time2a-tagged |
| Double transmission | n/a | no class 1/2 polling scheme (104 is not polled) |
| Station interrogation (global, QOI=20) | Y | returns SP, DP, MV (Integrated Totals deliberately excluded, see §8) |
| Station interrogation (group 1–16) | N | rejected with a negative ACTCON |
| Clock synchronization | N | clock is supplied by the host application (`Rtc`, `IsDst` inputs), not synchronized over the protocol |
| Command transmission, direct | Y | C_SC/DC_NA_1, C_SE_NC_1 |
| Command transmission, select-and-execute | N | every command executes directly regardless of the S/E bit |
| Transmission of integrated totals, on request (counter interrogation) | N | C_CI_NA_1 not implemented |
| Transmission of integrated totals, periodic | Y | see §8 for the COT deviation |
| Parameter loading | N | not implemented |
| Test procedure | Y | link-layer TESTFR both directions (§4) |
| File transfer | N | not implemented |
| Background scan | N | not implemented |
| Acquisition of transmission delay | N | not implemented |

## 8. Known deviations from strict conformance

- **Integrated Totals COT.** `M_IT_TB_1` is coded with COT=3 (spontaneous) instead of the more
  conventional COT=1 (periodic/cyclic) or COT=37 (via counter interrogation). Kept as-is by
  design; flag it if a controlling station's driver insists on a different COT for cyclic data.
- **No select/execute.** All commands (`C_SC_NA_1`, `C_DC_NA_1`, `C_SE_NC_1`) execute
  immediately regardless of the S/E bit in the qualifier; there is no separate select step.
- **No counter interrogation.** `C_CI_NA_1` is not handled; Integrated Totals can only be
  observed via the once-a-minute spontaneous report, never re-requested on demand.
- **Integrated Totals object-count ceiling.** The periodic totals report is a single ASDU, so
  `Totals` must not be resized beyond 16 elements (15 bytes/object). `SinglePoints`,
  `DoublePoints` and `MeasuredValues` have no such limit.
- **Single Common Address per station.** There is one `CommonAddress` for the whole station;
  no per-sector addressing.

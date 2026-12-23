# IEC104_Server — Test Plan (WinPP104)

Test procedure for commissioning `IEC104_Server` on the PLCnext controller against **WinPP104**
acting as the controlling station (master). Run these roughly in order — later sections assume
earlier ones pass.

## Station parameters (defaults — match your actual FB instance inputs if you changed them)

| Parameter | Value |
|---|---|
| Port | 2404 |
| Common Address (CA) | 1 |
| Originator Address | 0 |
| t1 / t2 / t3 | 15 s / 10 s / 20 s |
| k / w | 12 / 8 |
| Short / long pulse duration | 1000 ms / 5000 ms |

| Point type | IOA range | Count | ASDU type (GI, COT=20) | ASDU type (spontaneous/periodic, COT=3/1) | ASDU type (command) |
|---|---|---|---|---|---|
| Single Point | 1 – 200 | 200 | M_SP_NA_1 (1) | M_SP_TB_1 (30), CP56Time2a-tagged | C_SC_NA_1 (45) → IOA 4001–4200 |
| Double Point | 1001 – 1200 | 200 | M_DP_NA_1 (3) | M_DP_TB_1 (31), CP56Time2a-tagged | C_DC_NA_1 (46) → IOA 5001–5200 |
| Measured Value (float) | 2001 – 2200 | 200 | M_ME_NC_1 (13) | M_ME_TF_1 (36), CP56Time2a-tagged | C_SE_NC_1 (50) → IOA 6001–6200 |
| Integrated Totals | 3001 – 3200 | 200 | not sent (see §3.1) | M_IT_TB_1 (37), CP56Time2a-tagged | — |

CP56Time2a timestamps are built from the `Rtc` input (wire it from the Controller node's RTC, e.g.
`Devices.Controller.RTC`); milliseconds are `RTC.SECONDS * 1000` since the controller RTC has no
sub-second resolution, and the day-of-week field is always 0 (unused).

In WinPP104, configure the station's data point list with these IOAs/types so values display
correctly, then set Server IP + port 2404, CA = 1.

## 1. Connectivity & whitelist

| ID | Precondition | Steps | Expected result |
|---|---|---|---|
| 1.1 | PC's IP is in `Whitelist` and `Enabled=TRUE` | Connect WinPP104 to the PLC on port 2404 | TCP connection opens and stays open |
| 1.2 | PC's IP is **not** in `Whitelist` (or entry `Enabled=FALSE`) | Connect | TCP connection is closed by the PLC within ~1 s of the first bytes being exchanged; retrying reconnects and is rejected again |
| 1.3 | Two whitelisted PCs/IPs available | Connect both simultaneously | Both TCP connections stay open (redundancy group) |
| 1.4 | Both connection slots already occupied by whitelisted clients | Attempt a 3rd connection from any IP | Connection is refused (nothing listening — both `TLS_SOCKET_2` instances are already `ACTIVE`) |
| 1.5 | Connected client | Physically break the link (disable NIC / block port) without a clean TCP close | Within t3 + t1 (35 s) `ConnectionStatus[x].Connected` goes FALSE and the slot returns to listening; `ErrorLogCount` rises by exactly one ("t1 timeout: no TESTFR con received in time"), plus at most one "socket close not completed within t1", and does not keep climbing; after restoring the link the client reconnects without a PLC restart |

## 2. Link layer (STARTDT / STOPDT / TESTFR)

| ID | Steps | Expected result |
|---|---|---|
| 2.1 | Connect, do **not** send STARTDT yet | No monitoring data is sent by the PLC (station is in "stopped" state) |
| 2.2 | Send STARTDT_ACT | STARTDT_CON received; `ConnectionStatus[x].Connected` becomes TRUE |
| 2.3 | After STARTDT, stay idle (no commands, no PLC data changes) for > 20 s | PLC sends TESTFR_ACT 20 s after the last frame it transmitted; WinPP104 should auto-reply TESTFR_CON (check trace) |
| 2.3a | Keep a measured value changing at least every few seconds (Active connection) | No TESTFR_ACT from the PLC while it keeps sending I-frames, even if WinPP104 only acks every w frames; the first TESTFR_ACT follows 20 s after the last PLC transmission once the value stops changing |
| 2.4 | Manually send TESTFR_ACT from WinPP104 | TESTFR_CON received immediately |
| 2.5 | Send STOPDT_ACT | STOPDT_CON received; spontaneous/periodic data stops even if PLC values keep changing |
| 2.6 | Watch the frame trace during steps 3–9 below | I-frame send/receive sequence numbers increment by 1 each frame, no gaps, S-frame acks appear periodically |

## 3. General Interrogation

| ID | Steps | Expected result |
|---|---|---|
| 3.1 | After STARTDT, send station interrogation (C_IC_NA_1, QOI=20) | Order received: ACTCON (COT=7) → M_SP_NA_1 COT=20 ×4 ASDUs (60 + 60 + 60 + 20 objects) → M_DP_NA_1 COT=20 ×4 ASDUs (60 + 60 + 60 + 20 objects) → M_ME_NC_1 COT=20 ×7 ASDUs (6 × 30 + 20 objects) → ACTTERM (COT=10). **No Integrated Totals ASDU is sent** — totals are intentionally excluded from GI (see §5 for how they are reported) |
| 3.2 | Compare GI values against current PLC input array contents | All 600 points (SP+DP+MV) match live PLC values, correct IOA per the table above |
| 3.3 | Send an interrogation with QOI ≠ 20 (e.g. group 1, QOI=21) | Negative ACTCON only (COT=7, P/N=1); no data, no ACTTERM |
| 3.4 | Trigger GI from each of the two connected clients independently (one after another, or overlapping) | Each connection gets its own independent GI response regardless of which is Active/Standby |

## 4. Spontaneous monitoring data

| ID | Steps | Expected result |
|---|---|---|
| 4.1 | On the Active connection, toggle `SinglePoints[i].Value` in the PLC | M_SP_TB_1, COT=3 (spontaneous), correct IOA = 1+i, correct SPI bit, CP56Time2a timestamp present and matches `Rtc` at the time of the change (within ~1 s) |
| 4.2 | Set `SinglePoints[i].Invalid := TRUE` | Same point re-reported with IV bit set in the quality byte, fresh CP56Time2a timestamp |
| 4.3 | Change `DoublePoints[i].Value` through 0,1,2,3 | M_DP_TB_1 COT=3 each time, DPI bits match, CP56Time2a timestamp present |
| 4.4 | Change `MeasuredValues[i].Value` to a few distinct float values (e.g. 3.14, -100.5, 0.0) | M_ME_TF_1 COT=3, decoded float matches exactly (validates little-endian IEEE754 encoding), CP56Time2a timestamp present |
| 4.5 | Change > 16 `MeasuredValues[]` entries in the same PLC cycle | First ASDU carries 16 objects; remaining objects follow in a second ASDU on a later cycle; all eventually arrive, none lost or duplicated |
| 4.5b | Change > 22 `SinglePoints[]` (or `DoublePoints[]`) entries in the same PLC cycle | First ASDU carries 22 objects; remaining objects follow in a second ASDU on a later cycle; all eventually arrive, none lost or duplicated |
| 4.6 | Leave all data static for a while | No spontaneous ASDUs at all (only S-frame acks / TESTFR on the link) |
| 4.7 | Change a point on the **Standby** connection's side of the test (i.e. observe from the Standby client) | Standby client receives nothing spontaneous; only the Active client sees the change |

## 5. Periodic Integrated Totals

| ID | Steps | Expected result |
|---|---|---|
| 5.1 | Wait across a minute boundary while `Rtc.Seconds` reaches 0 | M_IT_TB_1, COT=3 (spontaneous — note: not COT=1, see below) ×13 ASDUs (12 × 16 + 8 objects), IOA 3001–3200 each exactly once, all with the same CP56Time2a timestamp (second 0), starting at/near second 0 |
| 5.2 | Observe for several consecutive minutes | Exactly one totals report (13 ASDUs) per minute, no duplicates, no misses |
| 5.3 | Set `Totals[i].Invalid := TRUE` | Next periodic report shows IV bit set for that point |
| 5.4 | Set `Totals[0].Value` and `Totals[199].Value` to distinct values | Next periodic report shows them at IOA 3001 and 3200 |
| 5.5 | Trigger a station interrogation just before second 0, with totals that keep counting | GI completes first, then the full totals report follows; all values and timestamps are those of second 0 |

Note: the periodic totals report is coded with COT=3 (spontaneous) rather than COT=1 (periodic/cyclic);
this is a known, intentional deviation kept as-is — flag it if a controlling station's driver
insists on COT=1 for cyclic data.

## 6. Single Command (C_SC_NA_1, IOA 4001–4200)

Select/execute (S/E bit) is not supported: every command is applied directly on reception,
regardless of the S/E bit sent by the master. ACTCON and ACTTERM are both generated automatically
by the FB — there is no PLC-side handshake. `ShortPulseDuration_ms` / `LongPulseDuration_ms` are FB
inputs (defaults 1000 / 5000 ms).

| ID | Steps | Expected result |
|---|---|---|
| 6.1 | Send single command, QU=1 (short pulse), valid IOA, ON | ACTCON positive (COT=7) immediately; `SingleCommands[i].Value` goes TRUE right away |
| 6.2 | Wait `ShortPulseDuration_ms` | `SingleCommands[i].Value` auto-resets to FALSE and ACTTERM positive (COT=10) is received on the same connection that issued the command, timed to the configured duration (±1 PLC cycle) |
| 6.3 | Repeat 6.1/6.2 with QU=2 (long pulse) | Same flow, timed to `LongPulseDuration_ms` instead |
| 6.4 | Repeat 6.1 with OFF value | `.Value=FALSE` for the pulse duration, same ACTCON/ACTTERM flow |
| 6.5 | Send single command with QU=0 or QU=3 (persistent output) | ACTCON positive immediately; `SingleCommands[i].Value` is set and **held** (no auto-reset); ACTTERM positive follows on the next PLC cycle |
| 6.5a | Repeat 6.1/6.2 on the last element (IOA 4200) | Same flow on `SingleCommands[199]`; no other element changes |
| 6.6 | Send single command with an out-of-range IOA (e.g. 4201) | ACTCON **negative**, COT=47 (unknown IOA), P/N=1; no array write, no ACTTERM |

## 7. Double Command (C_DC_NA_1, IOA 5001–5200)

Repeat 6.1–6.6 against `DoubleCommands[]` (last element IOA 5200, out of range e.g. 5201), using DCS values 1 (Off) and 2 (On); the pulse auto-resets
to 0 (Intermediate) instead of FALSE.

## 8. Setpoint Command (C_SE_NC_1, IOA 6001–6200)

Select/execute is not supported here either. There is no pulse concept for setpoints — ACTTERM
positive always follows ACTCON positive automatically, one PLC cycle later.

| ID | Steps | Expected result |
|---|---|---|
| 8.1 | Send setpoint command, valid IOA, value e.g. 42.5 | ACTCON positive; `SetpointCommands[i].Value = 42.5` exactly |
| 8.2 | Wait one PLC cycle | ACTTERM positive received, echoing IOA + the same float value |
| 8.2a | Repeat 8.1/8.2 on the last element (IOA 6200) | Same flow on `SetpointCommands[199]` |
| 8.3 | Out-of-range IOA (e.g. 6201) | ACTCON negative, COT=47; no ACTTERM |
| 8.4 | Try a few edge-case float values (0.0, negative, very small/large) | Value round-trips exactly through the float encode/decode path |
| 8.5 | Send an unsupported type, e.g. normalized setpoint C_SE_NA_1 (48) or counter interrogation C_CI_NA_1 (101) | The ASDU is mirrored back unchanged except COT=44 (unknown type identification), P/N=1; no array write, no ACTTERM; both connections stay up |

## 9. Redundancy / failover

| ID | Steps | Expected result |
|---|---|---|
| 9.1 | Connect client A only, STARTDT | A becomes Active (`ConnectionStatus[0].Active=TRUE` if A is slot 1) and receives spontaneous data |
| 9.2 | Connect client B while A stays connected, STARTDT on B | B becomes Standby (`Active=FALSE`); B can still run its own GI (section 3.4) but gets no spontaneous traffic |
| 9.3 | Disconnect A (close TCP or STOPDT+disconnect) | Within ~1 PLC cycle, B is promoted to Active and starts receiving spontaneous data |
| 9.4 | Reconnect A, STARTDT | A comes back as Standby (B remains Active — Active connection isn't preempted) |
| 9.5 | Disconnect B (the current Active) | A is promoted to Active |

## 10. Stress / edge cases

| ID | Steps | Expected result |
|---|---|---|
| 10.1 | Force many simultaneous SP/DP/MV changes in one PLC cycle (e.g. a test routine toggling all 200 SP at once) | All changes eventually delivered in order, none lost, connection stays healthy (watch k/w flow control — no more than 12 unacked I-frames outstanding) |
| 10.2 | Issue several commands (mixing SC/DC/SP, mixing pulse durations) back-to-back on the same connection | Each gets its own ACTCON immediately; ACTTERMs are sent automatically as each one's timer elapses, in deadline order, correctly addressed to the connection that issued each one |
| 10.3 | Run GI while spontaneous changes and commands are also happening | GI steps interleave with (don't block indefinitely) command ACTCON/ACTTERM traffic — command replies take priority over GI progress per cycle |
| 10.4 | Leave the connection open and idle for an extended period (hours) | TESTFR keeps the link alive indefinitely, no unexpected disconnects |
| 10.5 | Two clients connected, spontaneous changes about every second plus an occasional GI, for at least one hour with a Wireshark capture | No disconnects; N(S) of the server increases without gaps. `SendRetryCount` (send errors, reason in `LastSendError`) and `SendIgnoredCount` (requests TLS_SEND_2 did not react to) may rise, these frames were repeated. Note all send counters of both slots |

## What to capture when something fails

For any failing test case, capture a Wireshark trace (filter `tcp.port==2404`) or the WinPP104
telegram log covering the failure, plus the `ConnectionStatus[]` and `Error`/`Status` FB outputs
at that moment — that's what's needed to pin down whether the issue is in the APCI/sequence-number
layer (`IEC104_Connection`) or the ASDU/point-mapping layer (`IEC104_Server`).

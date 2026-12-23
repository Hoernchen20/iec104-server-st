# IEC104_Server

An IEC 60870-5-104 controlled station (server), implemented in IEC 61131-3 Structured Text as
a PLCnext Engineer project, for exchanging process data over TCP/IP with a controlling station
(SCADA master) such as WinPP104.

## Files

| File | Contents |
|---|---|
| `IEC104_Server.xml` | `IEC104_Server` — the public function block. Maps SP/DP/MV/IT point arrays and SC/DC/setpoint command arrays to/from ASDUs, runs General Interrogation, periodic Integrated Totals, and redundancy arbitration between two client connections. |
| `IEC104_Connection.xml` | `IEC104_Connection` — one TCP connection slot. APCI (I/S/U-frame) framing, sequence numbers, t1/t2/t3/k/w flow control, IP whitelist enforcement. Carries raw ASDU bytes only; knows nothing about point types. |
| `IEC104_Functions.xml` | Shared byte-buffer helpers (`FB_Put*`/`F_Get*` for reading/writing APDU fields), APCI frame builders (`FB_BuildIFrameHeader`, `FB_BuildSFrame`, `FB_BuildUFrame`), and `FB_RtcUtcToCentralEurope` — a standalone UTC→CET/CEST helper the host application can wire into `IsDst`. |
| `IEC104_DataTypes.xml` | All shared structs/arrays (`IEC104_SP_INFO`, `IEC104_WHITELIST_ENTRY`, `IEC104_RTC`, buffer array types, etc.). |
| `CONFORMANCE.md` | IEC 60870-5-104 interoperability list: exactly what is and isn't implemented. |
| `IEC104_TestPlan_WinPP104.md` | Manual commissioning test procedure against WinPP104. |

## Architecture

```
                    ┌─────────────────────┐
  SinglePoints[] ──▶│                     │
  DoublePoints[] ──▶│                     │◀── SingleCommands[]
  MeasuredValues[]─▶│    IEC104_Server    │◀── DoubleCommands[]
  Totals[] ────────▶│                     │◀── SetpointCommands[]
  Rtc, IsDst ──────▶│  (ASDU / point      │◀── ConnectionStatus[]
  station params ──▶│   mapping, GI,      │◀── Error
                    │   redundancy)       │
                    └──────────┬──────────┘
                               │ owns 2 instances
                    ┌──────────┴──────────┐
                    │                     │
             ┌──────▼──────┐      ┌───────▼─────┐
             │IEC104_Conn. │      │IEC104_Conn. │   each: APCI framing,
             │  (slot 1)   │      │  (slot 2)   │   t1/t2/t3/k/w, whitelist,
             └──────┬──────┘      └──────┬──────┘   TLS_SOCKET_2 (plain TCP)
                    │                     │
               TCP :Port             TCP :Port
```

`IEC104_Server` owns two `IEC104_Connection` instances — a redundancy group of up to two
simultaneous whitelisted clients. Exactly one is "Active" (receives spontaneous/periodic data)
at a time; both independently answer commands and General Interrogation regardless of role.

## Getting started

Wire one `IEC104_Server` instance per station into your program, e.g.:

```
IEC104Srv(
    SinglePoints := SinglePoints, DoublePoints := DoublePoints,
    MeasuredValues := MeasuredValues, Totals := Totals,
    Whitelist := Whitelist,
    Rtc := Devices.Controller.RTC, IsDst := DstHelper.IsDst,
    BindIP := '', Port := 2404,
    CommonAddress := 1, OriginatorAddress := 0,
    SP_IoaBase := 1, DP_IoaBase := 1001, MV_IoaBase := 2001, IT_IoaBase := 3001,
    SC_IoaBase := 4001, DC_IoaBase := 5001, SPCMD_IoaBase := 6001,
    T1_ms := 15000, T2_ms := 10000, T3_ms := 20000, K := 12, W := 8,
    ShortPulseDuration_ms := 1000, LongPulseDuration_ms := 5000);

SingleCommands   := IEC104Srv.SingleCommands;
DoubleCommands   := IEC104Srv.DoubleCommands;
SetpointCommands := IEC104Srv.SetpointCommands;
ConnectionStatus := IEC104Srv.ConnectionStatus;
```

### Changing the number of points

The point and command arrays hold 200 elements each (index 0–199). To change that, edit only the
upper bound of the array type in `IEC104_DataTypes.xml`; the server derives the element counts
itself and splits the General Interrogation response and the periodic Integrated Totals report
into as many ASDUs as needed.

| Array | Type to edit |
|---|---|
| `SinglePoints` / `DoublePoints` / `MeasuredValues` | `IEC104_SP_INFO_ARRAY` / `IEC104_DP_INFO_ARRAY` / `IEC104_MV_INFO_ARRAY` |
| `Totals` | `IEC104_IT_INFO_ARRAY` |
| `SingleCommands` / `DoubleCommands` / `SetpointCommands` | `IEC104_SC_CMD_ARRAY` / `IEC104_DC_CMD_ARRAY` / `IEC104_SP_CMD_ARRAY` |

Keep in mind:

- The `*_IoaBase` inputs must be spaced so the IOA ranges do not overlap. The defaults leave
  room for 1000 points or commands per type.
- All `Totals` elements are reported every minute, used or not, so size that array to what you need.
- Each command element has a `State` member with the server's own bookkeeping. Use only `.Value`
  in the application.
- The default `DC_IoaBase` and `SPCMD_IoaBase` used to be 4101 and 4201. To keep an existing
  master configuration, set these inputs to the old values and limit `IEC104_SC_CMD_ARRAY` and
  `IEC104_DC_CMD_ARRAY` to 100 elements each.

Populate `Whitelist[i].IPAddress`/`.Enabled` with up to 8 allowed client IPv4 addresses. IOA for
any point is `<Type>_IoaBase + array index`. See `IEC104_TestPlan_WinPP104.md` for the full
default IOA map and a step-by-step commissioning procedure against WinPP104.

### Inputs (selected)

| Input | Type | Default | Purpose |
|---|---|---|---|
| `SinglePoints` / `DoublePoints` / `MeasuredValues` / `Totals` | array | — | process data source arrays |
| `Whitelist` | `IEC104_WHITELIST_ARRAY` | — | up to 8 allowed client IPv4 entries, shared by both connections |
| `Rtc` | `IEC104_RTC` | — | wall-clock time (hours/min/sec/day/month/year); a `Seconds` rollover to 0 triggers the periodic Integrated Totals report; also used to build CP56Time2a timestamps |
| `IsDst` | `BOOL` | — | sets the CP56Time2a SU (summer-time) bit; wire from `FB_RtcUtcToCentralEurope.IsDst` if you only have UTC |
| `BindIP` / `Port` | string / `UINT` | `''` / 2404 | local listen address/port |
| `CommonAddress` / `OriginatorAddress` | `UINT` / `BYTE` | 1 / 0 | ASDU addressing |
| `COI` | `BYTE` | 0 | cause-of-initialization byte sent in `M_EI_NA_1` on startup (0 = local power switch on) |
| `*_IoaBase` | `UDINT` | see test plan | first IOA of each point/command type |
| `T1_ms`/`T2_ms`/`T3_ms`/`K`/`W` | `UDINT`/`UDINT`/`UDINT`/`UINT`/`UINT` | 15000/10000/20000/12/8 | APCI timers and flow-control window |
| `ShortPulseDuration_ms` / `LongPulseDuration_ms` | `UDINT` | 1000 / 5000 | SC/DC pulse-output auto-reset timing for QU=1/2 |

### Outputs

| Output | Type | Purpose |
|---|---|---|
| `SingleCommands` / `DoubleCommands` / `SetpointCommands` | array | command values written by the master, applied directly (no select/execute) |
| `ConnectionStatus[0..1]` | `IEC104_CONNSTATUS_ARRAY` | per-slot `Connected`/`Started`/`Active`/`PeerIP`/`LastError`, plus a 10-entry rolling `ErrorLog`/`ErrorLogCount` (timestamp + message, e.g. "connection closed by remote host" or "received sequence number is 10 but expected 13") and the send diagnostics `SendRetryCount`/`LastSendError`/`SendUnconfirmedCount`/`SendIgnoredCount` (`LastSendError` = 16#C210 only means the peer had already closed the connection) |
| `Error` | `BOOL` | TRUE if either connection's underlying socket reports a fatal (0xCxxx-class) error |

## Behavior summary

- **Startup**: on the first connection to complete STARTDT after station startup, the station
  sends `M_EI_NA_1` (end of initialization, type 70, COT=4) as that connection's first ASDU,
  ahead of any GI/spontaneous/command traffic — once per connection, not repeated on later
  reconnects of an already-initialized station.
- **General Interrogation**: QOI=20 only; returns SP → DP → MV → ACTTERM. Integrated Totals are
  intentionally excluded (no counter interrogation support — see `CONFORMANCE.md`).
- **Spontaneous data**: SP/DP/MV report on value or validity change, CP56Time2a-tagged, batched
  up to the connection's per-cycle ASDU budget; overflow rolls to the next PLC scan.
- **Periodic data**: Integrated Totals once per minute at `Rtc.Seconds = 0`. Values and timestamp
  are latched at that moment and sent in ASDUs of up to 16 objects.
- **Commands**: `C_SC_NA_1`/`C_DC_NA_1`/`C_SE_NC_1` execute immediately (no select/execute);
  ACTCON is immediate, ACTTERM follows automatically (after the QU-selected pulse duration for
  SC/DC, or on the next scan for persistent outputs and setpoints).
- **Redundancy**: exactly one of the two connections is Active at a time; commands and GI are
  served on both regardless of role.

See [CONFORMANCE.md](CONFORMANCE.md) for the full IEC 60870-5-104 interoperability list, and
[IEC104_TestPlan_WinPP104.md](IEC104_TestPlan_WinPP104.md) for a WinPP104-based commissioning
test plan.

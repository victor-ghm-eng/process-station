# Process Station: Siemens edition

The Process Station control logic ported from the Arduino UNO + Node-RED + Ignition build to a **Siemens S7-1500 (CPU 1511-1 PN) in S7-PLCSIM V20**, with a **WinCC Comfort TP1500** HMI simulated in **WinCC Runtime Advanced**. PLC and HMI are engineered in one **TIA Portal V20** project.

This edition is **simulation only**: there is no field hardware. A process model replaces the sensors.

Technical report (PDF): [../docs/Process_Station_Siemens_Report.pdf](../docs/Process_Station_Siemens_Report.pdf)

![WinCC Comfort Overview in AUTO, relay on, no alarm](../docs/img/siemens/wincc_overview_auto.png)

![WinCC Comfort Overview with the high-temperature alarm active and muted](../docs/img/siemens/wincc_alarm_muted.png)

## Architecture

![Siemens edition architecture](../docs/img/siemens/architecture_siemens.png)

| Layer | Component | Role |
|---|---|---|
| Process | `FB_TempSim` in OB30 (100 ms cyclic interrupt) | First-order thermal model: relay OFF heats towards 32 °C (tau 60 s), relay ON cools towards 20 °C (tau 40 s); humidity, light, obstacle and sensor fault |
| Field I/O (simulated) | `DB_SimIO` | Sensors, actuators, model settings and test overrides. On real hardware only these references change to %I / %Q |
| Control | `FB_ProcessStation` in OB1 | Port of the Arduino firmware |
| Interface | `DB_HMI` (DB10, standard access) | `Status` (DBB0-21) to the HMI, `Command` (DBB22-37) from the HMI |
| HMI | TP1500 Comfort, WinCC Runtime Advanced | Status pills, bars, setpoint entry, command buttons, trend view, discrete alarms |

## Behaviour

- **AUTO:** relay (cooling) ON when T > SP, OFF when T <= SP - 0.5 °C, held in between. Relay OFF if the sensor reading is invalid.
- **MANUAL:** relay follows RELAY ON / OFF. `Command.Relay` is only accepted in MANUAL.
- **RUN / STOP:** STOP forces the relay OFF.
- **Alarm:** latched when T > SP + 3 °C. **MUTE** silences the buzzer but the alarm stays active. **RESET** is only accepted once T is back within the limit (T <= SP + 3).
- **TEST:** `TestActive` for 4 s, relay, buzzer, red LED and green LED pulsed for 1 s each. `Status.Relay` (logical state) does not change.
- **Commands** are pulse Ints written by SetTag on the button's Press event; the PLC processes each one once and writes it back to 0. Same values as the former Modbus registers HR20-HR26.
- **Alarms in WinCC:** `UDT_PS_Status.AlarmWord` (Word), bit 0 = Alarm, bit 1 = NOT SensorOK, triggers the discrete alarms `ALM_HighTemp` and `ALM_SensorFault`.

## Contents

```text
siemens/plc/      SCL external sources 01-08, OB30 body to paste, import guide (README.md)
siemens/hmi/      HMI tag list, discrete alarms, button events, LastEvent texts, Comfort notes (README.md)
docs/Process_Station_Siemens_Report.pdf   Technical report of this edition
```

## How to run it (PLCSIM + WinCC Runtime Advanced)

Requirements: TIA Portal V20 with STEP 7 and WinCC (Comfort/Advanced), S7-PLCSIM V20. No hardware.

1. Create a project with `PLC_1` = CPU 1511-1 PN (6ES7511-1AK02-0AB0, FW V2.9), IP 192.168.0.1.
2. Import and generate the PLC sources **in order 01 to 08**, renumber `DB_HMI` to DB10 (standard access), create OB30 and paste its body. Step by step: [plc/README.md](plc/README.md).
3. Compile `PLC_1`, start S7-PLCSIM V20 (PLCSIM Softbus), download and put the CPU in RUN.
4. Add `HMI_1` = TP1500 Comfort, connect it to `PLC_1`, create the tags, the Overview screen, the button events and the two discrete alarms: [hmi/README.md](hmi/README.md).
5. Compile `HMI_1` (rebuild all) and **Start simulation** (not "with tag simulator").
6. Test: change the setpoint below T - 3 to raise the alarm, MUTE, RESET (rejected while T is high), raise the setpoint and RESET again, MANUAL with RELAY ON / OFF, TEST, STOP / START. A watch table on `DB_SimIO.Override` forces temperature or a sensor fault; `DB_SimIO.Settings.TimeScale` = 5 speeds the model up.

The TIA Portal project archive is not included; the project is rebuilt from these sources and notes.

## Limitations

- Simulation only: no physical I/O, no PROFINET devices, no field noise.
- Standard PLCSIM has no external network interface, so Ignition or any other external SCADA cannot connect to this CPU (that needs S7-PLCSIM Advanced).
- Comfort gauges render poorly in the simulator; bars with I/O fields are used instead.
- The trend view's value table shows values **at the ruler**, about 50 s behind the live value with the ruler at mid-axis. The curves are correct.
- In the recorded runtime footage the RUN indicator does not follow `Status.Running` (it lights only during the alarm); its animation tag must be checked. STOP / START themselves work.
- Adding `AlarmWord` moved the `Command` area from DBB20 to DBB22. The HMI uses symbolic access and is unaffected; absolute-address clients must use the new offsets.
- Tests are manual and screen-recorded; no automated test client and no timing measurements in this edition.

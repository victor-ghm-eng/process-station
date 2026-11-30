# HMI: WinCC Comfort TP1500 (WinCC Runtime Advanced)

Configuration notes for `HMI_1 [TP1500 Comfort]` in the same TIA Portal V20 project as `PLC_1`, simulated with **WinCC Runtime Advanced** against S7-PLCSIM V20.

| File | Content |
|---|---|
| `hmi_tags_comfort.csv` | HMI tag list (tag table `ProcessStation`), PLC tag, acquisition cycle and screen use. Reference list, not a TIA import file |
| `discrete_alarms.csv` | The two discrete alarms and their trigger bits |
| `button_events.csv` | Press > SetTag function of every command button |
| `last_event_codes.csv` | `LastEvent` codes 0..18 with English texts (for an optional text list) |

## 1. Device and connection

1. **Project tree > Add new device > HMI > SIMATIC Comfort Panel > TP1500 Comfort** (15 in, 1280 x 800). Device name `HMI_1`.
2. **Devices & networks > Connections**: drag an **HMI connection** from the panel to `PLC_1`, same PN/IE subnet (for example panel 192.168.0.3, PLC 192.168.0.1).

## 2. HMI tags

Open `DB_HMI` and drag it onto the HMI tag table `ProcessStation` (or create the tags by hand from `hmi_tags_comfort.csv`). Tags are named `DB_HMI_Status_<member>` and `DB_HMI_Command_<member>`, with **symbolic access**. Acquisition cycle: 100 ms for Temperature, Setpoint and Alarm; 500 ms for the other status tags; commands are written on demand.

## 3. Overview screen

Layout copied from the Ignition *Process Station - Overview* view: status column on the left, Light / Humidity / Temperature in the centre, command buttons, trend view top right, alarm view across the bottom.

**Status indicators** (Button objects used as pills). **Properties > Animations > Display > Add new animation > Appearance**, type **Range** (Comfort has no Bin type):

| Indicator | Tag | Range 0 (off) | Range 1 (on) |
|---|---|---|---|
| OBSTACLE | `DB_HMI_Status_Obstacle` | fill 208,208,208 / text 117,117,117 | fill 33,33,33 / text white |
| SENSOR OK | `DB_HMI_Status_SensorOK` | same | same |
| ALARM | `DB_HMI_Status_Alarm` | same | fill **198,40,40** / text white |
| MUTED | `DB_HMI_Status_AlarmMuted` | same | fill 33,33,33 / text white |
| RELAY | `DB_HMI_Status_Relay` | same | same |
| AUTO | `DB_HMI_Status_ModeAuto` | same | same |
| RUN | `DB_HMI_Status_Running` | same | same |
| TEST | `DB_HMI_Status_TestActive` | same | same |

**Light, Humidity, Temperature.** Bars (Light and Humidity 0..100 %, Temperature 0..50 degC) with an output I/O field under each one. Gauges were tried first, but Comfort gauges render poorly in the Runtime Advanced simulator, so they were replaced by bars copied from the Temperature bar.

**Setpoint.** Input I/O field on `DB_HMI_Command_Setpoint` and an output I/O field on `DB_HMI_Status_Setpoint` (label `SP:`).

**Command buttons.** **Properties > Events > Press > Add function > SetTag**, values in `button_events.csv`. Nothing is written on Release: the PLC clears every command to 0 after processing it.

**Trend view.** Two curves, `DB_HMI_Status_Temperature` and `DB_HMI_Status_Setpoint`, both on the left axis (0..50).

**Alarm view.** Shows the discrete alarms below.

## 4. Discrete alarms

Comfort discrete alarms need a Word/Int trigger tag and a bit number, not a Bool tag. `UDT_PS_Status.AlarmWord` was added for this and is written at the end of `FB_ProcessStation`:

```
#Status.AlarmWord.%X0 := #Status.Alarm;
#Status.AlarmWord.%X1 := NOT #Status.SensorOK;
```

**HMI_1 > HMI alarms > Discrete alarms**:

| ID | Name | Alarm text | Class | Trigger tag | Bit |
|---|---|---|---|---|---|
| 1 | ALM_HighTemp | High temperature alarm (T > SP + 3) | Errors | DB_HMI_Status_AlarmWord | 0 |
| 2 | ALM_SensorFault | Sensor fault | Errors | DB_HMI_Status_AlarmWord | 1 |

## 5. Simulation

1. S7-PLCSIM V20 running with the project downloaded and the CPU in RUN.
2. Right-click **HMI_1 > Compile > Hardware and software (rebuild all)**: 0 errors.
3. Right-click **HMI_1 > Start simulation**. Do not use **With tag simulator**: that mode does not talk to the PLC.
4. If the panel shows no values, check **Set PG/PC Interface** (access point S7ONLINE pointing to the PLCSIM interface).

## 6. Known limitations

- **Trend value table.** The table under the trend view shows each curve's value **at the ruler (read line)**, not the latest sample. With the ruler at mid-axis it lags about 50 s behind the bar and I/O fields. The curves themselves are correct. Hide the table or move the ruler to the right edge if the latest value is needed.
- **Right axis.** The trend's right axis (0..100) is not used by either curve and can be removed.
- **Gauges.** Replaced by bars, see above.
- **RUN indicator.** In the recorded runtime footage of 30 Nov 2026 the RUN pill stays grey in normal operation and lights only while the high-temperature alarm is active, although STOP and START visibly act on the relay. This points at the indicator's Appearance animation tag (expected `DB_HMI_Status_Running`); check it before reusing the screen.

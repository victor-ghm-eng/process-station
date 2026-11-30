# PLC sources (S7-1500, TIA Portal V20)

SCL external sources for `PLC_1 [CPU 1511-1 PN]` (6ES7511-1AK02-0AB0, firmware V2.9), run in S7-PLCSIM V20.

| File | Block | Content |
|---|---|---|
| `01_UDT_PS_Status.udt` | PLC data type `UDT_PS_Status` | Status image, 22 bytes (includes `AlarmWord`) |
| `02_UDT_PS_Command.udt` | PLC data type `UDT_PS_Command` | Pulse commands, 16 bytes |
| `03_DB_HMI.db` | Global DB `DB_HMI` | HMI exchange DB, **standard (non-optimised) access**, renumber to DB10 |
| `04_DB_SimIO.db` | Global DB `DB_SimIO` | Simulated field I/O: sensors, actuators, model settings, overrides |
| `05_FB_TempSim.scl` | FB `FB_TempSim` | First-order thermal process model, humidity, light, obstacle, sensor fault |
| `06_FB_ProcessStation.scl` | FB `FB_ProcessStation` | Control logic: AUTO/MANUAL, hysteresis, latched alarm, MUTE/RESET, RUN/STOP, output test |
| `07_iDB_Instances.db` | Instance DBs `iTempSim`, `iProcessStation` | Instances of the two FBs |
| `08_OB1_Main.scl` | OB1 `Main` | Calls `FB_ProcessStation` |
| `09_OB30_Simulation_PASTE.txt` | OB30 `OB_Simulation` body | **Not an external source.** Pasted into a cyclic interrupt OB created by hand |

## Import order

The order matters: the PLC data types must exist before the DBs and FBs that use them, and the FBs before their instance DBs and OB1.

1. In the **Project tree**, under **PLC_1 [CPU 1511-1 PN]**, double-click **External source files > Add new external file**.
2. Select `01_UDT_PS_Status.udt` to `08_OB1_Main.scl` (Shift-click) and click **Open**.
3. For each file, **in order from 01 to 08**: right-click the file > **Generate blocks from source**, and wait until it finishes before the next one.
   - After 01 and 02 the types appear in **PLC data types**; after 03 and 04 the DBs; after 05 and 06 the FBs; after 07 the instance DBs; after 08 **Main [OB1]** is replaced.
   - When generating 08, TIA asks to overwrite the default LAD **Main [OB1]**: confirm. If it refuses, delete **Main [OB1]** and generate 08 again.
4. **DB_HMI**: right-click > **Properties > General**, untick **Automatic** and set **Number** = `10`. Under **Attributes**, check that **Optimized block access** is **not** ticked.
5. **OB30**: **Program blocks > Add new block > Organization block > Cyclic interrupt**, name `OB_Simulation`, number `30`, language **SCL**, cycle time `100000` us (100 ms). Open it and paste the code from `09_OB30_Simulation_PASTE.txt` below the comment header. If you change the OB30 period, change `CycleTime := 0.1` to match (in seconds).
6. Right-click **PLC_1 > Compile > Hardware and software (only changes)**. Expected: 0 errors (a warning for the unused constant `EV_NONE` is normal).
7. Start **S7-PLCSIM V20** (PLCSIM Softbus), power on the instance, then **Download to device** from TIA (PG/PC interface: PLCSIM), and **Start all** to put the CPU in RUN.

## Memory layout of DB_HMI (DB10)

| Area | Offsets | Direction |
|---|---|---|
| `Status` (`UDT_PS_Status`) | DBB0 .. DBB21 | PLC to HMI |
| `Status.AlarmWord` | DBW20 | Bit 0 = `Alarm`, bit 1 = `NOT SensorOK` |
| `Command` (`UDT_PS_Command`) | DBB22 .. DBB37 | HMI to PLC, pulse Ints, cleared to 0 by the PLC |

`AlarmWord` was appended after `Reserved` so that the original Status offsets (DBB0..DBB19) stay where they were. The Command area therefore moved from DBB20 to DBB22. The WinCC Comfort HMI uses symbolic access and is not affected; any client that uses absolute addresses for `Command` (for example a future Ignition S7 driver connection) must use the new offsets.

## Testing without the HMI

From a watch table: write a `"DB_HMI".Command.*` value with **Modify > Modify now** (never a permanent modify, the PLC clears the pulse every scan). `"DB_SimIO".Settings.TimeScale` = 5 speeds the model up. `"DB_SimIO".Override.TempEnable` / `.Temp` force the temperature; `"DB_SimIO".Override.SensorFault` = TRUE simulates a sensor read error.

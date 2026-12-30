---
name: renode-scenario-injection
description: Author, run, and debug interactive Renode .resc scenarios, manual or scripted CAN/UART/ADC/GPIO/SPI injection scripts, and live CAN/Wireshark monitoring across ARTTU single-ECU and 9-ECU whole-system simulations. Use when building injection scripts, custom .resc scenarios, or investigating live ECU bus behavior; use renode-gdb-debug for GDB source debugging and run_tests.py/system_sim.py for CI regression suites.
---

# Renode Scenario & Message Injection

Author deterministic, reproducible `.resc` scenarios and injection scripts for ARTTU firmware without editing production C/C++ code.

## When to use this skill

- Creating or editing standalone `.resc` scenarios for interactive bench testing.
- Injecting CAN (11-bit or 29-bit), UART/RS-232, ADC, GPIO, or SPI load stimuli into a single ECU or the 9-ECU `canHub`.
- Attaching live console CAN monitors (`Logger.Log`) or Wireshark captures (`emulation LogCANTraffic`).
- For GDB breakpoints, watchpoints, and source-level stepping, use the repository's `renode-gdb-debug` skill instead.
- For authoritative CI pass/fail verification, run `test/renode/harness/run_tests.py` (single-ECU) or `renode_system/system_sim.py test` (whole-system).

## Per-ECU loading matrix

Always load custom `.cs` models with `include @...` **before** `machine LoadPlatformDescription @...`. Paths below are relative to each repository root.

| Repo / Node | Custom `.cs` (`include @...`) | Platform `.repl` | CAN Peripheral | ELF (`sysbus LoadELF @...`) | Post-load `reset_cmds` |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `Galvanic-Isolator` (`gi_left` / `gi_right`) | *(none)* | `test/renode/platforms/art27_gi.repl` | `sysbus.fdcan1` | `build/Debug/GI_V1.elf` (L) / `build/Right/GI_V1.elf` (R) | — |
| `CAN-Gateway-2.0` (`gateway_front` / `gateway_rear`) | *(none)* | `test/renode/platforms/art27_gateway.repl` | `sysbus.fdcan1` | `build/Debug/ART27_CAN_Gateway.elf` (F) / `build/Rear/ART27_CAN_Gateway.elf` (R) | — |
| `Power_Distribution_Module` (`pdm`) | `test/renode/peripherals/VN9D5D20.cs` | `test/renode/platforms/art27_pdm.repl` | `sysbus.fdcan1` | `build/Debug/ART_27_PDM.elf` | `sysbus WriteDoubleWord 0xE000E018 0` |
| `Dashboard` (`dashboard`) | `test/renode/peripherals/STM32H5_FDCAN.cs` | `test/renode/platforms/art26_dashboard.repl` | `sysbus.fdcan1` | `build/RenodeHeadless/ART26_Dashboard_Headless.elf` | — |
| `Tire-Temperature-Sensor` (`tire_temp`) | *(none)* | `test/renode/platforms/art27_temp_sensor.repl` | `sysbus.fdcan1` | `build/Debug/ART_27_Temp_Sensor.elf` | — |
| `Telemetry` (`telemetry`) | `test/renode/peripherals/STM32H5_SDMMC.cs`, `test/renode/peripherals/STM32H5_ETH.cs` | `test/renode/platforms/art26_telemetry_node.repl` | `sysbus.fdcan1` | `build/Debug/ART26_Telemetry_Node.elf` | Optional FAT32 `SdCardFromFile` (`sysbus.sdmmc1`) |
| `Charger` *(standalone, excluded from `system.yaml`)* | `test/renode/peripherals/ChargerFlexCAN.cs`, `test/renode/peripherals/ChargerGPIO.cs` | `test/renode/platforms/charger_teensy4.repl` | `sysbus.can1` | `build/renode/Charger.elf` | `sysbus.cpu VectorTableOffset 0x60000000`; `PC` from `0x60000004`; `SP` from `0x60000000` |
| `BMS-Master` (`bms_master`) | `test/renode/BQ79600Model.cs` | `test/renode/bms_vehicle.repl` | `sysbus.fdcan1` | `build/Vehicle/ART_27_BMS_Master.elf` | `sysbus.nvic Frequency 500000000`; `sysbus WriteDoubleWord 0xE000E018 0` |

## Critical Renode Monitor syntax rules

1. **Single-line inline Python only.** Renode Monitor splits commands on newlines. Never write a multi-line `python "..."` block inside `-e` or `.resc` (it fails with `Could not tokenize here`). Keep inline `python "..."` on **one line** using `;`, or place multi-line logic in a `.py` file loaded via `include @helper.py`.
2. **Use `Logger.Log`, not bare `print()`.** Inside `FrameSent` / event callbacks, log with `Antmicro.Renode.Logging.Logger.Log(LogLevel.Info, ...)` so output reliably appears in Renode Monitor and `logFile @...` captures.
3. **Pause and bound virtual time.** Never rely on host `sleep`. Always inject while paused and advance with bounded `emulation RunFor "0.1"` so watchdogs (`Galvanic-Isolator` 500 ms CAN timeout, `Charger` BMS timeout, `PDM` IWDG) behave deterministically.
4. **Verify firmware parser AND DBC before encoding payloads.** Several repositories have known DBC-vs-firmware scaling or ART26-vs-ART27 layout drift (for example `Galvanic-Isolator` `0x0E0`, `CAN-Gateway-2.0` `0x0A0`/`0x0B0`/`0x0B2`). Read the actual C receiver (`can_comm.c` / parser) alongside `MAIN_DBC.dbc` before constructing raw frame bytes.
5. **Preserve path quoting.** Quote paths containing spaces and use Renode's `@` prefix for script/file arguments.

## Verified injection primitives

### CAN frames (11-bit standard & 29-bit extended)

Use `sysbus.fdcan1` on STM32 ECUs and `sysbus.can1` on `Charger`:

```text
# 11-bit standard frame (example: GI 0x0E0 Enable=1, L=50%, R=65%, Max=100%)
python "from Antmicro.Renode.Core.CAN import CANMessageFrame; monitor.Machine['sysbus.fdcan1'].OnFrameReceived(CANMessageFrame(0x0E0, System.Array[System.Byte]([0x01, 0x00, 0x00, 0x32, 0x41, 0x00, 0x64, 0x00])))"

# 29-bit extended frame (example: Charger Elcon 0x18FF50E5)
python "from Antmicro.Renode.Core.CAN import CANMessageFrame; monitor.Machine['sysbus.can1'].OnFrameReceived(CANMessageFrame(0x18FF50E5, System.Array[System.Byte]([0x0F, 0xA0, 0x00, 0x64, 0x00, 0x00, 0x00, 0x00]), True, False, False, False))"
```

### Live CAN monitoring (console, log file, Wireshark)

```text
# Console CAN TX sniffer (must remain ONE line)
python "from Antmicro.Renode.Logging import Logger, LogLevel; monitor.Machine['sysbus.fdcan1'].FrameSent += lambda f: Logger.Log(LogLevel.Info, '[CAN TX] id=0x%03X dlc=%d data=%s' % (f.Id, len(f.Data), ' '.join('%02X' % x for x in f.Data)))"

# Persist Monitor + CAN TX output to disk
logFile @can_trace.log

# Graphical Wireshark capture (requires Wireshark installed & configured)
emulation LogCANTraffic
# Or for a single hub:
emulation CreateWiresharkForCAN "canHub"
```

### UART / RS-232

- **Interrupt/polling UARTs** (e.g. `Telemetry` `sysbus.usart1`): `sysbus.usart1 WriteChar 0x41` or `python "for b in b'HELLO\r\n': monitor.Machine['sysbus.usart1'].WriteChar(b)"`.
- **Circular DMA UART RX** (e.g. `Galvanic-Isolator` `uart4`): Renode's STM32L5 UART model does not trigger GPDMA circular RX on `WriteChar`. While paused, write payload bytes into the RX ring buffer first, update `current_pos`, and publish the ready flag (`new_uart_data_flag = 1`) **last** (resolving struct field addresses from ELF DWARF debug info via `pyelftools` as in `Galvanic-Isolator/test/renode/support/gi_helpers.py`).

### Physical peripherals

```text
# CAN-Gateway-2.0 ADC (microvolts, 0..3300000) and fault button
sysbus.adc1 SetVoltage 2500000 12
sysbus.gpioPortC.nmos1_status Press
sysbus.gpioPortC.nmos1_status Release

# Power_Distribution_Module VN9D5D20 bank (chipIdx, channel, milliamps)
sysbus.spi1.vn9Bank SetChannelCurrentMilliamps 0 0 12500

# Charger GPIO (14=START, 20=SDC, 3=PRECH, 4=AIR+, 5=AIR-, 18=AMS_ERR)
sysbus.gpio SetInputPin 20 true
sysbus.gpio ReadOutputPin 4
```

## Reusable `.resc` scenario template

```text
emulation CreateCANHub "canHub"
mach create "<machine>"
# include @<custom_peripheral.cs>   # if required by the loading matrix
machine LoadPlatformDescription @<platform.repl>
connector Connect <can_peripheral> canHub
sysbus LoadELF @<firmware.elf>
# <post-load reset_cmds if required>

python "from Antmicro.Renode.Logging import Logger, LogLevel; monitor.Machine['<can_peripheral>'].FrameSent += lambda f: Logger.Log(LogLevel.Info, '[CAN TX] id=0x%03X dlc=%d data=%s' % (f.Id, len(f.Data), ' '.join('%02X' % x for x in f.Data)))"

# Boot
emulation RunFor "0.2"

# Inject stimulus while paused, then advance bounded virtual time
python "from Antmicro.Renode.Core.CAN import CANMessageFrame; monitor.Machine['<can_peripheral>'].OnFrameReceived(CANMessageFrame(0x0E0, System.Array[System.Byte]([0x01, 0x00, 0x00, 0x32, 0x41, 0x00, 0x64, 0x00])))"
emulation RunFor "0.1"
```

## Verification checklist

1. Headless smoke test (append `quit` or pass `-e 'quit'` so the process exits cleanly):
   ```bash
   renode --disable-xwt --console -e 'include @<scenario>.resc; quit'
   ```
   Confirm exit code `0`, zero `Could not tokenize here` / `There was an error executing command` warnings, and expected `[CAN TX]` frames.
2. For multi-field DMA/RAM injections, confirm the ready/command field was written **last** while paused.
3. Keep scenario evidence clearly separate from hardware validation and record the ELF path, `.repl`, injected payloads, virtual durations, and observed frames.
4. For CI regression coverage, promote verified scenarios into the repo's `test/renode/suites/*.robot` and re-run `test/renode/harness/run_tests.py`.

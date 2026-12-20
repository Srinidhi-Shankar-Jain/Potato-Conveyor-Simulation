# Kartoffel-Förderanlage – SPS-Simulation

A PLC-controlled simulation of a potato conveying line with three conveyors and tank-level regulation. The project integrates a Siemens S7-1500 (CPU 1511-1 PN), TIA Portal V19, a WinCC HMI (TP700 Comfort), S7-PLCSIM and a Factory I/O scene.

## Main features

- Manual and automatic operation of three conveyors.
- Startup warning and sequential start (C3 → C2 → C1) and stop (C1 → C2 → C3).
- Motor and motion fault monitoring, fault acknowledgement and simulated emergency-stop/restart interlocks.
- Tank-level regulation with adjustable minimum and maximum thresholds, analog signal scaling and validity checks.
- Digital input mapping, lamp outputs and HMI-based operation, monitoring and fault simulation.

## Project files

| File | Description |
| --- | --- |
| [TIA Portal V19 project archive (.zap19)](./TIA%20Projects/Potato_Conveyor_S7-1500_TIA-V19_20261213_2351.zap19) | Archived PLC and HMI project |
| [Factory I/O scene (.factoryio)](./Potato%20Line%203D.factoryio) | 3D conveyor simulation |

## PLC program documentation

The following PDFs provide readable exports of the main organization block and function blocks.

| Block | Description |
| --- | --- |
| [Main (OB1)](./Main_OB1.pdf) | Calls and connects the PLC control blocks |
| [FB_Conveyor](./FB_Conveyor.pdf) | Manual/automatic operation, motor and motion faults, and fault acknowledgement |
| [FB_LineControl](./FB_LineControl.pdf) | Automatic line coordination and prevention of unintended restart |
| [FB_StartSequence](./FB_StartSequence.pdf) | Sequential startup after the warning |
| [FB_StopSequence](./FB_StopSequence.pdf) | Sequential shutdown |
| [FB_LevelControl](./FB_LevelControl.pdf) | Tank-level regulation and fill demand |

## Screenshots

### Factory I/O simulation

![Potato conveyor line in Factory I/O](./FactoryIO_Scene.png)

### HMI overview

![Line status, controls, and tank level](./HMI_Overview.png)

### HMI conveyor controls

![Individual conveyor controls and fault indicators](./HMI_Conveyors.png)

### HMI settings and simulation

![Tank level settings and live values](./HMI_Settings.png)

The maximum level is adjustable. The settings screenshot shows an example value of 8,500 L; the documented regulation tests used 8,000 L.

## How to run the simulation

**Software:** TIA Portal V19, S7-PLCSIM V19, WinCC Runtime Advanced V17 and Factory I/O with the Siemens S7-PLCSIM driver.

1. Download the [TIA Portal archive](./TIA%20Projects/Potato_Conveyor_S7-1500_TIA-V19_20261213_2351.zap19), open it in TIA Portal V19 and choose a folder to extract it to.
2. Select `PLC_1`, start simulation, load the project into S7-PLCSIM and set the simulated CPU to RUN.
3. Open the [Factory I/O scene](./Potato%20Line%203D.factoryio), select the Siemens S7-PLCSIM driver and S7-1500, connect and run the scene.
4. Select `HMI_PotatoLine [TP700 Comfort]` in TIA Portal and start the HMI simulation.
5. For HMI-based control in simulation, verify that `DB_InputSignals.UseHardwareInputs` is FALSE. Use the TRUE setting only when intentionally testing the mapped hardware inputs in the simulation. Keep all simulated fault injections off for normal operation.
6. On the HMI, enable Line Simulation for the internal level simulation. For a basic conveyor demonstration, leave Regulations OFF. Select AUTO on all three conveyors, enable the line, confirm that Run Permit is active and press Start on the Overview screen.
7. For the level-regulation demonstration, enable Regulations and use a minimum level of 3,000 L and a maximum level of 8,000 L (tank capacity: 12,000 L).

## Simulation tests

| Test | Result |
| --- | --- |
| Automatic start and stop | Startup warning, C3 → C2 → C1 startup, and C1 → C2 → C3 shutdown worked. |
| Manual operation | Local Start and Stop worked on all three conveyors. Holding Start while releasing Stop required a fresh Start command. |
| Faults and emergency stops | Motor and motion faults, fault acknowledgement, and all four simulated emergency-stop inputs were checked. Releasing an emergency stop did not restart the line. |
| Tank level control | The fill cycle switched at 3,000 L and 8,000 L. Analog scaling, invalid inputs, and invalid settings were checked. |
| Digital I/O | All 18 digital input mappings and eight lamp outputs were checked in simulation. |
| Integrated run | Factory I/O material flow worked through two fill, stop, drain, and restart cycles. |

Exact timing measurements were deferred. These results refer to the virtual simulation, not physical commissioning or validation of a safety system.

## PLC Function Blocks
- [Main (OB1)](./Main_OB1.pdf) — Shows how the PLC program calls and connects the control blocks.
- [Conveyor control](FB_Conveyor.pdf) — Manual/Auto operation, motor faults and fault acknowledgement.
- [Automatic line control](FB_LineControl.pdf) — Coordinates the three conveyors and blocks unintended restart.
- [Startup sequence](FB_StartSequence.pdf) — Starts the conveyors in order after the warning.
- [Shutdown sequence](FB_StopSequence.pdf) — Controls the staged shutdown.

## Screenshots

### Factory I/O simulation
![Potato conveyor line in Factory I/O](./FactoryIO_Scene.png)

### HMI overview
![Line status, controls, and tank level](./HMI_Overview.png)

### HMI conveyor controls
![Individual conveyor controls and fault indicators](./HMI_Conveyors.png)

### HMI settings and simulation
![Tank level settings and live values](./HMI_Settings.png)

## How to run the simulation

**Software** — TIA Portal V19, S7-PLCSIM V19, WinCC Runtime Advanced V17,
and Factory I/O with the Siemens S7-PLCSIM driver.

1. Download the `.zap19` archive from [TIA Projects](./TIA%20Projects/).
   Open it in TIA Portal V19 and choose a folder to extract it to.
2. Select `PLC_1`, start simulation, and load the project into S7-PLCSIM.
   Set the simulated CPU to RUN.
3. Open the `.factoryio` scene. Select the Siemens S7-PLCSIM driver,
   choose S7-1500, connect, and run the scene.
4. In TIA Portal, select `HMI_PotatoLine [TP700 Comfort]` and click
   **Start simulation** to open the HMI.
5. For a demo, select AUTO on all three conveyors, enable the line,
   and press **Start** on the HMI Overview. Watch the startup warning
   and the conveyors start in order C3 → C2 → C1.

   ## Simulation tests

| Test | Result |
| --- | --- |
| Automatic start and stop | Startup warning, C3 → C2 → C1 startup, and C1 → C2 → C3 shutdown worked. |
| Manual operation | Local Start and Stop worked on all three conveyors. Holding Start while releasing Stop required a fresh Start command. |
| Faults and emergency stops | Motor and motion faults, fault acknowledgement, and all four simulated emergency-stop inputs were checked. Releasing an emergency stop did not restart the line. |
| Tank level control | The fill cycle switched at 3,000 L and 8,000 L. Analog scaling, invalid inputs, and invalid settings were checked. |
| Digital I/O | All 18 digital input mappings and eight lamp outputs were checked in simulation. |
| Integrated run | Factory I/O material flow worked through two fill, stop, drain, and restart cycles. |

Exact timing measurements were deferred.

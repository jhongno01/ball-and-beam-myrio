# Ball & Beam · myRIO + Stepper

<p>
  <img src="https://img.shields.io/badge/LabVIEW-2021%20SP1-FFDB00?style=flat-square" alt="LabVIEW 2021 SP1">
  <img src="https://img.shields.io/badge/NI%20myRIO--1900-Real--Time-0B5FA5?style=flat-square" alt="NI myRIO-1900">
  <img src="https://img.shields.io/badge/Drive-NEMA17%20%2B%20TB6600-475569?style=flat-square" alt="NEMA17 + TB6600">
  <img src="https://img.shields.io/badge/CAD-Onshape%20%C2%B7%20STEP-2C7BE5?style=flat-square" alt="CAD: Onshape, STEP">
  <img src="https://img.shields.io/badge/Status-Demo%20completed-22C55E?style=flat-square" alt="Status: demo completed">
</p>

A ping-pong ball rolls on two wooden rails tilted by a stepper motor. An IR sensor reads where the ball is, and a PID loop on the NI myRIO moves it to the target set on a slider.

This was my individual final project for *Computer Applied Control* (Dongguk University, 2026). I designed the mechanism, 3D-printed it and wrote the LabVIEW code. The drive was switched from a geared DC motor to a stepper **one day before the demo**, and the stepper version passed the live demo.

<p align="center">
  <img src="docs/media/demo.gif" alt="Live demo: tracking the target and recovering from a push" width="90%">
  <br><sub>Live demo · target tracking and recovery after a push</sub>
</p>

| CAD (Onshape) | v1 · geared DC motor | v2 · stepper (final) |
|:---:|:---:|:---:|
| <img src="docs/images/cad_assembly.png" width="300"> | <img src="docs/images/rig_v1_dc.jpg" width="300"> | <img src="docs/images/rig_v2_stepper.jpg" width="300"> |

## Highlights

- **Crank–link mechanism.** A 40 mm crank and a 120 mm link lift the free end of a 475 mm beam. Near level, 10° at the motor gives about 0.84° at the beam, which allows fine angle control.
- **Two real-time loops.** A 20 ms control loop (IR → filter → state machine → PID) and a 1 ms loop that generates the step pulses in software.
- **Smooth drive.** A jerk-limited S-curve profile, a hysteresis deadband and 1/16 microstepping stopped the vibration and the ball bouncing.
- **Settle-hold and level offset.** These remove the hunting near the target and the zero shift when the stepper is enabled.

## System

| Loop | Period | What it does |
|---|---|---|
| Control | 20 ms | IR read, 8 to 45 cm clamp and low-pass filter → state machine (Init · Ready · Run · Tune · Fault) → ball PID → motor angle command (±40° limit) + level offset / settle-hold |
| Step generation | 1 ms | deadband → S-curve (jerk / accel / speed limits, ≤ 1 step per tick) → STEP / DIR pulses, ENA |

<p align="center"><img src="docs/images/front_panel.png" alt="LabVIEW front panel on demo day" width="85%"><br>
<sub>Front panel on demo day. The ball converges to r = 40 cm, then settle-hold holds the beam level (flat angle command).</sub></p>

## Parts

| Part | Qty | Notes |
|---|:---:|---|
| NI myRIO-1900 | 1 | LabVIEW Real-Time target |
| NEMA17 stepper + TB6600 driver | 1 | 1/16 microstep (3200 pulses/rev) |
| Sharp GP2Y0A21YK0F IR distance sensor | 1 | analog output; mounted behind the rail start to respect its minimum range |
| Wooden dowel, Ø8 × 400 mm | 2 | ball rails, 20 mm apart |
| 605ZZ bearing (5 × 14 × 5 mm) | 4 | pivot, beam end, crank joint ×2 |
| Ping-pong ball, Ø40 mm | 1 | |
| 3D-printed parts | 12 types | base, pivot frame, rail holders, IR holder, crank, link, motor brackets ([`cad/`](cad)) |
| M4 screws, M3 set screws | – | joints and rail clamping |

<details>
<summary><b>Wiring (myRIO MXP connector A)</b></summary>

| Signal | myRIO pin |
|---|---|
| IR sensor output | AI0 (pin 3) |
| TB6600 PUL+ / DIR+ / ENA+ | DIO0 (pin 11) / DIO1 (pin 13) / DIO2 (pin 15) |
| PUL− / DIR− / ENA− | DGND (pin 12) |

ENA high disables the driver and leaves the motor free.
</details>

## Problem solving

| # | Problem | Cause | Fix |
|---|---|---|---|
| 1 | With the DC motor, the ball swung between 9 and 28 cm around a 20 cm target | Static friction: the motor needs ≥ 70 % duty to start, then overshoots, leaving about ±6° shaft error and stick-slip | Replaced it with a **NEMA17 + TB6600** stepper |
| 2 | IR distance jumped (up to 500 cm) when the ball left the range, kicking the D term | Distance is computed from 1/V | Clamped to **8 to 45 cm** and added a low-pass filter |
| 3 | Constant chatter at standstill | Every small PID change became a step | **Deadband with hysteresis** |
| 4 | Ball bounced while the beam moved | Raw steps with no acceleration control | **Jerk-limited S-curve** profile |
| 5 | Gear-like vibration during slow moves | Coarse microstepping | **1/16 microstep** |
| 6 | Ball hunted around the target; small steady-state error | Stepper snaps to a pole on enable, shifting the zero | **Level offset** (calibrated in Tune mode), **I term**, and **settle-hold** inside ±1.5 cm |

## Getting started

Requirements: LabVIEW 2021 SP1 (32-bit), LabVIEW myRIO Toolkit 2021, PID VIs.

1. Open `labview/Ball_and_Beam.lvproj` → run `BallBeam_Stepper.vi` under the myRIO target (USB: `172.22.11.2`).
2. Turn **Enable** on, then **Tune Mode** on. Adjust `Manual Target` until the ball stays still, enter that value in `Level offset`, then set `Manual Target` back to 0.
3. Turn Tune Mode off and move the **Target x** slider.
4. To stop, turn **Enable** off first, then press **STOP**.

<details>
<summary><b>Parameters on demo day</b></summary>

| Parameter | Value |
|---|---|
| Kc / Ti / Td | 3.0 / 0.1 min / 0.012 min |
| Motor angle limit | ±40° |
| Filter alpha | 0.2 |
| Deadband | 2 steps |
| Accel / Jerk / Max speed | 1200 °/s² / 20000 °/s³ / 110 °/s |
| Pulses per rev | 3200 |
| Settle band | 1.5 cm |
| Level offset | −3° (specific to this setup; recalibrate) |

</details>

## Repository

```
labview/   LabVIEW project. BallBeam_Stepper.vi is the main VI (final stepper version);
           also test VIs and the earlier DC-motor version
cad/       ball_and_beam_asm.step (assembly), parts/*.step,
           ball_and_beam_print_bambu.3mf (print plates incl. stepper bracket)
docs/      README images and demo GIF
```

The STEP assembly shows the v1 DC-motor bracket. The stepper bracket mount is only in the `.3mf` print file. `Main.vi` and `labview/documentation/` are from the NI myRIO project template.

---

**Hongseok Jeon** · [GitHub](https://github.com/jhongno01) · [MIT License](LICENSE)

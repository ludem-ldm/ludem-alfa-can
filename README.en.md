# Ludem Alfa Can

**English** · [Italiano](README.md)

<p>
  <a href="https://github.com/ludem-ldm/ludem-alfa-can/releases/latest"><img alt="Release" src="https://img.shields.io/github/v/release/ludem-ldm/ludem-alfa-can?label=release"></a>
  <img alt="Free for personal use" src="https://img.shields.io/badge/license-personal%20use-blue">
  <img alt="Android 12+" src="https://img.shields.io/badge/Android-12%2B-3ddc84?logo=android&logoColor=white">
  <img alt="Android Auto" src="https://img.shields.io/badge/Android%20Auto-supported-4285f4">
  <img alt="Alfa Romeo Giulia" src="https://img.shields.io/badge/Alfa%20Romeo-Giulia-9b1b30">
</p>

**Your Alfa Romeo Giulia, controlled from your phone and from Android Auto.**

A project by **LDM**: I conceived, designed and built it from scratch on my own Giulia.

<p align="center">
  <img src="docs/img/panoramica-en.webp" width="100%" alt="Ludem Alfa Can at a glance: Android Auto, pedal, ambient lights, health and alerts, control unit faults, Multiecuscan, board firmware, track and comfort">
</p>
<p align="center"><em>What it does, at a glance (screenshots taken in demo mode: the values are simulated).</em></p>

The Giulia can do much more than it lets you use: inside its control units there are a dyno (roller test bench)
mode, stability and traction control, all-wheel drive, the windows, the mirrors and dozens of engine parameters.

**Ludem Alfa Can** brings them all to a purpose-built Android app, on your phone and on the car's screen through
Android Auto. To get there, I built a complete system:

- the **Ludem Alfa Can app**, with the Android Auto dashboard, car health, diagnostics and every feature;
- the **Ludem Link**, an ESP32 with an SN65HVD230 CAN module that bridges the app (PIN-protected Bluetooth), the
  car's boards and two accessories made to work with the system: the **Pedal Sprint UV** pedal module and the
  **ZNOOZ Symphony** ambient lights;
- the **protocol** that ties app, Ludem Link and boards together;
- **new firmware for the main board (C1)**: no more menu on the instrument cluster, everything driven by the app, with
  reading and clearing control unit faults, Multiecuscan over USB on all three lines and deep sleep on the
  permanent 12 V;
- the **hardware**: three CAN boards and the ESP32 on the OBD port, with wiring diagrams and a guide to build it.

The firmware of the three boards starts from the **BACCAble** project (see [Based on and thanks](#based-on-and-thanks)).

> The app's interface is in Italian. In this page, screen names and menu paths are given in Italian, as they appear
> in the app, with their English meaning in parentheses the first time.

### A day with Ludem Alfa Can

- **Unlock the car**: the phone connects to the Ludem Link on its own, the accelerator unlocks and the ambient lights
  take on the colour of the DNA mode.
- **Start up and drive off**: Android Auto shows a dashboard that changes with the DNA selector. In Natural: range,
  engine and DPF; in Dynamic: torque, power and boost; in Race: revs, gear and peak values. Oil pressure is always in
  view.
- **Turn the DNA selector**: the dashboard, the light colour and, if you want, the accelerator response all change
  together; the response can be tuned for each position.
- **On the track**, with the car standing still: a quick button sets up RACE or LAUNCH, and the launch screen follows
  the torque until release and times your 0-100 km/h.
- **While you drive** the app keeps an eye on the car: diesel particulate filter regenerations, oil, battery,
  control unit faults. If something gets worse, it tells you with a notification.
- **Park and switch off**: the accelerator locks. Only your phone, or your personal code entered on the cruise
  control buttons, unlocks it.

### Highlights

| | |
|---|---|
| **Android Auto** | a dashboard for each DNA mode, quick buttons, launch with timer, live parameters |
| **Pedal** | accelerator response for each DNA selector position, lock with the ignition off |
| **Ambient lights** | one colour for each DNA mode, with a preview on a photo of the cabin |
| **Car health** | maintenance log, due dates, oil, DPF and battery history, end-of-trip analysis |
| **Diagnostics** | [control unit faults](docs/funzioni/diagnosi.md) (in Italian) on the main line in about 15 seconds, with description and status; clearing with a verification re-read, from Android Auto too; [Multiecuscan](docs/funzioni/multiecuscan.md) (in Italian) on the PC through the C1 board's USB, reaching the control units on all three lines |
| **Comfort** | Start&Stop off, windows from the remote key, mirror tilt in reverse, ACC with the cruise buttons |
| **Workshop** | [C1, C2 and BH firmware updated from the phone](docs/funzioni/firmware-schede.md) (in Italian) with an OTG cable, no PC needed; step-by-step guided Multiecuscan; event log, data export |

### A car that keeps an eye on itself

Ludem Alfa Can's notifications are not just warning lights: behind them there is **active monitoring** that works
while you drive and at the end of each trip. It compares the readings with the normal values of **your** car and
only tells you when something is new or getting worse.

- **While you drive, in real time.** The app watches the values it reads and sends a notification when one stays out
  of spec: coolant above 110 °C, gearbox above 120 °C, exhaust gas above 830 °C, DPF clogging, battery, AdBlue, oil
  level and quality. Each threshold has a waiting time (5 to 30 seconds) so that a single spike does not trigger it.
- **Oil pressure, always watched.** It is read even if you did not pick it among your parameters, with a filter
  against false alarms. And the app **learns your car's idle oil pressure** with hot oil, temperature band by band:
  if over time it drops by 0.4 bar or more from your own reference, it warns you before it becomes a failure.
- **Diesel particulate filter regenerations.** The notification appears as soon as the car starts regenerating,
  shows progress and duration, and warns you if you switch the engine off halfway through (best avoided).
- **At the end of the trip, the analysis.** With the engine off, the app cross-checks the maintenance log with the
  history it records on its own, looking for signs you would not notice: oil level rising (possible diesel in the
  oil), oil consumption, falling oil quality, idle pressure dropping over time, regenerations more and more frequent,
  close together or interrupted, weak battery at start-up, control unit faults that come back after clearing,
  maintenance deadlines.
- **No noise.** Something already reported does not come back until it gets worse, and health notifications never
  arrive while driving. Alerts also appear on the home screen and in Android Auto.

All thresholds and cases (in Italian): [Notifiche](docs/funzioni/notifiche.md) (Notifications) ·
[Salute dell'auto](docs/funzioni/salute.md) (Car health)

**On the car's screen.** In Android Auto the current problem appears next to the mode name, always in view:
filter regeneration with its progress, Dyno on outside RACE (ESC, TC and ABS off), launch armed, low oil pressure
("OLIO BASSO · FERMATI", flashing). The app's notifications also arrive as Android Auto pop-up alerts, and the Menu
has the Avvisi (Alerts) list.

| DPF regeneration | Dyno on | Launch armed |
|---|---|---|
| ![DPF regeneration in progress](docs/img/aa-dpf.webp) | ![Dyno on outside RACE](docs/img/aa-dyno.webp) | ![Launch armed](docs/img/aa-launch-armato.webp) |

**On the phone.** Alerts at the top of the home screen, car health with what needs checking and where it comes
from, notifications with the regeneration progress.

<p align="center">
  <img src="docs/img/home-avvisi.webp" width="24%" alt="Home with alerts: faults present, health to check, low tyre">
  <img src="docs/img/salute-avvisi.webp" width="24%" alt="Car health: close regenerations, recurring faults">
  <img src="docs/img/aa-riquadro-dpf.webp" width="28%" alt="Android Auto widget with the DPF regeneration">
</p>
<p align="center"><img src="docs/img/notifiche.webp" width="45%" alt="Notifications: DPF regeneration in progress"></p>
<p align="center"><em>Situations recreated in demo mode.</em></p>

Here you find the app and the ready-made firmware for the three boards and for the Ludem Link, the wiring diagrams
and a step-by-step build guide. The source code is not published: the files to install are on the
[Releases](https://github.com/ludem-ldm/ludem-alfa-can/releases/latest) page.

> **Requirements**
> - Alfa Romeo Giulia (tested only on the 2.2 diesel).
> - Android 12 or newer phone; Android Auto is optional.
> - Ability to solder and use a PC (flashing firmware, using adb).

## Download

The [**Releases**](https://github.com/ludem-ldm/ludem-alfa-can/releases/latest) page has ready-made files:

| File | What it is | How to install it |
|---|---|---|
| `ludem-alfa-can-<version>.apk` | the app for phone and Android Auto | [guide 5.4](docs/guida/05-app.md#54-android-auto-far-comparire-lapp-in-auto) (in Italian): from the PC with adb, so it also shows up in the car |
| `ludem-alfa-can-C1/C2/BH-<version>.elf` | firmware for the three boards | [guide 3.4](docs/guida/03-firmware-schede.md#34-flash-dal-telefono-consigliato): from the app, with an OTG cable |
| `ludem-alfa-can-C1/C2/BH-<version>.bin` | the same, for dfu-util | [guide 3.5](docs/guida/03-firmware-schede.md#35-flash-dal-pc-con-dfu-util) |
| `ludem-link-<version>-completo.bin` / `-app.bin` | Ludem Link (ESP32) firmware: first installation / updates | [guide 4.3](docs/guida/04-ludem-link.md#43-caricare-il-firmware) |

`sideload_aa.sh` installs the APK from a PC (Linux and macOS) so that it shows up in Android Auto
([guide 5.4](docs/guida/05-app.md#54-android-auto-far-comparire-lapp-in-auto)). `SHA256SUMS` contains the file
checksums so you can verify them.

## Android Auto

A single dashboard that changes colours and values with the DNA selector, drawn full screen and usable with the
rotary knob. At the top the Menu and the quick buttons, at the bottom their status and the pedal map.

| Natural | Advanced Efficiency |
|---|---|
| ![Natural](docs/img/aa-natural.webp) | ![Advanced Efficiency](docs/img/aa-advanced.webp) |
| consumption, average, range · engine, DPF, oil | consumption, average, trip km · DPF, battery, engine |
| **Dynamic** | **Race** |
| ![Dynamic](docs/img/aa-dynamic.webp) | ![Race](docs/img/aa-race.webp) |
| torque, power, boost · speed, engine, oil | revs and gear, torque and power with peak values · boost, gearbox, oil |

| Launch | Parametri (Parameters) | Pneumatici (Tyres) |
|---|---|---|
| ![Launch](docs/img/aa-launch.webp) | ![Parameters](docs/img/aa-parametri.webp) | ![Tyres](docs/img/aa-pneumatici.webp) |
| front brakes held, release at the chosen torque, 0-100 km/h timer | the 8 parameters chosen on the phone | **Tyres (in development)**: tyre pressure and temperature |

It is also available in the Android Auto home screen widget and when the car is not connected:

<p align="center">
  <img src="docs/img/aa-riquadro.webp" width="38%" alt="Widget on the Android Auto home screen">
  <img src="docs/img/aa-offline.webp" width="58%" alt="No data from the car">
</p>

*Screenshots taken in demo mode: the values are simulated.*

**To make it show up in the car** the app has to be installed from a PC with adb, because it does not come from the
Play Store: there are 6 steps, explained in [guide 5.4](docs/guida/05-app.md#54-android-auto-far-comparire-lapp-in-auto)
(Windows, macOS and Linux).

Everything about Android Auto: [docs/funzioni/android-auto.md](docs/funzioni/android-auto.md) ·
quick buttons and quick functions (RACE, LAUNCH): [docs/funzioni/tasti-rapidi.md](docs/funzioni/tasti-rapidi.md)

## On the phone

<p align="center">
  <img src="docs/img/home.webp" width="19%" alt="Home">
  <img src="docs/img/funzioni.webp" width="19%" alt="Functions">
  <img src="docs/img/pedale.webp" width="19%" alt="Pedal">
  <img src="docs/img/luci.webp" width="19%" alt="Ambient lights">
  <img src="docs/img/parametri.webp" width="19%" alt="Parameters">
</p>
<p align="center">
  <img src="docs/img/salute.webp" width="19%" alt="Car health">
  <img src="docs/img/errori.webp" width="19%" alt="Control unit faults">
  <img src="docs/img/pneumatici.webp" width="19%" alt="Tyres">
  <img src="docs/img/tasti-rapidi.webp" width="19%" alt="Quick buttons">
  <img src="docs/img/officina.webp" width="19%" alt="Multiecuscan">
</p>
<p align="center"><em>Screenshots taken in demo mode: the values are simulated.</em></p>

- **Auto (Car)**: connection status, DNA mode, battery, odometer km from the cluster, health, quick controls for the
  pedal and the lights, warnings.
- **Pedale (Pedal)**: designed around the **Pedal Sprint UV** pedal module, made to talk to Ludem Alfa Can.
  Accelerator response for each DNA selector position. With the ignition off and the car stationary the accelerator
  locks; your phone, or your **personal code** entered on the cruise control buttons, unlocks it. The accelerator
  lock is a deterrent, not an anti-theft system (see [Status and limitations](#status-and-limitations)).
- **Luci ambiente (Ambient lights)**: colour for each DNA mode and brightness, with a preview on a photo of the cabin.
- **Guida, Pista, Comfort (Driving, Track, Comfort)**: ACC with the cruise buttons, stop-and-go in traffic queues,
  HAS with the LANE button, regeneration warning on the cluster, Race screen, launch torque, gear shift indicator,
  no Start&Stop, windows from the remote key, mirror tilt in reverse, seat belt chime, stop to the flashing km on
  the cluster.
- **Salute dell'auto (Car health)**: maintenance log, due dates, automatically recorded history (oil, DPF, battery,
  faults) and end-of-trip analysis.
- **Errori centraline (Control unit faults)**: scanning, reading and clearing faults on the control units of the main line (C1).
- **Parametri (Parameters)**: up to 8 live engine values, with colour-coded thresholds.
- **Officina (Workshop)**: Multiecuscan through the C1 board's USB, board firmware updates with an OTG cable, event
  log.
- **Dati dell'app (App data)** (under Sistema, i.e. System): export and import of the log, history and preferences.
- **Notifiche (Notifications)**: DPF regeneration with progress, oil out of spec, tyres, maintenance and health,
  on Android Auto too. <img src="docs/img/notifiche.webp" width="300" alt="Notifications" align="right">

All the features, page by page: [docs/funzioni](docs/funzioni/README.md) ·
[phone](docs/funzioni/telefono.md) · [notifications](docs/funzioni/notifiche.md) ·
[settings and commands](docs/funzioni/impostazioni.md) · [health](docs/funzioni/salute.md) ·
[pedal and lights](docs/funzioni/pedale-e-luci.md)

<br clear="right">

## Your workshop on the phone

Three workshop jobs, with no extra interface to buy.

### Multiecuscan through the C1 board

One tap in the app and the C1 board becomes an **ELM327 interface** on its USB-C port: plug in your laptop and open
Multiecuscan for in-depth diagnostics, component tests and configuration work such as the proxi alignment. The C1
forwards requests to C2 and BH by itself, so you reach the control units on **all three lines** with no extra
cables. A 6-step guided procedure (**Officina → Multiecuscan**, i.e. Workshop → Multiecuscan) checks that the car is
stationary with the engine off, waits for the PC and puts everything back at the end.

<p align="center">
  <img src="docs/img/mes-pc.webp" width="30%" alt="Multiecuscan: connect the PC to the C1 board">
  <img src="docs/img/mes-attiva.webp" width="30%" alt="Multiecuscan: session active">
</p>

Everything about it: [Multiecuscan dalla scheda C1](docs/funzioni/multiecuscan.md) (in Italian).

### Control unit faults

In about 15 seconds **Errori centraline** (Control unit faults) finds the control units on the main line (C1) and reads their faults:
code, description in Italian and status (**Presente**, present; **Memorizzato**, stored; **In verifica**, pending).
Clear one control unit or all of them with the car stationary, and the app re-reads straight away: if a fault comes
back, the problem is still there. On Android Auto you see the control units with faults and get the **Cancella
errori** (Clear faults) command; faults that keep coming back end up in the car health history.

<p align="center">
  <img src="docs/img/errori.webp" width="30%" alt="List of control units">
  <img src="docs/img/diag-ecu.webp" width="30%" alt="Faults of one control unit">
</p>

Everything about it: [Errori delle centraline](docs/funzioni/diagnosi.md) (in Italian).

### Board firmware

Update **C1, C2 and BH** from the phone with an OTG cable, no PC needed: in **Officina → Firmware schede** (Workshop →
Board firmware) pick the `.elf` file from Releases, hold BOOT while you plug the board in and tap **Scrivi il
firmware** (Write the firmware). The app checks the file before writing, also **by its content** (firmware for
another board is rejected even if renamed), erases only the program area, **reads everything back to verify** and
restarts the board. Settings and statistics are kept.

<p align="center">
  <img src="docs/img/firmware-file.webp" width="30%" alt="File chosen and checked">
  <img src="docs/img/firmware-dfu.webp" width="30%" alt="Board in DFU mode">
</p>

Everything about it: [Firmware delle schede dal telefono](docs/funzioni/firmware-schede.md) (in Italian).

## The hardware

![Block diagram](docs/img/schema-sistema.svg)

- **3 FYSETC UCAN boards** (STM32F072), one per CAN bus: C1 (engine), C2 (ESC/TC, Dyno), BH (cluster, mirrors).
- **1 ESP32** (NodeMCU ESP-32S), the Ludem Link: bridge between the app and the boards, it controls the ZNOOZ
  Symphony lights and the pedal module over Bluetooth.
- **1 SN65HVD230 CAN module** (3.3 V transceiver, also sold as "VP230") connected to the ESP32 on GPIO16/GPIO17:
  it listens to the C1 bus to read the DNA mode. Its 120 Ω resistor must be removed.
- Everything is powered from the permanent 12 V of the OBD port, with deep sleep when the car is off.

Wiring diagram, pin by pin: [docs/guida/02-collegamenti.md](docs/guida/02-collegamenti.md)

## Building it: the guide

The guide is in Italian.

1. [Hardware: what to buy](docs/guida/01-hardware.md)
2. [Wiring](docs/guida/02-collegamenti.md): full diagram, assembly, multimeter checks
3. [Firmware for the C1, C2 and BH boards](docs/guida/03-firmware-schede.md)
4. [Ludem Link (ESP32)](docs/guida/04-ludem-link.md)
5. [Ludem Alfa Can app](docs/guida/05-app.md): installation, pairing, Android Auto
6. [First start in the car](docs/guida/06-primo-avvio.md)

## Status and limitations

- **Tyres**: reading the tyre pressures is still in development. The screens (phone and Android Auto) are ready,
  but the C1 board firmware does not read the pressures yet: for now they show "nessun dato" (no data).
- **Consumption and trip average** in Android Auto stay at "—" with the real car: reading fuel consumption from the
  engine control unit is not reliable yet. In the demo the values are there.
- **Tested only on a Giulia 2.2 diesel.** Thresholds, parameters and commands are calibrated for this car.
- **Accelerator lock**: it is a deterrent, not an anti-theft system. The pedal module does not require secure
  pairing, so anyone who knows the system can unlock it with the module's official app. Use it together with a real
  anti-theft system. Details: [Pedale e luci (Pedal and lights)](docs/funzioni/pedale-e-luci.md#blocco-dellacceleratore).
- **Single PCB**: a board that combines everything is being designed and is not available. For now the system is
  built with the boards described in the [guide](docs/guida/01-hardware.md).

## Bug reports and contributions

Problems, questions and suggestions: use the [repository Issues](https://github.com/ludem-ldm/ludem-alfa-can/issues).
For security issues see [`SECURITY.md`](SECURITY.md).
Questions and ideas are welcome in **Discussions**. How to help: [`CONTRIBUTING.md`](CONTRIBUTING.md) (issues in English or Italian). What changes in each version: [`CHANGELOG.md`](CHANGELOG.md).

## Licence

Copyright (C) 2026 LDM. All rights reserved.

| Part | Licence |
|---|---|
| app, Ludem Link firmware, guide and images | free for personal, non-commercial use: see [`LICENSE.md`](LICENSE.md) |
| C1, C2, BH board firmware | derived from BACCAble: BACCAble licence, **commercial use prohibited** |

The licence texts of BACCAble and the other components used: [`LICENZE-TERZE-PARTI.md`](LICENZE-TERZE-PARTI.md).

## Author

I conceived and developed Ludem Alfa Can myself (**LDM**, [ludem-ldm](https://github.com/ludem-ldm)). I built:

- the Android and Android Auto app, written from scratch in Kotlin;
- the Ludem Link firmware (ESP32) and the integration of the Pedal Sprint UV pedal module and the ZNOOZ Symphony
  lights;
- the protocol between app, Ludem Link and boards;
- the new C1 board firmware and the changes to C2 and BH: link to the app in place of the cluster menu, reading
  and clearing faults, Multiecuscan mode, deep sleep on the permanent 12 V, steering-wheel unlock code, fuel and
  odometer readings from the cluster;
- the hardware build, the diagrams, the Giulia CAN map and the guide.

## Based on and thanks

- The board firmware is derived from [BACCAble](https://github.com/gaucho1978/BACCAble) (starting version 3.2.4) by
  Gaucholivido – Tr3ma; Telegram channel: [t.me/baccable](https://t.me/baccable). The original credits and
  disclaimer are in its repository. The BACCAble licence
  **prohibits commercial use**.
- The SLCAN (USB-CAN) part of the board firmware comes from [canable-fw](https://github.com/normaldotcom/canable-fw),
  itself derived from CANtact.
- The Ludem Link uses the [NimBLE-Arduino](https://github.com/h2zero/NimBLE-Arduino) library for Bluetooth.

Alfa Romeo, Giulia, Android Auto, MultiECUScan, Pedal Sprint and ZNOOZ are trademarks of their respective owners.
Independent project, not affiliated.

## Disclaimer

This project changes the behaviour of the car's control units through the CAN bus. Commands such as Dyno, ESC/TC,
front brake and launch disable safety systems: they are intended for track use. It is provided without any
warranty: you use it at your own risk and under your own responsibility, in compliance with the traffic laws and
regulations in force.

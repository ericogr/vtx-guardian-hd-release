# VTX Guardian HD

VTX Guardian HD is a small module that sits in line between a flight controller running stock **INAV** or **Betaflight** and a digital HD VTX. It **switches the VTX supply on when the aircraft arms and off 5 s after it disarms**, and a button switches it on and off by hand. The UART passes straight through, so the OSD keeps working.

> [!IMPORTANT]
> **The board revision decides which flight controller works:** INAV with revision **0.3.0 or newer**, Betaflight with revision **0.5.0 or newer**. See [Before you buy or connect](#before-you-buy-or-connect).

<p align="center">
  <img src="images/module.png" alt="VTX Guardian HD: the IN connector for the flight controller, the OUT connector for the VTX, the button and the status LED" width="100%">
</p>

*Illustration only: it does not represent the real board. Boards of revisions 0.1.0 and 0.2.0 are larger (30 × 20 mm). The revision is printed on the bottom of the board.*

This repository holds the user guide and the downloads: the module's firmware and the two programs that configure and update it.

| I want to... | Go to |
| :--- | :--- |
| know whether my VTX and battery fit | [Before you buy or connect](#before-you-buy-or-connect) |
| wire the module | [Wiring](#wiring) |
| understand the LED and the button | [Using the module](#using-the-module) |
| install the configurator | [Install the programs](#install-the-programs) |
| connect it to the computer | [Connect to the computer](#connect-to-the-computer) |
| change how it behaves | [Configure](#configure) |
| install new firmware | [Update the firmware](#update-the-firmware) |
| solve a problem | [Troubleshooting](#troubleshooting) |

## Before you buy or connect

> [!WARNING]
> **The module has no BEC (voltage regulator) for the VTX: it only passes its input supply, the battery voltage, on to the VTX.** Check the voltage your VTX accepts in its manufacturer's guide. A higher voltage **destroys** the VTX.

| Rule | Limit |
| :--- | :--- |
| Battery | 2S to 6S. High-voltage (HV) packs: see below, **6S HV is not recommended** |
| VTX input range | Must cover your battery, from full to empty. See the VTX manufacturer's guide |
| Wires | Four are used: battery, ground, UART TX, UART RX. Pins 5 and 6 pass straight through (low-current signals only, never a supply); the module does not read them, **SBUS included** |
| Capacitor on the battery | **Required**, see [Wiring](#wiring) |
| Flight controller | INAV or Betaflight, according to the board revision (below). ArduPilot is not supported |

**Flight controller and board revision.** The revision is printed on the bottom of the board.

| Flight controller | Board revision |
| :--- | :--- |
| INAV | 0.3.0 or newer |
| Betaflight | **0.5.0 or newer.** Boards up to 0.4.0 do not work with Betaflight |

**HV packs** charge to 4.35 V a cell or more:

- **6S HV is not recommended:** fully charged, it is above the voltage the module is designed for.
- Your VTX must accept the voltage of the fully charged pack.
- Set [`cells`](#settings) to your cell count, so that the low-battery warning is right.

With a **DJI** unit: confirm every pin of its harness in the manufacturer's documentation (battery voltage on its UART destroys it) The module does not read SBUS: on a harness with a sixth wire, SBUS and its ground go through pins 5 and 6 of the module, straight from the VTX to the flight controller. The module cuts the power after the disarm: confirm in that documentation how the unit saves a recording, and set `disarm-delay` long enough for it.

## Wiring

### The capacitor is required

> [!IMPORTANT]
> **Always fit a low-ESR electrolytic capacitor (470 µF, 50 V) across the battery pads of the ESC.** It protects the module against voltage spikes: **never connect the battery without it.**

- **Polarity:** the long lead (+) goes to battery plus, the striped side (−) to battery minus. A reversed capacitor bursts.
- **Short leads**, soldered right at the pads, and the body held with glue or heat-shrink.

### Diagram

<p align="center">
  <img src="images/wiring.svg" alt="Wiring diagram: the required capacitor on the ESC battery pads; flight controller VBAT, GND, TX and RX to IN pins 1 to 4; OUT to the VTX with a straight cable" width="100%">
</p>

Take the module's battery wire **from the flight controller**, as in the diagram. Disconnect the battery while you wire, and keep the **propellers off** while you test.

### Flight controller to IN

**Count by pin number.**

| IN pin | Printed | Connect to the flight controller |
| :---: | :--- | :--- |
| 1 | VBAT | A **battery voltage** pad (not 5 V) |
| 2 | GND | GND |
| 3 | RX | **TX** of a free UART |
| 4 | TX | **RX** of the same UART |
| 5, 6 | | Optional. Passed straight to OUT pins 5 and 6, which are not used by the module |

**Both serial wires are required.** The module asks the flight controller whether it is armed (pin 4) and reads the answer (pin 3). The programs on your computer reach the module through the same two wires.

### OUT to the VTX

| OUT pin | Printed | Goes to the VTX |
| :---: | :--- | :--- |
| 1 | VBAT | Power input (switched by the module) |
| 2 | GND | GND |
| 3 | TX | **RX** of the VTX |
| 4 | RX | **TX** of the VTX |
| 5, 6 | | Optional. Passed straight to IN pins 5 and 6 |

Both connectors are JST-SH 1.0 mm, 4 or 6 pins, and a straight cable is used. The JST-GH plug that some VTX harnesses use (1.25 mm, wider) does not fit: use an adapter cable or the wire pads. Cable colours and pin orders differ between makers: **confirm the pin order of your VTX in the manufacturer's documentation and check every wire with a multimeter before you connect the battery.** Swapping battery and ground damages the electronics.

### Wire pads

On the bottom of the board each connector has four wire pads, wired to pins 1 to 4 (pins 5 and 6 have none), if you prefer to solder. Use the connector **or** the pads, never both, and fix the wires with glue or heat-shrink.

<p align="center">
  <img src="images/module-bottom.png" alt="Bottom of the board, revision 0.4.0: the wire pads of IN and OUT with their names" width="70%">
</p>

*Bottom of revision 0.4.0. On revisions 0.1.0 and 0.2.0 the pads are holes and look different. Do not solder to the two round `PROG` pads.*

### Set up the flight controller

On the **Ports** tab, for the UART wired to the module:

| Firmware | Enable | Speed |
| :--- | :--- | :--- |
| INAV | **MSP-OSD** | MSP baud 115200 |
| Betaflight (board 0.5.0 or newer) | **MSP** and **VTX (MSP + DisplayPort)** | 115200 |

Set up the HD OSD as you would for your VTX without the module.

## Using the module

At power-up the VTX is **off**.

- **Arm:** the VTX switches on.
- **Disarm:** it switches off 5 s later. Arming again within those 5 s keeps it on.
- **Flight controller silent** (rebooting, for example): the module keeps the VTX as it is.
- **VTX that does not talk:** if a VTX switched on by the arming says nothing to the flight controller for 30 s, the module checks the arming itself and switches it off if the aircraft is disarmed.

### Button

**Hold it for 2 s to switch the VTX on or off.** The LED blinks fast while you hold; **let go when the blinking stops and the LED stays steady** (lit: VTX on, dark: off). A shorter touch does nothing.

Switching on by hand with the aircraft disarmed keeps the VTX on until you arm (then it follows the arming) or hold again. Switching off while armed keeps it off until the next arming.

A third change within 10 s is refused and **locks the button for 30 s** (no blinking when you hold). Arming and disarming keep working.

### LED

The LED is lit while the VTX has power. It only says how things are; the details are in the [event history](#event-history).

| LED | Meaning |
| :--- | :--- |
| Dark, 1 flash every 2 s | VTX off and the flight controller answers: waiting for the arming (or switched off by the button until the next arming) |
| Dark, 2 flashes every 2 s | VTX off and nothing heard from the flight controller (check the [wiring](#wiring) and the [UART setup](#set-up-the-flight-controller)) |
| Lit, steady | VTX on, as it should be: armed, about to switch off after a disarm, switched on by the button, or still starting up |
| Lit, blinking once a second | VTX on and worth a look: the flight controller has gone quiet (the VTX is kept on), or the VTX has not talked to the flight controller for 30 s |

While a program holds the flight controller in serial passthrough the module hears nothing from it, so it shows the 2 flashes.

**Low battery:** if the pack is low when you plug it in (3.50 V a cell or less), the LED blinks 4 times a second for 5 s. The pack is judged only then; in flight, watch the battery on your OSD.

### Event history

The module remembers the last 16 things it saw or did, each with the time since it started: when the VTX switched on and off and why (the arming, the button, the power-up setting, the end of the disarm delay), when the flight controller was first heard, answered with its status, went quiet and came back, whether the VTX talked to the flight controller after a switch-on and how many seconds it took (or did not in time), button presses it refused, and a low battery at power-up. The same thing twice in a row counts once more instead of making a new line.

Read it with `vtx-guardian-hd-cli log` or the **Events** card of the configurator, after the flight, with the VTX off: the module answers only then. The history lives in the module's memory and starts over when the module is powered up or restarted by a program (a change of settings, an update).

## Install the programs

There are two programs. They do the same things through the module's serial wires, **no programmer needed**. Install the one you prefer.

- **The configurator** (`vtx-guardian-hd-gui`): a window.
- **The command line** (`vtx-guardian-hd-cli`).

> [!NOTE]
> Download the newest release. **Configurator 0.1.0 and command line 0.2.0 are older than firmware 0.1.x:** the configurator cannot change its settings, the command line cannot export or import them and shows the button hold time under an old name (`off-presses`), and neither supports Betaflight.

1. Open [**Releases**](https://github.com/ericogr/vtx-guardian-hd-release/releases) and pick the newest `gui-v...` (configurator) or `cli-v...` (command line).
2. Download the file for your computer, and `SHA256SUMS`:

   | Computer | Configurator | Command line |
   | :--- | :--- | :--- |
   | Windows, Intel or AMD | `vtx-guardian-hd-gui-windows-x86_64.exe` | `vtx-guardian-hd-cli-windows-x86_64.exe` |
   | Windows on ARM | `vtx-guardian-hd-gui-windows-aarch64.exe` | `vtx-guardian-hd-cli-windows-aarch64.exe` |
   | macOS, Apple silicon | `vtx-guardian-hd-gui-macos-aarch64` | `vtx-guardian-hd-cli-macos-aarch64` |
   | macOS, Intel | `vtx-guardian-hd-gui-macos-x86_64` | `vtx-guardian-hd-cli-macos-x86_64` |
   | Linux, Intel or AMD | `vtx-guardian-hd-gui-linux-x86_64` | `vtx-guardian-hd-cli-linux-x86_64` |
   | Linux, ARM 64-bit | `vtx-guardian-hd-gui-linux-aarch64` | `vtx-guardian-hd-cli-linux-aarch64` |

3. There is nothing to install: the file is the program. It is **not code-signed**: if your system asks you to confirm before it runs, confirm.

**Windows:** run the `.exe`. The command line runs from a terminal.

**macOS:** in a terminal, in the folder of the download (use your file name):

```bash
chmod +x vtx-guardian-hd-gui-macos-aarch64
xattr -d com.apple.quarantine vtx-guardian-hd-gui-macos-aarch64
./vtx-guardian-hd-gui-macos-aarch64
```

**Linux:** check the download, make it executable and run it:

```bash
sha256sum -c SHA256SUMS --ignore-missing
chmod +x vtx-guardian-hd-gui-linux-x86_64
./vtx-guardian-hd-gui-linux-x86_64
```

If the program cannot open the serial port, give your user access to serial ports and log in again (Debian and Ubuntu: `sudo usermod -a -G dialout $USER`; Arch: the group is `uucp`). The configurator needs X11 or Wayland and glibc 2.35 or newer; it needs no graphics card.

The examples below call the command line `vtx-guardian-hd-cli`: rename your file, or use its full name.

## Connect to the computer

Before either way:

1. **Propellers off.**
2. **Close INAV Configurator or Betaflight Configurator** and anything else using the serial port.
3. **Plug the battery in:** USB alone does not power the module.
4. **VTX off** (hold the button if it is on). With the VTX on, the module ignores the computer.

### Through the flight controller (recommended)

Plug the flight controller into USB. Nothing else changes in the wiring. The program finds the UART of the module, checks that the aircraft is **not armed** and puts the flight controller in serial passthrough. At the end it takes it out, which **restarts the flight controller**: its USB port goes away for a few seconds. If it comes back under another name, choose the new one.

### Directly, with a USB-serial adapter

Use an adapter with **3.3 V logic**. Power the module from the battery on IN pins 1 and 2: in the aircraft, as in the [diagram](#diagram), or on the bench with a 2S or 3S battery. Disconnect the flight controller from pins 3 and 4.

| Adapter | IN pin |
| :--- | :---: |
| TX | 3 |
| RX | 4 |
| GND | 2 (together with battery minus) |
| 5 V or 3.3 V supply | **not connected** |

## Configure

Only the module's behaviour changes; the firmware stays.

### With the configurator

1. Choose the serial port and press **Connect**. Leave *INAV UART* empty unless the program asks you to choose a UART.
2. The **Module** tab shows what the module is: versions, hardware, battery and what it is doing. Its **Events** card reads the [event history](#event-history).
3. On the **Settings** tab, type a value or choose a word, then press **Apply**. Nothing is written before that. **Reset all** goes back to the defaults. The same tab calibrates the battery reading and saves or loads a settings file.
4. Press **Disconnect** when you are done.

### With the command line

```bash
vtx-guardian-hd-cli ports                               # the serial ports of the computer
vtx-guardian-hd-cli info                                # what the module is
vtx-guardian-hd-cli log                                 # what the module has done: the event history, oldest first
vtx-guardian-hd-cli config list                         # every setting, its value and what it takes
vtx-guardian-hd-cli config get disarm-delay
vtx-guardian-hd-cli config set disarm-delay=10 cells=4  # change one or several
vtx-guardian-hd-cli config reset disarm-delay           # back to the default (or --all)
vtx-guardian-hd-cli config calibrate --voltage 16.8     # what your multimeter reads on the battery
vtx-guardian-hd-cli config export my-module.cfg         # save the settings (--force overwrites)
vtx-guardian-hd-cli config import my-module.cfg         # load them (--dry-run only shows the changes)
vtx-guardian-hd-cli config restart                      # newer than 0.2.0: run changes written with --no-restart
```

| Option | Does |
| :--- | :--- |
| `--port <PORT>` | The serial port of the flight controller or of the adapter. Needed when there are several |
| `--uart <N>` | The flight controller UART wired to the module. Needed when several have the VTX function |
| `--no-restart` | Newer than 0.2.0. On `set`, `reset`, `import` and `calibrate`: write without restarting the module |
| `--keep-passthrough` | Leave the flight controller in passthrough at the end (until you power cycle it) |
| `-v`, `--verbose` | Show each step |

`--help` on any command lists the same.

`info` shows the firmware and bootloader versions, the chip's unique number, your hardware, why the module last restarted and how long ago, whether a change of settings is waiting, the battery voltage and cell count, the module's own 3.3 V supply, and what the module is doing (its state, with what the LED shows for it). It changes nothing.

`calibrate` needs the module powered by the battery you measure, with the multimeter on its leads.

After a change the program restarts the module so that it runs the new values. If it says they apply at the next power-up, unplug the battery and plug it in again. A settings file may name only some of the settings; `import` checks the whole file first and writes nothing if anything is wrong. The file holds `battery-cal`, the calibration of **that** module: delete the line before you load the file into another one.

### Settings

| Setting | Default | Takes | Does |
| :--- | :--- | :--- | :--- |
| `disarm-delay` | 5 s | 0 to 3600 s, or `never` | Time the VTX stays on after the disarm |
| `on-delay` | 0 s | 0 to 60 s | Time from the arming to the VTX switching on |
| `auto-switch` | `on` | `off`, `on` | Switch with the arming. Off: only the button switches |
| `power-up-on` | `off` | `off`, `on` | Switch the VTX on at power-up (needs `button` on). Hold the button before you update or configure |
| `vtx-check` | 30 s | 10 to 120 s, or `off` | Time the VTX has to talk to the flight controller |
| `soft-start` | `on` | `off`, `on` | Ease the VTX supply in. Leave it on. Only with firmware newer than 0.1.1 |
| `button` | `on` | `off`, `on` | The manual button |
| `button-hold` | 2000 ms | 100 to 5000 ms | How long to hold the button |
| `led-code` | `on` | `off`, `on` | The flashes and the blink of the LED |
| `low-pack-alarm` | `on` | `off`, `on` | The fast blink for a low pack at power-up |
| `cells` | `auto` | 2 to 6, or `auto` | Number of cells |
| `cell-low` | 3500 mV | 3000 to 4000 mV | Voltage per cell at or below which the pack is low |
| `cell-detect` | 4250 mV | 4000 to 4600 mV | Voltage per cell used to count the cells |
| `battery-cal` | 0 | -50 to 50 per mille | Correction of the voltage reading (use `calibrate`) |
| `status-request` | `auto` | `auto`, `v1`, `v2` | How the flight controller is asked. With Betaflight keep `auto` or `v1` |

`config list --advanced` shows the advanced settings.

## Update the firmware

The update **keeps your settings**. Prepare the module as in [Connect to the computer](#connect-to-the-computer), and do not unplug anything during the update.

**With the configurator:** connect, open the **Firmware** tab and install the latest firmware (it shows the installed version beside the published one), or choose a `.vgfw` file.

**With the command line:**

```bash
vtx-guardian-hd-cli update
```

It downloads the newest firmware of this repository (the computer needs the internet) and compares:

| The module has | `update` | `update --force` |
| :--- | :--- | :--- |
| an older firmware, or none running (an update that was cut short) | installs the published one | installs it |
| the same version | changes nothing | installs it again |
| a newer one | changes nothing | installs the published one |

**Without the internet, or for a given version:** download `firmware.zip` from a `firmware-v...` release, take out the `.vgfw` for your hardware and run:

```bash
vtx-guardian-hd-cli update vtx-guardian-hd-hw000.vgfw
```

`info` shows your hardware in its `hardware:` line, for example `0.x.x (hw000)`: use the file with that name.

If an update is cut short (battery unplugged, for example), the module waits for a new one: **just run the update again**. The released firmware is encrypted and installs only on modules that come from the project.

## Troubleshooting

| What you see | What to do |
| :--- | :--- |
| The LED never lights, not even the flashes every 2 s (and `led-code` is on) | Check the battery on IN pins 1 and 2 and the polarity. If both are right, contact your module supplier |
| The LED flashes twice with the VTX off, and arming does nothing | The module does not hear the flight controller. Check pins 3 and 4 (TX and RX crossed as in the table) and the [UART setup](#set-up-the-flight-controller). It is also what you see while a program holds the flight controller in passthrough |
| The LED blinks once a second with the VTX on | Switch the VTX off (hold the button) and read the [event history](#event-history): it says whether the flight controller went quiet or the VTX did not talk to it |
| The button does not blink the LED | Wait 30 s (it locks after quick changes) and check that the `button` setting is `on`. If it still does not blink, contact your module supplier |
| The LED blinks while you hold, then stops, and the VTX did not switch | You let go too early. Hold until the LED stays steady |
| The LED blinks 4 times a second for 5 s at power-up | The battery was low when you plugged it in. With an HV pack, set `cells` to your cell count |
| `cannot open <port>` | Close the configurator of the flight controller and other programs. On Linux, check the serial port permission |
| `nothing answers on this port` | Check the wires, the battery and that the VTX is off. If an earlier attempt left the flight controller in its CLI, power cycle it |
| `the flight controller is armed` | Disarm it and take the propellers off |
| `no UART of the flight controller has the ... function` | Enable it on the UART wired to the module, or give that UART with `--uart` |
| `UARTs [...] have the ... function` | Several UARTs have it: choose with `--uart` |
| `... not at 115200` | In INAV's Ports tab, set the MSP baud of that UART to 115200 |
| `... did not leave the serial passthrough` | Power cycle the flight controller |
| `only INAV and Betaflight are supported`, or `... does not answer as Betaflight does` | Another firmware: connect to the module directly, with a USB-serial adapter |
| `... is in serial passthrough but the module does not answer behind it` | Check that the VTX is off and that the UART is the one wired to the module (`--uart`) |
| `the module did not restart into the bootloader` | The VTX is on. Hold the button to switch it off and update again |
| `the module does not answer the settings requests` | Switch the VTX off, check the wires, or update the firmware |
| After a change, the module does not answer | With `power-up-on` the VTX comes on at the restart: hold the button to switch it off. Otherwise unplug the battery, plug it in and run `info` |
| `this firmware has no setting number ...` | The program is newer than the firmware: update the firmware |
| `the module refused the value of setting ...` | The value is out of range: `config list` shows what each setting takes |
| `the settings of the module are of layout ...` | The program and the firmware are of different ages: get the newest of both |
| `the module is in its bootloader and has no firmware to configure` | Run the update first |
| `the new firmware did not start` | Run the update again |
| `this is not a firmware file of the module (a .vgfw)` | Use the `.vgfw` from `firmware.zip` |
| `the release has no firmware for the hardware of this module` | Update with the file you have for your hardware |
| `the module refused to write the firmware` | Contact your module supplier. The module still takes an update |
| `... another hardware revision` | Use the file for your hardware |
| `the module does not take this file` | The file does not belong to this module (another key) |
| `GitHub refused the request ... (HTTP 403)` or `cannot get ...` | Check the internet connection (`HTTPS_PROXY` is honoured), wait a while, or download the file by hand |

## Downloads

| Release | Files |
| :--- | :--- |
| `gui-v<version>` | The configurator for each computer, and `SHA256SUMS` |
| `cli-v<version>` | The command line for each computer, and `SHA256SUMS` |
| `firmware-v<version>` | `firmware.zip`, with the update file `vtx-guardian-hd-<hardware>.vgfw` (today `hw000`, for hardware 0.x) |

## License

Copyright (c) 2026 EricoGR. All rights reserved: see [LICENSE](LICENSE). The licenses of the third-party components in the files of the releases are in [THIRD_PARTY.md](THIRD_PARTY.md).

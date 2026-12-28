# Altitude Alert

A warning when an aircraft is too low.

**English** · [Português](README.pt.md) · [Download](https://github.com/pmlgdfp/Altitude-Alert/releases/latest) · [Manual in PDF](manual/Altitude-Alert-Manual-EN.pdf)

![Downloads](https://img.shields.io/github/downloads/pmlgdfp/Altitude-Alert/total?label=downloads)

![Altitude Alert](images/altitude-alert.png)

## Install and use, in short

1. Download [`Altitude-Alert-Quick.exe`](https://github.com/pmlgdfp/Altitude-Alert/releases/latest/download/Altitude-Alert-Quick.exe), close EuroScope and double-click it. It installs everything by itself.
2. Open EuroScope.
3. There is nothing to switch on: the warning appears by itself when an IFR flight is too low.

There is also the normal installer, the `.zip` and the single files: see [Installation](#installation).

## Introduction

### What it is

**Altitude Alert** switches on the MSAW of TopSky. When an IFR flight is below the minimum altitude of the place where it is, or will be within one minute, **MSAW** appears in its label.

### What it is for

- Catch in time a descent that goes too low.
- Vector more safely near the hills.

### What you need

- EuroScope 3.2 (Windows) with the package of your vACC working.

## Installation

### What there is to download

Everything is on the project page, in [Releases](https://github.com/pmlgdfp/Altitude-Alert/releases/latest). Choose **one** of these files:

| File | What it is for |
|---|---|
| [`Altitude-Alert-Quick.exe`](https://github.com/pmlgdfp/Altitude-Alert/releases/latest/download/Altitude-Alert-Quick.exe) | Quick. Double-click it and it is done: it finds EuroScope, installs the tool and switches it on. Double-click it again to take it out. |
| [`Altitude-Alert-Setup.exe`](https://github.com/pmlgdfp/Altitude-Alert/releases/latest/download/Altitude-Alert-Setup.exe) | Normal. Installer where you choose the folder. |
| [`Altitude-Alert.zip`](https://github.com/pmlgdfp/Altitude-Alert/releases/latest/download/Altitude-Alert.zip) | Everything in a folder, with this manual and the licences. |
| [`TopSkySettingsLocal-lines.txt`](https://github.com/pmlgdfp/Altitude-Alert/releases/latest/download/TopSkySettingsLocal-lines.txt) | The lines that switch the warning on. |

### The quick way

1. Close EuroScope.
2. Double-click **Altitude-Alert-Quick.exe** and accept the permission request of Windows. If Windows says “Windows protected your PC”, click **More info** and then **Run anyway**: the program does not have a paid signature.
3. When it says **Done**, open EuroScope.

> [!TIP]
> To take it out, open **Altitude-Alert-Quick.exe** again and answer **Yes**. If the vACC sends a new package and the tool no longer appears, open it too: it switches the tool on again.

### The normal way and by hand

1. Close EuroScope.
2. Open **Altitude-Alert-Setup.exe** and choose the folder of the package of your vACC.
3. By hand: paste the lines of the file at the top of `TopSkySettingsLocal.txt`, in the TopSky folder.
4. Open EuroScope.

### Removing

Open **Altitude-Alert-Quick.exe** again and answer **Yes**: the warning is switched off again.

## On the radar

### The warning on the radar

![The warning on the radar](images/altitude-alert-numbered.png)

| No. | What it is |
|---|---|
| **1** | **MSAW**, in yellow, above the callsign. |
| **2** | The aircraft is at 2100 feet and descending. |
| **3** | Minimum altitude of this area on the map: 3000 feet. |

### When it warns

| What you see | Meaning |
|---|---|
| IFR flights | Below the minimum altitude, now or in the next 60 seconds. |
| VFR flights | No warning. |
| Visual approach | No warning after you clear it. |
| Flights that do not concern you | No warning. |

## Step by step

### When the warning appears

1. Give the pilot an altitude above the minimum at once.
2. **MSAW** goes away by itself when the aircraft climbs again.

### Switching it off for a while

1. In the TopSky bar, open **STS** > **Safety Nets Status**.
2. Change **MSAW** to **Off** and confirm at the bottom.

> [!NOTE]
> The altitudes come from the file `TopSkyMSAW.txt` of your vACC. The LPPC package already has it. Without that file there are no warnings.

## If something goes wrong

| Problem | What to do |
|---|---|
| It never warns. | Check that there is a `TopSkyMSAW.txt` in the TopSky folder and that the label of your vACC has the field **ALRT** or **MSAW**. |
| Windows does not let you open the file. | Right-click the file > **Properties** > tick **Unblock** > **OK**. |

If none of this helps, open an **Issue** on the project page (https://github.com/pmlgdfp/Altitude-Alert/issues).

## Source code

The lines are in [`src/Altitude-Alert.recipe`](src/Altitude-Alert.recipe): they are the ones that the installer adds to the settings.

The installers are in [`installer`](installer) (NSIS). [`plugon.cpp`](installer/plugon.cpp) is what switches the plug-ins on in the EuroScope profiles.

## Licence

GPL-3.0: [LICENSE](LICENSE). The work of other people is in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). For flight simulation only.

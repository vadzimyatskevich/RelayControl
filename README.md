# Relay Control Application

## Overview

This Python application provides a graphical interface for controlling relay modules that use the serial communication protocol described in the documentation. These relays are often listed as **LCUS-1 USB Serial Port Relay Module** in online stores. The application supports both English and Russian languages and remembers the last used settings.

## Application Screenshot
![Application Screenshot](img/app_screenshot.png "Python Relay Control Application - Serial Port Management")
## Relay Photo
![Relay Photo](img/relay.png "CH340 USB serial relay")
## Control protocol

Frame format: **4 bytes**, baud rate **9600**.

| Byte | Name | Value / meaning |
| --- | --- | --- |
| Data 1 | Start flag | Fixed `0xA0` |
| Data 2 | Switch address | `0x01`–`0xFE` (relays 1–254) |
| Data 3 | Operating data | See table below |
| Data 4 | Checksum (low 8 bits) | `(Data1 + Data2 + Data3) % 0x100` |

### Data 3 — operating codes

| Value | Meaning |
| --- | --- |
| `0x00` | Off (no feedback) |
| `0x01` | On (no feedback) |
| `0x02` | Off (with feedback) |
| `0x03` | On (with feedback) |
| `0x04` | Toggle / negate |
| `0x05` | Query status (with feedback) |

### Feedback

Response uses the same 4-byte layout. Data 1, Data 2, and Data 4 mean the same as in the command. In the response, **Data 3** is the relay state: `0x00` = off, `0x01` = on.

### Examples

| Action | TX (hex) | RX (hex) |
| --- | --- | --- |
| Open 1st switch (no feedback) | `A0 01 01 A2` | — (no reply) |
| Close 1st switch (no feedback) | `A0 01 00 A1` | — (no reply) |
| Open 2nd switch (with feedback) | `A0 02 03 A5` | `A0 02 01 A3` |
| Toggle 1st switch | `A0 01 04 A5` | `A0 01 XX XX` (new state) |
| Query 1st switch status | `A0 01 05 A6` | `A0 01 XX XX` (current state) |

## Features

- **Serial Communication**: Controls relays via serial port using a specific protocol (9600 baud)
- **Multi-language Support**: Switch between English and Russian interfaces
- **Visual Feedback**: Color-coded indicator shows relay status (red=on, green=off)
- **Port Management**: Automatic port detection and buffer clearing
- **Command History**: Logs all sent and received commands
- **Persistent Settings**: Remembers last used port, relay number, and language

## Requirements

- Python **3.8+** (for running from source)
- [pyserial](https://pypi.org/project/pyserial/)
- **tkinter** (usually included with Python; on some Linux distros it is a separate package)
- USB serial driver for the relay module (often **CH340** / **CH341**)

---

## Installation and Run

### Option A — Windows prebuilt executable

A ready-to-run build is included in the repository:

```
RelayControl_Windows_v1.0.0_x64/RelayControl.exe
```

1. Connect the relay module to a USB port.
2. Install the USB-UART driver if Windows does not detect the device (CH340/CH341).
3. Open Device Manager and note the COM port (for example, `COM3`).
4. Double-click `RelayControl.exe`, or run it from Command Prompt / PowerShell:

```bat
cd RelayControl_Windows_v1.0.0_x64
RelayControl.exe
```

No Python installation is required for this option.

---

### Option B — Run from source (Windows)

#### 1. Install Python

Download and install Python 3 from [https://www.python.org/downloads/](https://www.python.org/downloads/).

During setup, enable **Add python.exe to PATH**.

Verify:

```bat
python --version
```

#### 2. Install dependencies

Open Command Prompt or PowerShell in the project folder:

```bat
cd C:\path\to\RelayControl
python -m pip install --upgrade pip
python -m pip install pyserial
```

`tkinter` is included with the official Windows Python installer.

#### 3. Connect hardware

1. Plug in the relay module.
2. Install the CH340/CH341 driver if needed.
3. Confirm the COM port in Device Manager → Ports (COM & LPT).

#### 4. Start the application

```bat
python RelaControl.py
```

---

### Option C — Run from source (Linux)

#### 1. Install system packages

**Debian / Ubuntu / Linux Mint:**

```bash
sudo apt update
sudo apt install python3 python3-pip python3-tk
```

**Fedora:**

```bash
sudo dnf install python3 python3-pip python3-tkinter
```

**Arch Linux:**

```bash
sudo pacman -S python python-pip tk
```

#### 2. Install Python dependencies

```bash
cd /path/to/RelayControl
python3 -m pip install --user pyserial
```

Or use a virtual environment (recommended):

```bash
cd /path/to/RelayControl
python3 -m venv .venv
source .venv/bin/activate
pip install pyserial
```

#### 3. Serial port permissions

USB serial devices usually appear as `/dev/ttyUSB0` or `/dev/ttyACM0`.

Add your user to the `dialout` group (group name may be `uucp` on some distros):

```bash
sudo usermod -aG dialout $USER
```

Log out and log back in (or reboot) for the group change to take effect.

Temporary workaround without logout:

```bash
sudo chmod 666 /dev/ttyUSB0
```

#### 4. Connect hardware

1. Plug in the relay module.
2. Check that the device node exists:

```bash
ls -l /dev/ttyUSB* /dev/ttyACM*
```

3. On first connect, Linux may load the `ch341` / `cdc_acm` kernel module automatically. If the device is missing, install distribution USB serial drivers as needed.

#### 5. Start the application

```bash
python3 RelaControl.py
```

If you use a virtual environment, activate it first:

```bash
source .venv/bin/activate
python RelaControl.py
```

---

## Usage

### Connection Setup

1. Select your serial port from the dropdown (`COMx` on Windows, `/dev/ttyUSBx` or `/dev/ttyACMx` on Linux).
2. Click **Connect**.
3. The indicator is gray when disconnected.

### Controlling Relays

1. Enter the relay number (1–254).
2. Choose an action:
   - **On**: Turn relay on
   - **Off**: Turn relay off
   - **Toggle**: Reverse relay state
   - **Get Status**: Query current relay status
3. Check **Expect response** if you want to wait for module feedback.

### Language Switching

Use the language dropdown to switch between English and Russian. The selected language is saved for the next session.

## Configuration

The application creates/updates `relay_config.json` next to the executable or script. It stores:

- Last used serial port
- Last used relay number
- Language preference
- Auto-connect preference
- Custom translations (if modified)

## Troubleshooting

| Problem | What to check |
|---|---|
| Port list is empty | Cable, driver, and that the device appears in Device Manager (Windows) or `/dev/ttyUSB*` (Linux) |
| Access denied / Permission denied | Close other apps using the port; on Linux, add user to `dialout` and re-login |
| Port is busy | Another terminal/monitor program (Arduino IDE, PuTTY, etc.) may hold the port |
| No response / timeout | Confirm baud rate is 9600, wiring, and power to the module; try reconnecting to clear buffers |
| `tkinter` / `_tkinter` import error (Linux) | Install `python3-tk` / `python3-tkinter` as shown above |

The message log shows all send/receive attempts and errors for debugging.

## License

See [LICENSE](LICENSE).

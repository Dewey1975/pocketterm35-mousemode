# pocketterm35-mousemode
PocketTerm 35 d-pad mouse
# Adding FN+M Mouse Mode to a Waveshare PocketTerm 35

## Goal

I wanted the PocketTerm 35 to behave more like a handheld computer with a built-in mouse mode.

Requirements:

* FN+M toggles mouse mode on and off
* Arrow keys move the mouse cursor
* Start button performs left click
* Select button performs right click
* Normal keyboard operation remains unchanged when mouse mode is disabled
* Must survive reboot automatically

## System

* Waveshare PocketTerm 35
* Raspberry Pi OS (X11)
* Python 3
* systemd

## Key Discovery

Using xev, I determined the keyboard generated these keysyms:

| Button | Keysym                |
| ------ | --------------------- |
| FN+M   | Scroll Lock (0xff14)  |
| Start  | Pause (0xff13)        |
| Select | Print Screen (0xff01) |
| D-Pad  | Standard Arrow Keys   |

This turned out to be ideal because Scroll Lock, Pause, and Print Screen are rarely used and could be repurposed.

## Install Dependencies

```bash
sudo apt update && sudo apt install -y python3-evdev
```

## Python Script

```python
#!/usr/bin/env python3

from evdev import InputDevice, UInput, ecodes

DEV = "/dev/input/event0"
SPEED = 12

kbd = InputDevice(DEV)

caps = {
    ecodes.EV_KEY: list(range(1, 256)) + [ecodes.BTN_LEFT, ecodes.BTN_RIGHT],
    ecodes.EV_REL: [ecodes.REL_X, ecodes.REL_Y],
}

ui = UInput(caps, name="PocketTerm Mouse Mode")

mouse_mode = False

def emit_key(code, value):
    ui.write(ecodes.EV_KEY, code, value)
    ui.syn()

def move(dx, dy):
    if dx:
        ui.write(ecodes.EV_REL, ecodes.REL_X, dx)
    if dy:
        ui.write(ecodes.EV_REL, ecodes.REL_Y, dy)
    ui.syn()

for event in kbd.read_loop():
    if event.type != ecodes.EV_KEY:
        continue

    code = event.code
    val = event.value

    if code == ecodes.KEY_SCROLLLOCK and val == 1:
        mouse_mode = not mouse_mode

        if mouse_mode:
            kbd.grab()
        else:
            kbd.ungrab()

        continue

    if mouse_mode:

        if code == ecodes.KEY_UP and val in (1, 2):
            move(0, -SPEED)
            continue

        if code == ecodes.KEY_DOWN and val in (1, 2):
            move(0, SPEED)
            continue

        if code == ecodes.KEY_LEFT and val in (1, 2):
            move(-SPEED, 0)
            continue

        if code == ecodes.KEY_RIGHT and val in (1, 2):
            move(SPEED, 0)
            continue

        if code == ecodes.KEY_PAUSE:
            emit_key(ecodes.BTN_LEFT, val)
            continue

        if code == ecodes.KEY_SYSRQ:
            emit_key(ecodes.BTN_RIGHT, val)
            continue

        emit_key(code, val)
```

Save as:

```bash
/usr/local/bin/pocketterm_mousemode.py
```

Make executable:

```bash
sudo chmod +x /usr/local/bin/pocketterm_mousemode.py
```

## Test in Background

```bash
sudo nohup python3 /usr/local/bin/pocketterm_mousemode.py >/tmp/pocketterm.log 2>&1 &
```

Test:

* FN+M toggles mode
* Arrow keys move cursor
* Start = left click
* Select = right click

## Create systemd Service

Create:

```bash
sudo nano /etc/systemd/system/pocketterm-mouse.service
```

Contents:

```ini
[Unit]
Description=PocketTerm Mouse Mode
After=multi-user.target

[Service]
Type=simple
ExecStart=/usr/bin/python3 /usr/local/bin/pocketterm_mousemode.py
Restart=always
RestartSec=2

[Install]
WantedBy=multi-user.target
```

## Enable Service

```bash
sudo systemctl daemon-reload
sudo systemctl enable pocketterm-mouse.service
sudo systemctl start pocketterm-mouse.service
```

Verify:

```bash
systemctl status pocketterm-mouse.service --no-pager
```

Expected:

```text
active (running)
```

## Reboot Test

```bash
sudo reboot
```

After reboot:

* FN+M toggles mouse mode
* Arrow keys move cursor
* Start left-clicks
* Select right-clicks

No manual startup required.

## Uninstall

```bash
sudo systemctl disable pocketterm-mouse.service
sudo systemctl stop pocketterm-mouse.service
sudo rm /etc/systemd/system/pocketterm-mouse.service
sudo rm /usr/local/bin/pocketterm_mousemode.py
sudo systemctl daemon-reload
```

## Result

The PocketTerm now has a built-in software mouse mode similar to handheld devices such as the uConsole, while preserving normal keyboard behavior when mouse mode is disabled.

# razer-off

Turn off (or set static color) on your Razer Basilisk V3 Pro lighting on macOS — no Synapse required.

```
razer-off               # lights off
razer-off on            # dim green static
razer-off static ff0000 # custom hex color
```

## How it works

Reverse-engineers the Razer HID protocol (openrazer project) and sends raw USB control
transfers via libusb — bypassing the macOS HID driver stack, which silently blocks
vendor-defined HID feature reports on modern macOS.

- Protocol: `razer_chroma_extended_matrix_effect` (class `0x0F`, id `0x02`)
- Transaction ID: `0x1F`
- Effects saved to onboard memory — survive reboots and reconnects

## Requirements

```
brew install libusb
pip3 install pyusb
```

## How it works (the gory details)

1. The 90-byte HID feature report is sent via a raw USB control transfer
   (`bmRequestType=0x21, bRequest=0x09, wValue=0x0300`)
2. This bypasses `IOHIDDeviceSetReport` (which macOS's HID driver stack
   may silently drop for vendor-defined usage pages)
3. The kernel driver is reattached afterward so the mouse keeps working

## Supported devices

Tested on Razer Basilisk V3 Pro. Should work on any Razer mouse
that uses the extended matrix effect protocol (class 0x0F, id 0x02).
Edit `RAZER_PID` in the script for other PIDs.

## Related projects

- [openrazer](https://github.com/openrazer/openrazer) — Linux kernel driver
- [razer-macos](https://github.com/1kc/razer-macos) — macOS GUI app

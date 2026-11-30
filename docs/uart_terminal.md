# Serial terminal on macOS with screen

Settings: 115200 baud, 8N1, no flow control (see the README, section "UART diagnostics").

## Connect

Find the device and connect using its actual path:

```bash
ls /dev/cu.usbmodem*
screen /dev/cu.usbmodem1303 115200
```

Connect first, then reset the board to see the startup messages.

## Quit

Press Ctrl+A, release, then press `\`. Confirm if prompted.

## Manage an existing session

```bash
screen -ls
screen -r SESSION_ID
screen -S SESSION_ID -X quit
```

Replace SESSION_ID with the identifier from `screen -ls`.
`screen -r` reconnects to the session, the last command terminates it and releases the port.

On other operating systems, use a serial terminal with the settings above. These instructions were tested on macOS.

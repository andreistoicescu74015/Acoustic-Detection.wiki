# Board page

One page at `http://minipc.local/` that says whether the UMA-8 is connected
to the mini PC. It shows nothing else. Source in `web/` of the repository.

## What it shows

One sentence, refreshed every five seconds by the browser:

- "The UMA-8 is connected (RAW firmware)." or "(DSP firmware)", from the USB
  product id 0x001d or 0x001c;
- "The UMA-8 is not connected."

Any path other than `/` answers 404.

## How it works

`web/board.py` is a Python 3 `http.server` with no dependencies beyond the
standard library, which the mini PC's Ubuntu carries. On each request it
reads `/sys/bus/usb/devices/*/idVendor` and reports the first device with
miniDSP's vendor id 0x2752. It never opens the sound card, so it does not
stand in the way of a recording. It listens on IPv4, port 80, all addresses.

`web/board.service` runs it as a systemd service under a dynamic user with
the capability to bind port 80, restarting on failure.

## Where it lives on the mini PC

| Path | Content |
| --- | --- |
| `/opt/board/board.py` | the server, a copy of `web/board.py` |
| `/etc/systemd/system/board.service` | the unit, a copy of `web/board.service` |

`systemctl status board` shows it running; `journalctl -u board` shows only
systemd's start and stop lines, because the page does not log requests.

## Install

From the laptop, copy the two files:

    scp -F tools/minipc/ssh_config web/board.py web/board.service minipc:/tmp/

Then on the machine, in a shell opened with the console tool ([[Tools]]):

    sudo install -d -m 755 /opt/board
    sudo install -m 644 /tmp/board.py /opt/board/board.py
    sudo install -m 644 /tmp/board.service /etc/systemd/system/board.service
    sudo systemctl daemon-reload
    sudo systemctl enable --now board
    curl -s http://localhost/ | grep -o "The UMA-8 is[^.]*."

To remove it:

    sudo systemctl disable --now board
    sudo rm -f /etc/systemd/system/board.service
    sudo rm -rf /opt/board
    sudo systemctl daemon-reload

## Verified

The page answers from the laptop by name through the Windows resolver and
HTTP stack, the path a browser takes, and comes back on its own after a
reboot. All three sentences were seen: RAW and DSP on the machine with the
board in each firmware, and "not connected" with the board unplugged from
the mini PC, the page turning back to "connected" once it was plugged in
again.

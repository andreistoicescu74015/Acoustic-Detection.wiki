# Tools

Tools that run on the laptop and act on the mini PC: the ssh key, a
console, a file browser, the WiFi networks, and the board's firmware. Each
tool has a PowerShell version and a POSIX shell version that take the same
arguments and behave the same, so `key.ps1 list` and `key.sh list`, or
`wifi.ps1 scan` and `wifi.sh scan`, are one command in two shells; the
`.ps1` files can be started from Explorer with "Run with PowerShell", and
their window stays open while the tool runs and, on a connection error, on a
failure of the key tool's authorise step, when WinSCP is missing, and at the
end of the board tools, until Enter is pressed.

Two kinds of files. The scripts in `tools/minipc/` run on the laptop; they
use `tools/minipc/ssh_config` and either open a session or run one command.
The scripts in `tools/minipc/remote/` run on the mini PC as root: the
laptop-side tool copies one to `/tmp/` there (the board tools copy the
firmware client and the image into `/tmp/board-flash/`), starts it over
`ssh -t`, and the script deletes itself and the image when it ends, leaving
that folder empty. They live apart because they run on
different machines with different needs (root, netplan, `wpa_cli`, `pyusb`
on the mini PC; only `ssh` and `scp` on the laptop) and because one copy of
each serves both the `.sh` and the `.ps1` wrapper.

## ssh_config

    ssh -F tools/minipc/ssh_config minipc

Names the machine (`minipc.local`), the account (`andrei`), the key
(`~/.ssh/id_ed25519`, and `IdentitiesOnly yes` so that no other key is
offered) and IPv4 (`AddressFamily inet`), with a connection timeout of 10 s
and a keepalive every 30 s, three misses ending the session. The address is the
mDNS name, so the machine is found wherever DHCP puts it. If the name does
not resolve, the address is passed on the command line:

    ssh -F tools/minipc/ssh_config -o HostName=10.1.0.169 minipc

## key

    tools/minipc/key.ps1                   create this computer's key if missing, authorise it, test it
    tools/minipc/key.ps1 list              the keys the mini PC accepts, by name
    tools/minipc/key.ps1 remove <name>     withdraw a key from the mini PC
    tools/minipc/key.sh                    the same three, from Git Bash, Linux or macOS

The other tools log in with `~/.ssh/id_ed25519`, so a computer needs that key
authorised on the machine before they work. `key.sh` without arguments makes
that happen: it creates the key with `ssh-keygen` if the computer has none,
named `user@computer`; appends the public part to
`/home/andrei/.ssh/authorized_keys` on the machine, over a login for which
`ssh` asks the account password when the key is not yet accepted; and logs
in once with the key. Running it again changes nothing. `list` shows the
names and types of the accepted keys; `remove` deletes the line with that
name and refuses a name that is not there. Removing the key of the computer
in use only falls back to the password, which the machine accepts.

Verified, in both shells: the setup on a computer with no key, which
created one named `user@computer`, authorised it with the password and
logged in with it; the same setup run again, changing nothing; `list`;
`remove` of the previous key and of a key added by hand, with a second
`remove` refused; and `files.ps1` converting the new key on its first run.

## console

    tools/minipc/console.ps1               shell on the mini PC, PowerShell
    tools/minipc/console.sh                shell on the mini PC, Git Bash, Linux, macOS
    tools/minipc/console.ps1 uptime        one command; its output comes back
    tools/minipc/console.sh arecord -l

The exit status of the remote command is returned. `sudo` inside the session
asks for the password, which is in `docs/private/credentials.md`. It needs
nothing beyond the key of step Access in [[Mini PC]]; without the
machine on the network the `.ps1` window says so and waits for Enter.

Verified, from Git Bash, PowerShell 7 and Windows PowerShell: one command,
a command with quotes and a pipe, a failing command with its exit status
returned, a command with several arguments, and a run from another working
directory. Not verified: the interactive shell from a double-click.

## files

    tools/minipc/files.ps1                 WinSCP window over sftp, logged in with the key
    tools/minipc/files.sh                  sftp in the terminal

`files.ps1` needs WinSCP, installed with `winget install WinSCP.WinSCP`;
without it the script prints that command and waits for Enter. WinSCP
reads keys in its own `.ppk` format, so the first run converts
`~/.ssh/id_ed25519` to `~/.ssh/id_ed25519.ppk` with WinSCP's converter and
leaves the original untouched. `files.ps1` carries the address and the key
itself, because WinSCP does not read ssh configuration files. On the first
connection WinSCP asks to confirm the machine's host key. The limit is
WinSCP itself: `files.ps1` runs only on Windows, `files.sh` anywhere.

Verified: `files.ps1` converting a new key on its first run and opening
WinSCP logged in; `files.sh` in batch mode with `ls` and `pwd`. Not
verified: the interactive sftp session.

## wifi

    tools/minipc/wifi.ps1                  the menu, see below
    tools/minipc/wifi.sh status            the network in use, address, gateway
    tools/minipc/wifi.sh list              the known networks
    tools/minipc/wifi.sh scan              the networks in range, strongest first
    tools/minipc/wifi.sh connect <ssid>    join a network; asks for its password if new
    tools/minipc/wifi.sh forget <ssid>     remove a network

Without arguments the tool opens a menu on the machine and keeps it open:
the network in use, the known networks, the networks in range numbered with
their signal, and the choices to connect to one by its number (the password
is asked for a new network), `f` to forget a known one, `r` to rescan, `q` to
quit. `sudo` asks for the machine's password first, since the networks live in
`/etc/netplan/90-wifi.yaml`, readable by root only.

What happens on connect. The network and its password are written to that
file, rewritten with PyYAML, which netplan already depends on, with the
IPv4-only keys kept. The file is checked with `netplan generate` and put back
as it was if the check fails. `netplan apply` restarts the wireless link, and
the tool waits up to 60 seconds for the link to come back. When several
known networks are in range and the machine picked another one, the tool
asks the supplicant for the chosen network for the current session. A
password is refused before any change if it is not 8 to 63 characters long.
Hidden networks are left out of the list. `connect` accepts the password as a
further argument for scripts; given that way it lands in the shell history
of the laptop.

Two limits. The machine has to be reachable to run the tool, so a network is
added while the machine is still on a known one, before it is moved. And a
connect that moves the machine to a network on another LAN ends the ssh
session behind the menu, because the laptop is not on that LAN; the laptop
reaches the machine again once it is. A switch between two networks of the
same LAN, such as the 2.4 GHz and 5 GHz networks of one router, keeps the
address and the session, which pauses for a few seconds.

Verified on the machine: `status`, `list`, `scan`, `connect` of a new network
with the password as an argument followed by `forget`, `connect` to the
network already in use, the refusal of too short and too long passwords with
the file untouched, the menu with a known network chosen and with `q`, and
the `sudo` prompt through a terminal, and a switch between the two known
networks of the same LAN with the address and the session kept. Not
verified: typing the password at the menu's own prompt.

## board-dsp and board-raw

    tools/minipc/board-dsp.sh [port]       write the DSP firmware, vendor image micArray_vf_spk_v1.4_up.bin
    tools/minipc/board-raw.sh [port]       write the RAW firmware, vendor image micArray_vf_raw_v1.3_up.bin

The port names the board to write, as the kernel names the USB port it sits
on, `3-4` or `3-6` on the mini PC: the boards carry no serial number, so the
port is what tells them apart ([[Microphone array]], section What the board
reports). The port may be left out. With one board on the bus that board is
written; with two, the client lists them, numbered, each with the firmware
it runs now and its sound card, and asks which one; Enter cancels, and a
board that already runs the firmware asked for is left alone. Run from a
script, without a terminal, the client prints the list and stops instead,
so that the script gives the port. A port with no board is refused with the
list. Each tool copies the vendor image and `tools/minipc/remote/flash.py`
to the mini PC and runs the client there as root; `sudo` asks for the
password first. The `.ps1` versions keep their window open until Enter is
pressed, whatever the outcome, so that it can be read after a double-click
in Explorer. The images live in the vendor `drivers/` folder, which git
ignores, so the tools work only on a machine that has the vendor material.
`flash.py` needs `python3-usb` on the mini PC. A write takes under a minute;
the board must not be unplugged during it.

The client speaks USB DFU 1.1 to the board. It asks the board to enter DFU
mode with XMOS's own class request to the DFU interface (the board reboots
and comes back on the same port with a single DFU interface, which is how
the client finds it again among the others), writes the image in 64-byte
blocks with a status poll after each, ends the download, asks the board to
leave DFU mode with the matching XMOS request, waits for it to come back on
its port with the expected product id, 0x001c for DSP and 0x001d for RAW,
and prints it with the sound card the driver bound under that port. If the
board already reports that id nothing is written; any further argument goes
to the client, and `anyway` makes it write regardless: `board-raw.sh 3-6
anyway`. `dfu-util` is not used because the board lists its USB
configuration twice and `dfu-util` refuses any device it counts twice. The
standard DFU detach request is never sent: on this board it hangs the USB
side until the board is unplugged ([[Microphone array]], section The DFU
interface).

Verified on one board alone: RAW written over RAW, then DSP, then RAW
again, each time with the board back on the bus, its sound card present
and, on RAW, a recording; the page followed the firmware. With two boards
on the bus: without a terminal and without a port, the client stopped with
the list of both; a port with no board was refused with the same list; the
port of the board already in RAW answered that nothing was written; at a
terminal without a port, the client listed the boards numbered, took the
answer, refused a letter and asked again, cancelled on Enter, and with the
number of the board at `3-6` wrote DSP to it and then RAW again, each time
naming it back on its port with its card, `SpkUAC20` then `SPK_1`, the
other board untouched and the site capturing from it throughout. Not
verified: the `.ps1` window from a double-click with two boards on the bus.

## Line endings

`.gitattributes` gives LF line endings to every `.sh`, `.py` and `.service`
file, to `ssh_config` and to itself, whatever `core.autocrlf` says on the
machine that checks the repository out. Without it, a checkout on Windows
with `core.autocrlf=true`, the Git for Windows installer's default, writes
CRLF into these files, and a script with CRLF does not start on the mini PC
(`cannot execute: required file not found`, from the `\r` after
`#!/bin/bash`). The rule for `.gitattributes` itself keeps the file readable
by git after such a checkout.

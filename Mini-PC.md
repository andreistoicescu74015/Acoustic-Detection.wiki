# Mini PC

A Dell OptiPlex 3020M running Ubuntu Server 24.04, with the two UMA-8
boards in two of its USB ports. It is the machine the project's software
runs on. This page
says what the machine is and how it is set up from zero, in the order the
steps are done; every fact comes with the command that shows it on the
machine. Commands run on the mini PC unless marked as run from the laptop.
Steps Ubuntu to The name are typed at the machine's own keyboard and screen,
because it has no network before WiFi is set and the wired port has no
cable; from step Access on, the laptop reaches it over WiFi.

## Hardware

Read with `sudo dmidecode -t system -t memory`, `lscpu`, `lsblk`, `lspci`
and `lsusb`.

| Part | What it is |
| --- | --- |
| Model | Dell OptiPlex 3020M, low profile desktop chassis, BIOS A15 |
| CPU | Intel Core i5-4590T, 4 cores, no hyper-threading, 2.0 GHz base |
| Memory | 12 GB DDR3-1600, two SODIMMs of 8 GB and 4 GB |
| Disk | Samsung SSD 860 EVO, 500 GB (465.8 GiB), SATA |
| Wired network | Realtek RTL8111 gigabit, `enp2s0`, no cable plugged in |
| Wireless | Intel Wireless 7260, `wlp3s0`, the link in use |
| Bluetooth | Intel, USB id 8087:07dc, unused |
| USB | one xHCI controller (USB 3.0) and two EHCI controllers (USB 2.0) |
| Audio on board | Intel HDA with an ALC3234 codec, and HDMI audio, both unused |

The two UMA-8 boards sit on the xHCI controller, at `usb 3-4` and
`usb 3-6`: the kernel names a device after its bus and its socket, and the
boards stay in these sockets, so those two names are how the tools and the
site tell the boards apart, the boards having no serial number. `ls
/sys/bus/usb/devices/` lists them and `cat /sys/bus/usb/devices/3-4/product`
names the firmware of the board there.

## 0. The computer that runs the tools

Any computer with git, an OpenSSH client (`ssh`, `scp`, `ssh-keygen`; part
of Windows 10 and later, macOS and Linux) and either PowerShell or a POSIX
shell. WinSCP is needed only for `tools/minipc/files.ps1`. The repository is
cloned as it is; the tools are run from its root.

The vendor material is not in git. The firmware tools need miniDSP's two
images, `micArray_vf_raw_v1.3_up.bin` and `micArray_vf_spk_v1.4_up.bin`,
which come with the UMA-8 firmware package from miniDSP's user downloads and
go into `docs/MINIDSP UMA-8 Microphone Module MEMS USB 8 Channel/drivers/`;
`.gitignore` keeps that folder out of git. Nothing else in the repository
needs the vendor material.

The account password of the mini PC is chosen at the Ubuntu install (step
Ubuntu) and kept in `docs/private/credentials.md` on the owner's computer;
`docs/private/` is not in git either, so a fresh clone has no password and
the reader uses the one chosen at install.

## 1. Ubuntu

Ubuntu Server 24.04, `ubuntu-server-minimal` source of the 24.04.4 image,
installed from a USB stick with these answers (kept by the installer in
`/var/log/installer/autoinstall-user-data`, readable by root):

- hostname `minipc`, user `andrei` with a password of the reader's choice,
  locale `en_US.UTF-8`, US keyboard;
- kernel `linux-generic`, GRUB for UEFI with the Secure Boot shim;
- the OpenSSH server, password logins allowed, no authorised keys;
- the wired port `enp2s0` by DHCP and no WiFi, which the installer writes to
  `/etc/netplan/50-cloud-init.yaml`; `wpasupplicant` is installed by the
  installer because it finds the wireless card;
- security updates applied automatically by `unattended-upgrades`;
- storage: 1 GiB EFI, 2 GiB `/boot`, LVM with one root volume over the rest
  of the disk (the installer offers a smaller volume; `lvextend -l +100%FREE`
  and `resize2fs` grow it).

What this leaves, read with `cat /etc/os-release`, `uname -r`, `timedatectl`,
`lsblk`, `df -h /` and `id andrei`: Ubuntu Server 24.04 LTS, minimal variant;
time zone UTC with the clock synchronised over NTP; no snaps; an ext4 root
volume of 462.7 GiB and a 4 GiB swap file at `/swap.img`; one account,
`andrei`, uid 1000, in `sudo`, `adm`, `cdrom`, `dip`, `plugdev` and `lxd`, and
in `audio` after step The board. No other users. The installer's package
list is the baseline; every later step adds to it.

## 2. WiFi

Netplan with the `networkd` renderer, the default on Ubuntu Server. Three
files under `/etc/netplan/`, all mode 600 because one holds the network
passwords: the installer's `50-cloud-init.yaml`, which sets `enp2s0` to DHCP
and nothing else, and the two below. `wlp3s0` and `enp2s0` are this
machine's interface names, read with `ip -br link`; another machine names
them by its own slots, and the WiFi tool finds the wireless one by itself.

`/etc/netplan/90-wifi.yaml`:

    network:
      version: 2
      wifis:
        wlp3s0:
          dhcp4: true
          optional: true
          dhcp4-overrides:
            route-metric: 600
          link-local: [ipv4]
          accept-ra: false
          access-points:
            "<network name>":
              password: "<network password>"

Several networks may be listed under `access-points`; the machine joins the
one it sees. `optional: true` keeps boot from waiting for the link.
`route-metric: 600` ranks the wireless route below a wired one, so a cable,
when plugged in, takes over. `link-local: [ipv4]` and `accept-ra: false` keep
IPv6 off the link (step IPv4 only).

`/etc/netplan/91-cable.yaml` completes the installer's entry for the wired
port: optional, for the same reason, and IPv4 only:

    network:
      version: 2
      ethernets:
        enp2s0:
          optional: true
          link-local: [ipv4]
          accept-ra: false

Apply and check:

    sudo chmod 600 /etc/netplan/90-wifi.yaml
    sudo netplan apply
    ip -br addr show wlp3s0
    networkctl status wlp3s0

The machine then has an address by DHCP from the network it is on, read with
`ip -br addr` and `ip route`. `tools/minipc/wifi.sh` does the same from the
laptop: its menu shows the network in use and the networks in range,
connects to one after asking for its password, and forgets one; `connect`
and `forget` edit this file and apply it. The wireless card is an Intel
Wireless 7260; its driver ships with the kernel.

## 3. IPv4 only

The project works over IPv4 alone. Three settings keep IPv6 off the
machine, besides the two netplan keys above:

    printf 'net.ipv6.conf.all.disable_ipv6 = 1\nnet.ipv6.conf.default.disable_ipv6 = 1\n' | sudo tee /etc/sysctl.d/99-ipv4-only.conf
    printf 'AddressFamily inet\n' | sudo tee /etc/ssh/sshd_config.d/10-ipv4.conf

and in `/etc/avahi/avahi-daemon.conf` (step The name), two keys in its
`[server]` section and two in `[publish]`:

    [server]
    use-ipv4=yes
    use-ipv6=no

    [publish]
    publish-aaaa-on-ipv4=no
    publish-a-on-ipv6=no

After a reboot `ip -6 addr` shows no address, and every listener in
`ss -tln` is on `0.0.0.0` or on a loopback address, none on `[::]`. On the
laptop, `tools/minipc/ssh_config` carries `AddressFamily inet`, and the board
page binds IPv4.

## 4. The name

`avahi-daemon` announces the hostname over mDNS, so `minipc.local` resolves on
any machine on the same local network that speaks mDNS: Windows 10 and later,
macOS, Linux with `libnss-mdns` or systemd-resolved. No DNS server and no
reserved address are involved.

    sudo apt install avahi-daemon

The package brings `libnss-mdns`, which lets the mini PC resolve `.local`
names itself. With the four avahi settings of step IPv4 only, the name
resolves to the IPv4 address only. Check from the laptop:

    ping minipc.local

## 5. Access

Port 22, OpenSSH, IPv4. Two ways in:

- an ssh key of the computer that runs the tools, `~/.ssh/id_ed25519`, listed
  in `/home/andrei/.ssh/authorized_keys` on the machine; every tool in
  `tools/minipc/` uses it;
- the account password, which the installer's configuration allows and which
  `sudo` asks for. It is in `docs/private/credentials.md`.

Password logins stay on because the key tool relies on them: a computer with
no key yet logs in with the password once to leave its key. Only computers on
the same local network can reach port 22, and the password is the one `sudo`
needs anyway.

A new computer gets its key with one command, from the repository on that
computer, with the mini PC on the same network:

    tools/minipc/key.ps1                   PowerShell
    tools/minipc/key.sh                    Git Bash, Linux, macOS

It creates `~/.ssh/id_ed25519` if the computer has none (named
`user@computer`), copies the public part into `authorized_keys` on the machine
after asking the account password, and logs in once with the key to show it
works. `key.ps1 list` or `key.sh list` shows the keys the machine accepts
and `key.ps1 remove <name>` or `key.sh remove <name>` withdraws one. By hand,
the same is: `ssh-keygen -t ed25519`, then append the public key to
`~/.ssh/authorized_keys` on the machine, mode 600.

Afterwards `tools/minipc/console.sh`, `console.ps1`, `files.sh`, `files.ps1`,
or `ssh -F tools/minipc/ssh_config minipc` open the machine.

## 6. The board

The UMA-8 boards need nothing installed: the kernel's `snd-usb-audio` binds
each as soon as it is plugged in, and `arecord -l` lists them as cards `SPK`
and `SPK_1`, "micArray RAW SPK", one capture device each ([[Microphone array]]
for everything a board reports, and for which card is which board).
Recording as a normal user needs `alsa-utils` for `arecord` and membership
of the `audio` group, which the installer does not give:

    sudo apt install alsa-utils
    sudo usermod -aG audio andrei

The group takes effect at the next login. Check:

    arecord -l
    arecord -D hw:SPK -d 1 -f S32_LE -c 8 -r 48000 /tmp/test.wav

## 7. The board site

`python3-numpy` for the site's arithmetic, then the seven files of `web/`
copied from the laptop into `/opt/board` and its systemd unit enabled, as
[[Board site]] gives them:

    sudo apt install python3-numpy

Afterwards `http://minipc.local/` answers from any machine on the same
network, and `ss -tln` shows port 80 next to port 22.

## 8. The board's firmware

The project uses RAW mode, in which a board reports every capsule as a
separate channel. A board ships in DSP mode. The firmware is written from
the laptop with the board plugged into the mini PC, which needs `python3-usb`:

    sudo apt install python3-usb

From the laptop:

    tools/minipc/board-raw.sh              RAW mode, the project's mode
    tools/minipc/board-dsp.sh              DSP mode

With two boards on the bus the tool lists them and asks which one; the port
of the board, `3-4` or `3-6`, may be given as an argument instead.

The vendor's own way, with the board plugged into a Windows machine: install
the UAC2 driver from the `drivers/` folder
(`Windows_Driver/miniDSP_UAC2_v4.82.0_2020-06-09_setup.exe`), run
`miniDSP_UAC2_DFU_Win/miniDSPUAC2Dfu.exe`, choose the image, press Start, and
wait for the completion message.

## 9. Verification

From the laptop:

    tools/minipc/console.sh 'hostname; ip -br addr; ip -6 addr; id; ss -tln; arecord -l'
    curl -s http://minipc.local/api/live | head -c 200

Expected: hostname `minipc`, an IPv4 address on `wlp3s0` and no IPv6
address, `audio` among the groups, ports 22 and 80 listening on `0.0.0.0`,
the boards listed as cards `SPK` and `SPK_1`, and the site's answer, one
object per board, each with its `port` and `"running":true`.

## Beyond the installer's baseline

Read with `apt-mark showmanual` and `dpkg-query -W`. Installed by the steps
above: `avahi-daemon` with `libnss-mdns` for the name, `alsa-utils` for
recording and for the site's `arecord` and `amixer`, `python3-usb` for the
firmware client, `python3-numpy` for the site, and the board site in `/opt/board` with
`/etc/systemd/system/board.service` and its settings in
`/var/lib/private/board`. Added configuration:
`/etc/netplan/90-wifi.yaml` and `91-cable.yaml`, `/etc/avahi/avahi-daemon.conf`
set to IPv4, `/etc/sysctl.d/99-ipv4-only.conf`,
`/etc/ssh/sshd_config.d/10-ipv4.conf`, the account's `audio` membership, and
the keys of the computers that use the tools in
`/home/andrei/.ssh/authorized_keys`.

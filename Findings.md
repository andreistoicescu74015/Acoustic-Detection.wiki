# Findings

What was learned on the hardware and on the machine that neither the
vendor's documents nor the Ubuntu installer say. Each item names the page
that has the detail and the command that shows it.

## The board on the USB bus

- The board declares no channel positions, so the kernel driver labels the
  eight channels with its fallback names FL FR FC LFE RL RR FLC FRC. The
  names say nothing about which capsule is which. [[Microphone array]],
  section What Linux sees.
- The board reports a 12000 Hz capture rate that the vendor does not list,
  next to 11025, 16000, 32000, 44100 and 48000 Hz.
- The boards report no serial number (`iSerial 0`), so two boards are told
  apart only by the USB port each sits on, which the kernel names after the
  bus and the socket, `3-4` and `3-6` on the mini PC. ALSA names the cards
  of two RAW boards `SPK` and `SPK_1` in the order it bound them, which can
  change at a boot, so a board's card is found under its port:
  `ls /sys/bus/usb/devices/3-4/3-4:1.0/sound/`. [[Microphone array]],
  section What the board reports.
- The samples use all 32 bits of S32_LE, the low byte is not zero, though
  the board declares 24 significant bits, so full scale is 2^31. The driver
  accepts no other channel count than eight (`arecord -c 7` answers
  "Channels count non available"), and channel 8, the spare port, reads
  exactly zero.
- The board is the clock master: both endpoints are asynchronous and the
  host follows through implicit feedback. A read-only control, "miniDSP
  Internal Clock Validity", reads on.
- "Mic Capture Volume" runs from 0 to 127 per channel and for the master,
  mapping to -127 dB to 0 dB; 127 is the value found on the board. The
  volumes act inside the board, attenuation only: 100 on one channel lowers
  it by 27 dB, 100 on the master lowers every channel by 29 dB, about 1 dB a
  step. A capture switch off makes its channel exactly zero.
- In DSP mode the HID interface sends a six-byte message: 0x06, 0x36, a
  voice flag, the angle in two bytes, and the microphone position 1 to 6.

## The DFU interface

- The board lists its USB configuration twice, both with value 1 and the
  same interfaces. `dfu-util` counts the board twice and refuses to act on
  it. [[Microphone array]], section The DFU interface.
- The standard DFU detach request followed by a bus reset does not put the
  board into DFU mode. The board stops answering control requests and, after
  a port reset, stops enumerating, until it is unplugged and plugged in
  again.
- XMOS's own class requests to the DFU interface work: 0xF2 reboots the board
  into DFU mode, 0xF3 reboots it back. Between them a plain DFU 1.1 download
  in 64-byte blocks writes the image. The firmware client in the repository
  does this and never sends the detach request. [[Tools]], section board-dsp
  and board-raw.

## The capsules

- The vendor's drawings place the headers and the USB port, not the
  capsules. Measured on the board: one capsule at the centre and six on a
  circle of radius 43.5 mm, one every 60 degrees, none at twelve o'clock
  when the USB socket is at six. [[Microphone array]], section Capsule
  positions.
- Which USB channel carries which capsule is not documented. A tap on each
  capsule confirmed it on both boards: USB channels 1 to 7 carry mic0 to
  mic6, the centre first and then the ring, and the spare PDM port's
  channel 8 is the one that carries no signal.
- The scale from digital full scale to sound pressure has one unknown. The
  capsule datasheet gives -29 dBFS for a 94 dB SPL tone, so nominally
  dB SPL = dBFS + 123; the gain the XMOS applies before the USB samples is
  not published, and the vendor's own forum leaves it unanswered. The board
  site uses the nominal scale with an offset of zero until a sound level
  meter measures it. [[Microphone array]], section From digital full scale
  to sound pressure.

## Measuring on the mini PC

- A sound card serves one program at a time: while the board site captures
  a board, `arecord` on that board fails with the device busy. The site
  turns one board's capture off on request and keeps reading and writing
  its controls, which use a separate part of the driver. [[Board site]].
- The A weighting applied bin by bin to the spectrum of one 50 ms block
  reads a 50 Hz hum about 5 dB high and a rumble about 3 dB high, because
  the block's leakage spreads low tones into the bins the curve favours.
  Applied as a filter through the transform of the last 85 ms, it stays
  within 0.1 dB of a reference from 25 Hz up. [[Board site]], section The
  figures.
- The mini PC's processor idles at a low clock between the 50 ms blocks, so
  the work done at each block costs about three times what a busy
  benchmark measures; the service's share is measured on the running
  service, not with a loop. [[Board site]], section Verified.

## Ubuntu Server on the mini PC

- The kernel's `snd-usb-audio` binds the board with nothing installed. What
  the minimal install lacks is `alsa-utils` for `arecord`, and the account's
  membership of the `audio` group, which the installer does not give.
  [[Mini PC]], step The board.
- The installer offers a root logical volume smaller than the disk;
  `lvextend -l +100%FREE` and `resize2fs` grow it to the whole disk.
  [[Mini PC]], step Ubuntu.
- Keeping IPv6 off the machine takes four places: the netplan keys
  `link-local: [ipv4]` and `accept-ra: false` on each interface, a sysctl
  file, `AddressFamily inet` for the ssh server, and four settings in
  `avahi-daemon.conf` so that the name is announced with an IPv4 record
  only. [[Mini PC]], step IPv4 only.
- `avahi-daemon` brings `libnss-mdns` with it, so the machine resolves
  `.local` names itself.

## The tools

- A script checked out on Windows with `core.autocrlf=true` gets CRLF line
  endings and does not start on the mini PC: `cannot execute: required file
  not found`, from the `\r` after `#!/bin/bash`. `.gitattributes` forces LF
  on the files that run there. [[Tools]], section Line endings.
- WinSCP does not read ssh configuration files and wants keys in its own
  `.ppk` format, so the file browser for Windows carries the address itself
  and converts the key on its first run. [[Tools]], section files.
- A WiFi connect that moves the machine to another LAN ends the ssh session
  behind the menu, because the laptop is no longer on the machine's LAN. A
  switch between two networks of the same LAN keeps the address and the
  session. [[Tools]], section wifi.
- The netplan file that holds the WiFi networks is rewritten by the WiFi
  tool with PyYAML, which netplan already depends on, and is checked with
  `netplan generate` before it is applied; a file that fails the check is
  put back as it was.

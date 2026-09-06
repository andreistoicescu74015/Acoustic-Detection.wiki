# Glossary

The terms these pages use, in alphabetical order.

| Term | Meaning here |
| --- | --- |
| ALSA | The Linux kernel's sound layer. `arecord`, `amixer` and `/proc/asound` belong to it; `snd-usb-audio` is its driver for USB audio devices |
| avahi | The Linux implementation of mDNS. `avahi-daemon` announces the mini PC's name on the local network |
| beamforming | Combining the signals of several microphones, delayed against each other, so that sound from one direction adds up and sound from other directions does not. The DSP firmware does it on the board |
| capsule | One microphone element. The UMA-8 has seven, Knowles SPH1668LM4H, all MEMS |
| dBFS | Decibels relative to digital full scale, the largest sample value. The board's samples have this scale; how it maps to sound pressure is not known |
| DFU | Device Firmware Upgrade, the USB class (0xFE) for writing firmware to a device over USB. The board follows version 1.1 of the specification |
| DSP mode | The board's factory firmware: the XMOS processes the seven capsules into one mono signal. USB product id 0x001c |
| ed25519 | The signature scheme of the ssh keys the tools use, `~/.ssh/id_ed25519` |
| HID | Human Interface Device, the USB class of keyboards and mice. In DSP mode the board uses it to report voice activity and direction of arrival |
| I2S | A serial bus for digital audio between chips. The board's J3 header carries it |
| LVM | Logical Volume Manager, which the Ubuntu installer uses for the root file system |
| mDNS | Multicast DNS, which resolves names ending in `.local` on a local network without a DNS server |
| MEMS | Micro-electro-mechanical systems. A MEMS microphone is a capsule etched in silicon; the ones on the board have a digital PDM output |
| mini PC | The Dell OptiPlex 3020M that runs the project's software, hostname `minipc` |
| netplan | Ubuntu's network configuration: YAML files under `/etc/netplan/` that it renders for `systemd-networkd` |
| PDM | Pulse density modulation, the one-bit stream a digital MEMS capsule sends to the processor |
| RAW mode | The board firmware in which every capsule is a separate channel with no processing. USB product id 0x001d. The project's mode |
| S32_LE | ALSA's name for signed 32-bit little-endian samples. The board fills 24 significant bits of each |
| sftp | File transfer over ssh. The files tools use it, in the terminal or through WinSCP |
| SPL | Sound pressure level, in decibels relative to 20 micropascals |
| systemd | The init system of Ubuntu. The board page runs as one of its services, `board.service` |
| UAC2 | USB Audio Class 2.0, the standard the board follows, so that the kernel's own driver handles it |
| UMA-8 | The miniDSP UMA-8 v2 microphone array, the project's only sensor |
| WinSCP | A Windows file transfer program with a window. `files.ps1` opens it on the mini PC |
| XMOS XVF3000 | The processor on the board, which reads the capsules, runs the DSP firmware and speaks USB |
| xHCI, EHCI | USB 3.0 and USB 2.0 host controllers. The board sits on the mini PC's xHCI controller |

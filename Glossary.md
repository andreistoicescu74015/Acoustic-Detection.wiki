# Glossary

The terms these pages use, in alphabetical order.

| Term | Meaning here |
| --- | --- |
| A, C and Z weighting | Curves that decide how much each frequency counts in a level. A follows the ear at everyday levels and is what sound level meters show, written dB(A); C is nearly flat and used for loud, low sound; Z counts every frequency alike. The curves are those of IEC 61672 |
| AES17 | The convention, from the audio standard of that name, under which a sine that just reaches full scale reads 0 dBFS. The board site gives levels in it |
| ALSA | The Linux kernel's sound layer. `arecord`, `amixer` and `/proc/asound` belong to it; `snd-usb-audio` is its driver for USB audio devices |
| avahi | The Linux implementation of mDNS. `avahi-daemon` announces the mini PC's name on the local network |
| beamforming | Combining the signals of several microphones, delayed against each other, so that sound from one direction adds up and sound from other directions does not. The DSP firmware does it on the board |
| bin | One frequency step of a spectrum: the sample rate divided by the FFT size, 11.7 Hz at 48000 Hz and 4096 samples |
| capsule | One microphone element. The UMA-8 has seven, Knowles SPH1668LM4H, all MEMS |
| capture | The site reading a board's samples through its sound card. Each board's capture can be turned off, which frees the card for another program |
| dB SPL | A sound pressure level in decibels, the scale of a sound level meter. On the board site it is nominal: worked out from dBFS with the capsule's datasheet, dB SPL = dBFS + 123, plus what the volumes took off and the board's offset |
| dBFS | Decibels relative to digital full scale, the largest sample value. The board's samples have this scale; every reading is below 0 |
| DFU | Device Firmware Upgrade, the USB class (0xFE) for writing firmware to a device over USB. The board follows version 1.1 of the specification |
| DSP mode | The board's factory firmware: the XMOS processes the seven capsules into one mono signal. USB product id 0x001c |
| ed25519 | The signature scheme of the ssh keys the tools use, `~/.ssh/id_ed25519` |
| Fast and Slow | The two time weightings of a sound level meter, 125 ms and 1 s: how long the level takes to follow a change. The board site's integration time |
| FFT | Fast Fourier transform, which splits a stretch of samples into its frequencies. Its size, in samples, sets how fine the spectrum is and how long a stretch it needs |
| HID | Human Interface Device, the USB class of keyboards and mice. In DSP mode the board uses it to report voice activity and direction of arrival |
| I2S | A serial bus for digital audio between chips. The board's J3 header carries it |
| Leq | Equivalent continuous level: the level a steady sound would need to carry the same energy over a time, a minute on the board site |
| LVM | Logical Volume Manager, which the Ubuntu installer uses for the root file system |
| mDNS | Multicast DNS, which resolves names ending in `.local` on a local network without a DNS server |
| MEMS | Micro-electro-mechanical systems. A MEMS microphone is a capsule etched in silicon; the ones on the board have a digital PDM output |
| mini PC | The Dell OptiPlex 3020M that runs the project's software, hostname `minipc` |
| netplan | Ubuntu's network configuration: YAML files under `/etc/netplan/` that it renders for `systemd-networkd` |
| nominal | Said of the board site's dB SPL figures: they take the capsule maker's sensitivity on trust, since the gain of the board's chip is not published, until a sound level meter checks them |
| offset | A correction in dB, one per board, added to its dB SPL figures. Zero until a sound level meter measures it |
| PDM | Pulse density modulation, the one-bit stream a digital MEMS capsule sends to the processor |
| peak | The largest sample of a channel, in dB relative to full scale. Above -3 dBFS the board site's meter lamp lights |
| port | The kernel's name of a USB socket, bus and socket number, `3-4` or `3-6` on the mini PC. Since the boards have no serial number, the port is a board's name for the site and the tools |
| RAW mode | The board firmware in which every capsule is a separate channel with no processing. USB product id 0x001d. The project's mode |
| rms | Root mean square, the average power of a signal expressed as an amplitude. A level is the rms over the integration time |
| S32_LE | ALSA's name for signed 32-bit little-endian samples. The board declares 24 significant bits and fills all 32 |
| sample rate | How many samples a second each capsule gives; the board records sounds up to half of it. The board offers 11025 to 48000 Hz |
| sftp | File transfer over ssh. The files tools use it, in the terminal or through WinSCP |
| sound card | ALSA's device for one audio interface: each board is one card, named `SPK` or `SPK_1` in the order the driver bound them, which is why the site finds a board's card by its port |
| spectrogram | Spectra of the last minute stacked in time, colour for level |
| spectrum | How much of a sound sits at each frequency |
| SPL | Sound pressure level, in decibels relative to 20 micropascals |
| systemd | The init system of Ubuntu. The board site runs as one of its services, `board.service` |
| tap test | A light tap on one capsule, which reaches it first and loudest, to confirm which USB channel carries it. The board site names the channel that stood out and checks the seven capsules in turn |
| UAC2 | USB Audio Class 2.0, the standard the board follows, so that the kernel's own driver handles it |
| UMA-8 | The miniDSP UMA-8 v2 microphone array. The project has two, captured at once |
| window | The fade in and out applied to a stretch of samples before its spectrum is computed, so that a tone stays a narrow peak. Hann by default |
| WinSCP | A Windows file transfer program with a window. `files.ps1` opens it on the mini PC |
| XMOS XVF3000 | The processor on the board, which reads the capsules, runs the DSP firmware and speaks USB |
| xHCI, EHCI | USB 3.0 and USB 2.0 host controllers. The boards sit on the mini PC's xHCI controller |

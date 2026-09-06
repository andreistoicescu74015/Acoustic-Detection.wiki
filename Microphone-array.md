# Microphone array

The miniDSP UMA-8 v2 is a USB microphone array: seven MEMS capsules on a
90 mm round board, an XMOS XVF3000 processor, twelve RGB LEDs underneath,
and a mini USB port. It is a USB Audio Class 2 device, so Linux drives it
with the kernel's `snd-usb-audio` and no vendor software. The project uses
it in RAW mode, in which every capsule is one channel.

Sources: the vendor's product brief (undated; its PDF metadata says May
2018) and the user manual at revision 1.4, both in the repository under
`docs/MINIDSP UMA-8 Microphone Module MEMS USB 8 Channel/` as downloaded
from miniDSP's website, where they are public; the vendor's firmware readme
in the `drivers/` subfolder there, which git ignores; the board itself, read
on the mini PC with the commands given below; and the owner's measurement of
the board for the capsule positions and the channel order.

## Vendor specifications

| Item | Vendor figure |
| --- | --- |
| Processor | XMOS XVF3000 |
| Capsules | 7 x Knowles SPH1668LM4H, omnidirectional |
| Capsule figures | SNR 65 dB, distortion 1.6 % at 120 dB SPL |
| Sample rates | 11, 16, 32, 44.1 and 48 kHz in RAW mode (the manual also writes 11.2); 48 kHz fixed in DSP mode |
| Resolution | 24 bit |
| Board | 90 mm diameter, 14 mm high, 20 mm with the LED ring |
| Power | USB bus powered |
| LEDs | 12 RGB, bottom mounted, with a light guide |
| Headers | J2 control (UART, I2C, reset, 3.3 V), J3 I2S (five outputs, three inputs, MCLK, BCLK, LRCLK), J4 XMOS JTAG, and pads for an eighth PDM capsule (clock, data, 3.3 V, ground) |

The capsules fire upward through the board, so the side with the switches
SW1 to SW4 is the top. On I2S, MCLK is 24.576 MHz, BCLK is 64 times the
sample rate, and every line is at 3.3 V. Only I2S_OUT_0 carries a signal:
the USB playback, mixed to mono.

## The two firmware modes

The vendor ships two firmware images in the ignored `drivers/` folder,
`micArray_vf_raw_v1.3_up.bin` and `micArray_vf_spk_v1.4_up.bin`, and each
makes the board a different USB device. Either can be written over the
other: from the laptop with the `board-raw` and `board-dsp` tools ([[Tools]])
while the board is plugged into the mini PC, or with miniDSP's tool for
Windows or macOS. The manual warns that unplugging during a write can brick
the board.

RAW mode, product id 0x001d, name `micArray RAW SPK`: every capsule is a
separate channel with no processing and no gain, at any of the listed sample
rates. Eight channels: the seven capsules and the spare PDM port, which the
brief lists as having no capsule installed. The manual describes the mode as
intended for research and for developing a beamformer. This is the project's
mode.

DSP mode, product id 0x001c, name `miniDSP VocalFusion Spk (UAC2.0)`, the
factory default: the seven capsules are processed on the XMOS (beamforming,
noise reduction, automatic gain, echo cancellation) into one mono signal at
48 kHz, which the host sees on both channels of a stereo input. The board
also exposes a HID interface, bound by the kernel as `hidraw0`, that reports
voice activity and direction of arrival in a six-byte message: 0x06, 0x36, a
voice flag, the angle in two bytes, and the microphone position the sound
came from, 1 to 6 in the vendor's numbering; the manual refers to a diagram
of that numbering that it does not contain.

## What Linux sees

Read on the mini PC with `lsusb -v -d 2752:`, `cat /proc/asound/cards`,
`cat /proc/asound/<card id>/stream0`, `amixer -c <card id> contents` and
`ls /sys/class/hidraw`.

In RAW mode:

- USB 2.0 high speed, 500 mA declared, vendor 0x2752, product 0x001d,
  device release 1.12. Four interfaces: audio control, audio streaming out
  (playback), audio streaming in (capture), and device firmware update,
  class 0xFE. No HID interface.
- Capture: 8 channels, format S32_LE with 24 significant bits, at 11025,
  12000, 16000, 32000, 44100 and 48000 Hz. The 12000 Hz rate is reported by
  the board and not listed by the vendor.
- Playback: 2 channels, 24 bit in S32_LE or 16 bit in S16_LE, same rates.
- Both endpoints are asynchronous. The board is the clock master and the host
  follows it through implicit feedback. A read-only control named "miniDSP
  Internal Clock Validity" reads on.
- Mixer controls: "Mic Capture Volume" per channel, 0 to 127 mapping to
  -127 dB to 0 dB, 127 being the value found on the board; "Mic Capture
  Switch" per channel; and a volume and a switch for playback, named after
  the device.
- The board declares no channel positions (bmChannelConfig 0), so
  `snd-usb-audio` labels the eight channels with its fallback names FL FR FC
  LFE RL RR FLC FRC. They say nothing about which capsule is which.
- The ALSA card id is `SPK`, so `hw:SPK` addresses the board whatever its
  card index, which changes between boots.
- A recording opens as a normal user in the `audio` group:
  `arecord -D hw:SPK -d 1 -f S32_LE -c 8 -r 48000 test.wav`.

In DSP mode:

- Vendor 0x2752, product 0x001c, device release 1.14. Five interfaces: audio
  control, playback, capture, device firmware update, and HID.
- Capture: 2 channels, S16_LE, 48 kHz only, where the manual says 24 bit.
  Playback: 2 channels, 24 or 16 bit, 48 kHz.
- The ALSA card id is `SpkUAC20`.

## The DFU interface

In both modes the board carries a DFU interface (class 0xFE, subclass 1,
protocol 1, named "miniDSP DFU"): DFU version 1.10, transfer size 64 bytes,
upload and download supported, manifestation tolerant, detach timeout
250 ms, and the "will detach" bit clear.

- The board reports two USB configurations, both with configuration value 1
  and the same interfaces. `dfu-util` lists the board twice because of it and
  refuses to act on a device it counts twice.
- The standard DFU detach request followed by a bus reset does not put the
  board into DFU mode; it stops answering control requests and, after a port
  reset, stops enumerating, until it is unplugged and plugged in again.
- XMOS's own class requests to the DFU interface work: 0xF2 reboots the
  board into DFU mode, where it enumerates with the same ids, one
  configuration and a single DFU interface (number 0, protocol 2) in state
  dfuIDLE; 0xF3 reboots it back into normal mode. Between them, a DFU 1.1
  download of 64-byte blocks with a status poll after each and a zero-length
  block to end it writes the image. This is what the firmware client in
  `tools/minipc/remote/flash.py` does ([[Tools]], section board-dsp and
  board-raw).

## Capsule positions

Measured on the board by the owner. Seen from the side the capsules fire out
of, with the USB socket at six o'clock. Bearings run clockwise from twelve
o'clock, which is 0 degrees. mic0 is at the centre; the other six sit on a
circle of radius 43.5 mm, one every 60 degrees, none of them at twelve
o'clock. Each capsule fires through a hole of 1 mm diameter in the board.
x points to three o'clock, y to twelve o'clock.

| Capsule | Bearing | x (mm) | y (mm) | USB channel |
| --- | --- | --- | --- | --- |
| mic0 | centre | 0.00 | 0.00 | 1 |
| mic1 | 90 | 43.50 | 0.00 | 2 |
| mic2 | 150 | 21.75 | -37.67 | 3 |
| mic3 | 210 | -21.75 | -37.67 | 4 |
| mic4 | 270 | -43.50 | 0.00 | 5 |
| mic5 | 330 | -21.75 | 37.67 | 6 |
| mic6 | 30 | 21.75 | 37.67 | 7 |
| spare PDM port | | | | 8 |

Distance between neighbouring outer capsules: 43.5 mm. Distance across the
circle: 87 mm. The channel column is the order the owner gave; the tap test
that confirms it on this board is not done.

    0 deg
        mic5 . . . mic6           330 and 30 deg
     mic4 . . mic0 . . mic1       270 and 90 deg
        mic3 . . . mic2           210 and 150 deg
             USB

## Not in the vendor documents

- The positions of the seven capsules. The drawings give the 90 mm diameter
  and the positions of the headers and the USB port, not the capsules; the
  measured values are above.
- Which USB channel carries which capsule. The order above is the owner's;
  a tap on each capsule while recording confirms it, and the spare port's
  channel is the one that carries no signal.
- The scale from digital full scale to sound pressure. The capsule's
  datasheet (Knowles SPH1668LM4H, not in the repository) gives its
  sensitivity; the gain the XMOS applies between the PDM stream and the USB
  samples is not published.

The behaviour of the DFU interface, above, is not in the vendor documents
either. [[Findings]] collects these with what was learned on the Linux side.

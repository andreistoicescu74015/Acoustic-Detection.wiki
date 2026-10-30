# Microphone array

A USB microphone array: seven MEMS capsules on a 90 mm round board, an XMOS
XVF3000 processor, twelve RGB LEDs underneath, and a mini USB port. It is a
USB Audio Class 2 device, so Linux drives it with the kernel's `snd-usb-audio`
and no vendor software.

Sources: the vendor's product brief (undated; its PDF metadata says May 2018)
and the user manual at revision 1.4, both in
`docs/MINIDSP UMA-8 Microphone Module MEMS USB 8 Channel/` as downloaded from
miniDSP's website, where they are public; the vendor's
firmware readme in the `drivers/` subfolder there, which git ignores; the
boards themselves, the project has two, read on the mini PC with the
commands given below; the owner's measurement of one board for the
capsule positions and the channel order; and, cited where they are used,
the capsule datasheet, the application notes on digital microphone
sensitivity, XMOS's library sources and documentation, ODAS's
configuration for the board and the vendor's forum.

## Vendor specifications

| Item | Vendor figure |
| --- | --- |
| Processor | XMOS XVF3000, an xCORE-200 part (16 logical cores on two tiles, 512 kB SRAM, 2 MB internal flash, TQ128 package, the feature set of the XUF216-512), since discontinued by XMOS for the XVF3800; the manual also writes XVSM3000 |
| Capsules | 7 x Knowles SPH1668LM4H, omnidirectional |
| Capsule figures | SNR 65 dB, distortion 1.6 % at 120 dB SPL |
| Sample rates | 11, 16, 32, 44.1 and 48 kHz in RAW mode (the manual also writes 11.2); 48 kHz fixed in DSP mode |
| Resolution | 24 bit |
| Board | 90 mm diameter, 14 mm high, 20 mm with the LED ring |
| Power | USB bus powered |
| LEDs | 12 RGB, bottom mounted, with a light guide (the product web page says 11) |
| Headers | J2 control (UART, I2C, reset, 3.3 V), J3 I2S (five outputs, three inputs, MCLK, BCLK, LRCLK), J4 XMOS JTAG, and pads for an eighth PDM capsule (clock, data, 3.3 V, ground) near the centre of the bottom side, "the spare PDM port in the center" in the brief |

The capsules fire upward through the board, so the side with the switches SW1
to SW4 is the top. On I2S, MCLK is 24.576 MHz, BCLK is 64 times the sample
rate, and every line is at 3.3 V. Only I2S_OUT_0 carries a signal: the USB
playback, mixed to mono.

## Firmware modes

The vendor ships two firmware images in the ignored `drivers/` folder,
`micArray_vf_raw_v1.3_up.bin` and `micArray_vf_spk_v1.4_up.bin`, and each
makes the board a different USB device. Either can be written over the
other, from the mini PC with `tools/minipc/board-raw.sh` and `board-dsp.sh`
([[Tools]]) or with miniDSP's tool for Windows or macOS. The
manual warns that unplugging during a write can brick the board. The project
uses RAW mode.

RAW mode, product id 0x001d, name `micArray RAW SPK`: every capsule is a
separate channel with no processing and no gain, at any of the listed sample
rates. Eight channels: the seven capsules and the spare PDM port, which the
brief lists as having no capsule installed. The manual describes the mode as
intended for research and for developing a beamformer.

DSP mode, product id 0x001c, name `miniDSP VocalFusion Spk (UAC2.0)`, the
factory default: the seven capsules are processed on the XMOS (beamforming,
noise reduction, automatic gain, echo cancellation) into one mono signal at
48 kHz, which the host sees on both channels of a stereo input. The board
also exposes a HID interface, bound by the kernel as `hidraw0`, that reports
voice activity and direction of arrival in a six-byte message: 0x06, 0x36, a
voice flag, the angle in two bytes, and the microphone position the sound
came from, 1 to 6 in the vendor's numbering; the manual refers to a diagram
of that numbering that it does not contain.

## What the board reports

Read on the mini PC with `lsusb -v -d 2752:`, `cat /proc/asound/cards`,
`cat /proc/asound/<card id>/stream0`, `amixer -c <card id> contents`,
`ls /sys/class/hidraw` and `ls /sys/bus/usb/devices/`.

In both modes:

- No serial number: `lsusb -v` shows `iSerial 0` and
  `/sys/bus/usb/devices/<port>/serial` is empty, on both boards. Two boards
  are told apart only by the USB port each sits on, which the kernel names
  after the bus and the socket, `3-4` and `3-6` on the mini PC, and keeps
  across reboots and replugs into the same socket. The site and the firmware
  tools name a board by that port.

In RAW mode:

- USB 2.0 high speed, 500 mA declared, vendor 0x2752, product 0x001d,
  device release 1.12. Four interfaces: audio control, audio streaming out
  (playback), audio streaming in (capture), and device firmware update,
  class 0xFE. No HID interface.
- Capture: 8 channels, format S32_LE with 24 significant bits declared, at
  11025, 12000, 16000, 32000, 44100 and 48000 Hz. The 12000 Hz rate is
  reported by the board and not listed by the vendor. The driver accepts no
  other channel count: `arecord -c 7` answers "Channels count non
  available". The samples use all 32 bits, the low byte is not zero, so the
  full scale of a sample is 2^31 and not 2^23. Channel 8, the spare port,
  reads exactly zero.
- Playback: 2 channels, 24 bit in S32_LE or 16 bit in S16_LE, same rates.
- Both endpoints are asynchronous. The board is the clock master and the host
  follows it through implicit feedback. A read-only control named "miniDSP
  Internal Clock Validity" reads on.
- Mixer controls: "Mic Capture Volume" twice, one control with eight values,
  one per channel, and one with index 1 and a single value that acts on
  every channel, the master; both run 0 to 127, and both read 127 as found
  on the board. The board's descriptor declares the range -127 dB to 0 dB
  in steps of 1 dB (USB Audio Class 2 counts volume in units of 1/256 dB,
  release 2.0 section 5.2.5.7.2, so MIN 0x8100, MAX 0, RES 0x100), and
  `amixer -c SPK contents` shows it as `dBminmax-min=-127.00dB,max=0.00dB`
  over the 128 values, so the ALSA scale is the descriptor's, not an
  approximation. "Mic Capture Switch" in the same two forms, all on as
  found. A volume and a switch for playback, named after the device. The
  capture controls act on the samples inside the board: 100 on one channel
  lowers that channel by 27 dB, 100 on the master lowers every channel by
  29 dB, about 1 dB a step; a switch off makes its channel exactly zero. In
  XMOS's USB Audio framework, on which such firmware is built, the volume
  is a multiplier applied in the chip, unity at 0 dB and attenuation only
  (`lib_xua`, `decouple.xc` and `xua_ep0_uacreqs.xc`,
  https://github.com/xmos/lib_xua). `amixer -c SPK cset numid=<id> <values>`
  sets a control.
- The board declares no channel positions (bmChannelConfig 0), so
  `snd-usb-audio` labels the eight channels with its fallback names FL FR FC
  LFE RL RR FLC FRC. They say nothing about which capsule is which.
- The ALSA card id is `SPK` for the first RAW board the driver binds and
  `SPK_1` for the second, in the order they enumerated and not in port
  order: on the mini PC the board at `3-6` holds `SPK_1` at card index 1 and
  the board at `3-4` holds `SPK` at index 3. Neither the id nor the index is
  tied to a board, so a given board is addressed through its port: `ls
  /sys/bus/usb/devices/3-4/3-4:1.0/sound/` prints `card3`, and `hw:3` is
  that board; `ls -l /dev/snd/by-path/` holds the same links by port. The
  site does this.
- A recording opens as a normal user in the `audio` group:
  `arecord -D hw:SPK -d 1 -f S32_LE -c 8 -r 48000 test.wav`, or `hw:SPK_1`
  for the other board.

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
  block to end it writes the image. This is what `tools/minipc/remote/flash.py`
  does.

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
circle: 87 mm. The channel column was confirmed on both boards by the tap
test: a tap on each capsule while the board site showed the channels raised
the channel listed for it, and on the second board the site's check of the
channel order, which asks for the seven capsules in turn, found all seven
in order.

Other sources agree with the radius to within a millimetre. ODAS, the
Introlab sound localisation software, ships a configuration for this board
(`config/odaslive/minidsp.cfg`,
https://github.com/introlab/odas/blob/master/config/odaslive/minidsp.cfg)
that places the six outer capsules 43 mm from the centre, 0.043 m on the
axes and 0.037 and 0.021 m off them, in the plane of the board, and maps
channels 1 to 7 as the centre followed by the ring in one turn; it leaves
channel 8 out. The vendor's bottom-view drawing, measured against its 90 mm
outline, puts the six capsules at about 42.7 mm, at 30, 90, 150, 210, 270
and 330 degrees from the USB axis. One paper that used the board (Pujol,
Bavu and Garcia, BeamLearning, https://arxiv.org/abs/2104.13347) writes "a
8 cm diameter circle", a rounding. No published source says which USB
channel carries which capsule: the manual's direction-of-arrival message
refers to a diagram the manual does not contain, and a question about the
mapping on the vendor's forum
(https://www.minidsp.com/community/threads/unable-to-get-raw-mode-firmware-uma-8-microphone.15267/)
got no answer; the tap test above is the only record.

Neighbouring capsules are 43.5 mm apart, half a wavelength at 3.94 kHz
(343 m/s at 20 °C, 7.15 mm per sample at 48 kHz). That is the spatial
sampling limit for a pair: above it the phase difference between the two
fits more than one direction (McCowan, Microphone Arrays: A Tutorial, 2001,
section 1.4.2, https://www.aplu.ch/home/download/microphone_array.pdf).
For a ring with unequal spacings the ambiguity is partial, raised
sidelobes rather than a second solution (Dmochowski, Benesty and Affes, On
Spatial Aliasing in Microphone Arrays, IEEE Transactions on Signal
Processing 57(4), 2009). This bounds a later stage, not the levels.

![The board seen from the capsule side: the seven capsules with their names and USB channels, the bearings on a ring around the board, the USB socket at six o'clock, and the spare port as channel 8](https://github.com/andreistoicescu74015/Acoustic-Detection/raw/main/web/board.svg)

The drawing is `web/board.svg`, the one the board site colours by level.

    0 deg
        mic5 . . . mic6           330 and 30 deg
     mic4 . . mic0 . . mic1       270 and 90 deg
        mic3 . . . mic2           210 and 150 deg
             USB

## From digital full scale to sound pressure

The samples are 32-bit integers, so full scale is 2^31 (section What the
board reports). A peak is given in dB relative to 2^31. A level, the rms
over an integration time, is given in dBFS with the convention of AES17,
under which a sine that reaches full scale reads 0 dBFS: the level is
20 log10(rms x sqrt(2) / 2^31). A figure read from a 24-bit right-justified
integer instead would be 48.16 dB off; the samples are not that.

The capsule datasheet (Knowles SPH1668LM4H-1, revision A of 4 March 2015,
14 sheets, at
https://mm.digikey.com/Volume0/opasdata/d220001/medias/docus/1187/SPH1668LM4H-1_Rev_A.pdf)
gives, in performance mode, test conditions a 2.4 MHz clock and 1.8 V
unless the row says otherwise:

| Figure | Value |
| --- | --- |
| Sensitivity, 1 kHz tone at 94 dB SPL | -29 dBFS typical, -30 to -28 across parts, the one acoustic figure marked "100% tested" |
| Signal to noise ratio, A-weighted, at a 3.072 MHz clock | 65.5 dB; the self-noise, 94 − 65.5 = 28.5 dB(A) SPL, is derived, the datasheet states no noise figure |
| Distortion | 0.1 % at 94 dB SPL, 1.6 % at 120 dB SPL |
| Acoustic overload point, 10 % distortion | 122 dB SPL |
| Frequency response | a typical curve only, normalised at 1 kHz: about −2 dB at 100 Hz, flat from 300 Hz, +0.5 dB at 10 kHz; nothing above 10 kHz and no tolerance mask |
| Clock | performance mode 1.024 to 2.475 MHz and 3.072 to 4.8 MHz; low-power mode 351 to 815 kHz; sleep below 250 kHz |
| Output | single-bit PDM, half-cycle, on the rising or the falling clock edge by the SELECT pin; increasing sound gives an increasing density of ones |

The sensitivity of a digital capsule is peak referenced. Knowles' note
AN12, Digital Mapping to the Analog Domain
(https://seltech-intl.com/knowles/microphone%20mems/application%20notes/AN-12%20Digital%20mapping%20to%20the%20Analog%20domain.pdf),
draws full scale as the sine whose peak reaches the top bit and maps a
−26 dBFS sensitivity to the peak code 0x066A49 of a 24-bit word, without
using the words peak or rms. Analog Devices' AN-1112, Microphone
Specifications Explained, revision A (Jerad Lewis, 2012,
https://www.mouser.com/pdfDocs/AN-1112-v11-2.pdf), spells it out: "Because
the 0 dBFS reference used for a digital microphone's sensitivity is a peak
level, the resulting sensitivity specification is also a peak level. For
example, the ADMP521's −26 dBFS sensitivity means that its output will be
−26 dBFS peak with a 94 dB SPL rms input signal. The rms output level for
this input signal will be −29 dBFS." For this capsule a 94 dB SPL tone is
a sine of -29 dBFS peak, which is -29 dBFS in the AES17 convention above
(AES17 and IEC 61606-3 define 0 dBFS as the rms of a full-scale sine, so a
full-scale square wave reads +3 dBFS), so the capsule's own scale is

    dB SPL = dBFS + 123

for any waveform, with full scale at 123 dB SPL, one decibel above the
overload point.

Between the capsule and the USB samples sits the XMOS decimator, and its
gain is not published. The manual says RAW mode outputs the signal "without
any digital gain (typically applied in 2ch DSP mode)". XMOS's library for
this processor, lib_mic_array for xCORE-200, versions 3.1.1 to 4.6.0 (the
last for this chip; version 5 is for xcore.ai), scales its three
decimation filters so that they cannot overflow, which leaves the passband
6.27 dB below full scale at 48 kHz and about 6.5 dB at the lower rates.
The library provides a fixed-point multiplier that restores unity,
`FIR_COMPENSATOR_DIV_2 = 276212818` in 5.27 format, that is 2.058 or
+6.27 dB, at 48 kHz (`lib_mic_array/src/fir/fir_coefs.h` at tag v4.6.0,
https://github.com/xmos/lib_mic_array), and its documentation says "The
gain is corrected so that a maximum signal on the PDM microphone
corresponds to a maximum signal on the PCM signal" and "To apply a unity
gain set to 0"; the application sets the field, there is no default in
the library, and XMOS's own reference code sets it at every rate
(application note AN00220 and the PDM path of the USB Audio framework,
`lib_xua/src/core/pdm_mics/pdm_mic.xc`). A build may also shift the
samples by whole bits, 6.02 dB each, through `MIC_ARRAY_FIXED_GAIN`.
Which of these miniDSP's RAW build does is not published. In 2018 the
vendor's staff wrote on its forum that "the multichannel mode does have
lower gain but that's because it's not using DSP", without a number
(https://www.minidsp.com/community/threads/uma-8-microphone-level-too-quiet.14174/).
The one report with a measurement, unanswered
(https://www.minidsp.com/community/threads/uma-8-digital-gain-value-in-raw-mode.22469/),
presented about 110 dB SPL, computed about 93 dB from the samples with the
datasheet sensitivity and asked whether the firmware shifts them three
bits or loses gain in the decimation. The relation on this board is
therefore

    dB SPL = dBFS + 123 + offset

with the offset unknown: zero if the firmware compensates the filters as
XMOS's reference code does, 6.3 dB if it leaves them uncompensated at
48 kHz, 18.1 dB for a shift of three bits; the forum's 17 dB matches none
of these exactly. Until the offset is measured, a dB SPL figure computed
from this board is nominal and is marked as such wherever it is printed.

The offset is measured with a sound level meter next to the board and a
steady sound: the meter's reading minus the level computed from the
samples is the offset. A class 2 meter is within 1.4 dB at 1 kHz (IEC
61672-1). The project has none yet, so the board site uses the nominal
scale with every board's offset at zero.

A calibrator's coupler, a 94 dB SPL tone in a half-inch cavity, does not
seal against a capsule that fires through a 1 mm hole in a board; the
published ways around it build a fixture around the capsule.

## Not in the vendor documents

- The positions of the seven capsules. The drawings give the 90 mm diameter
  and the positions of the headers and the USB port, not the capsules; the
  measured values are above.
- Which USB channel carries which capsule. The order above was confirmed
  by the tap test on both boards; the spare port's channel is the one that
  carries no signal.
- A serial number. The boards report none, so two are told apart by their
  USB ports; section What the board reports.
- The gain the XMOS applies between the capsules' PDM streams and the USB
  samples, which is the one unknown between a sample and a sound pressure;
  section From digital full scale to sound pressure.
- The clock of the capsules. XMOS's library clocks them at 3.072 MHz for
  the 48 kHz family, the 24.576 MHz master clock divided by 8, and
  decimates by 64 (application note AN00220 and the lib_mic_array README);
  the board's master clock is 24.576 MHz and the capsule accepts 3.072 to
  4.8 MHz, so 3.072 MHz is the likely value, unstated.

[[Findings]] collects these with what was learned on the Linux side.

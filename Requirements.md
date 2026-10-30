# Requirements

## Purpose

The project is academic work in acoustic detection, and its subject is the
detection of drones by their sound. It is built on two microphone arrays,
both miniDSP UMA-8 v2, plugged into one Linux computer, a Dell OptiPlex
3020M referred to as the mini PC; the first stages look at each board on
its own. The deliverable is the repository: hardware
knowledge, tools, procedures and, in later stages, the software that
processes sound. A stage holds about ten requirements.

## Stage 1, hardware and access

Stage 1 is complete when every requirement below is done. The board is used
in RAW mode, which gives the seven capsules as separate channels; DSP mode is
available through R9.

| Id | Requirement | Status |
| --- | --- | --- |
| R1 | The board is documented from the vendor material and from what it reports over USB | Done: [[Microphone array]] |
| R2 | The mini PC is documented: hardware, operating system, network, access | Done: [[Mini PC]] |
| R3 | The mini PC has a name on the local network, `minipc.local`, so that a browser on that network reaches it as `http://minipc.local/` | Done: avahi announces the name over IPv4; [[Mini PC]], step The name |
| R4 | Console tool: a shell on the mini PC from the laptop | Done: `tools/minipc/console.sh`, `console.ps1` |
| R5 | Files tool: the mini PC's file system from the laptop | Done: `tools/minipc/files.sh`, `files.ps1` |
| R6 | WiFi tool: which network the mini PC is on, the networks in range, connect to one with its password, forget one | Done: `tools/minipc/wifi.sh`, `wifi.ps1`; two paths untested, see [[Tools]] |
| R7 | The board works over USB: the kernel driver binds it and the normal account records from it | Done: [[Microphone array]], section What the board reports; [[Mini PC]], step The board |
| R8 | Web page: one page at `http://minipc.local/` that says whether the board is connected, and nothing else | Done: [[Board site]] |
| R9 | Firmware tools: one puts the board into DSP mode, one into RAW mode, from the laptop | Done: `tools/minipc/board-dsp.sh`, `board-raw.sh` and their `.ps1` versions; [[Tools]] |
| R10 | Access from any computer: one command creates that computer's ssh key and authorises it on the mini PC, so the tools work there | Done: `tools/minipc/key.sh`, `key.ps1`; [[Mini PC]], step Access |

## Constraints

- Documentation lives in `docs/`; the only Markdown file outside it is the
  `README.md` at the root. Each script carries a header comment naming the
  page that explains it. Pages describe what exists; git holds the history.
- The repository will be published under the MIT licence in `LICENSE`, which
  covers the project's own files. No tracked file holds a secret or vendor
  property: `docs/private/` and the vendor `drivers/` folder are excluded by
  `.gitignore`. The vendor's product brief and user manual are tracked; they
  are miniDSP's public documents.
- Text, code and any interface are English.
- The network is IPv4 only: the mini PC has no IPv6 address, the name is
  announced with an IPv4 record only, the page and ssh bind IPv4.
- The owner decides when a stage is closed; a stage closes with a commit.
- What is installed on the mini PC beyond the installer's baseline is
  recorded in [[Mini PC]].

## Stage 2, the raw signal

Stage 2 is complete when every requirement below is done. It covers the
boards in RAW mode only, each on its own. At its end a browser on the local
network shows what the seven capsules of either board hear, in the digital
scale and in sound pressure, whether the two boards read alike, and every
setting the boards and the driver offer is adjustable from that site and
explained on it. Deciding that a sound is heard, and where it
comes from, is stage 3; nothing in stage 2 decides it. Recording sound to
files, and the board's playback path, are outside stage 2.

| Id | Requirement | Status |
| --- | --- | --- |
| R11 | Capture: a service on the mini PC reads the eight channels of the board continuously, at the sample rate chosen on the site, and serves the site at `http://minipc.local/`. The site still says whether the board is connected and with which firmware; with the DSP firmware it names the tool that writes the RAW firmware and shows nothing else | Done: `web/board.py`; [[Board site]] |
| R12 | Drawing: the site draws the board as seen from the capsule side, USB socket at six o'clock, with the seven capsules at their measured positions, each labelled with its name, its USB channel and its level and coloured by its live level, the bearings marked on a ring around the board; the eighth channel, the spare port, is drawn beside the board. The drawing is one SVG file, used by the site and shown in [[Microphone array]] | Done: `web/board.svg`, shown in [[Microphone array]], section Capsule positions |
| R13 | Levels: for every channel, the level over the integration time (rms) and the peak, in dBFS and in dB SPL, refreshed several times a second. The dB SPL figure accounts for the capture volume, so that turning the volume down does not read as a quieter room | Done: [[Board site]], section The figures |
| R14 | Spectrum: the spectrum of one chosen channel, from 0 Hz to half the sample rate, in dB relative to full scale, with the FFT size, the window and the averaging as settings | Done: [[Board site]], section The figures |
| R15 | Board settings: every control the board offers in RAW mode is on the site with its value read from the board, adjustable, and with an explanation of what it does and what changing it means: the sample rate (11025, 12000, 16000, 32000, 44100 or 48000 Hz), the capture volume per channel and master (0 to 127, about 1 dB a step, 127 being 0 dB), the capture switch per channel and master, with a reset of a board's controls to the values it comes with. Each board's capture can be turned off, which frees its sound card for another program while the site keeps its controls. The site states what cannot change: eight channels, S32_LE, and the playback path | Done: the site's section Settings, each setting with a plain explanation naming its default, a figure at its value and the detail behind "More"; [[Board site]] |
| R16 | Processing settings: the weighting (Z, A or C), the integration time (125 ms, 1 s, or a value), the FFT size, window and averaging of R14, and the offset of R17, each with an explanation. The site's own settings survive a restart of the service; the board's settings are read from the board | Done: the site's section Settings, as R15; [[Board site]] |
| R17 | The scale: [[Microphone array]] states the relation between dBFS and dB SPL on this board: the reference of the samples, the capsule sensitivity from its datasheet, and what is assumed about the path through the XMOS. The site shows dB SPL through that nominal relation and says it is not calibrated. The offset of this board is a setting that stays at zero until a sound level meter measures it, which is not part of stage 2 | Done: [[Microphone array]], section From digital full scale to sound pressure, the note dB SPL of the site's section Board and the offset in Settings; the offset is zero, unmeasured |
| R18 | Channel order: the tap test done through the drawing, a tap on each capsule lighting its channel, confirms which USB channel carries which capsule; the site asks for the seven capsules in turn and says whether each answered on its expected channel; [[Microphone array]] records the result and drops the words "as stated" | Done on both boards: on the first the owner tapped each capsule and the expected channel stood out, on the second the site's Check the channel order, in section Board, answered all seven in order; [[Microphone array]], section Capsule positions |
| R19 | Documentation: [[Board site]] describes the site, its sections, its settings and their explanations, how it works and how it is installed; [[Repository]] lists the new files; what the site explains and what the pages say agree | Done: [[Board site]], [[Repository]] |
| R20 | Organisation: one site with a navigation and five sections, usable on a laptop and on a phone and readable by someone new to acoustics: each section opens with one sentence on what it is for, each note and each setting starts in plain words, each setting lives in one place, Settings, with its default named at its control and the board's answer beside it, and a section whose board is not capturing says why. Board: the sentence of R11, the drawing of R12 with the tap test of R18 under it, a meter bridge and the levels of R13 with each capsule's position, input and peak, with a note on the nominal dB SPL scale of R17. Levels: sixty seconds of level per capsule with Leq. Spectrum: R14 with the other channels behind it, a spectrogram of the last 60 s and the waveform of the last 25 ms. Compare: R22. Settings: R15 and R16, grouped by the boards they act on, both or the one shown, each with its explanation, and the facts read from the boards and the service. The meters, the charts and the level tables show the seven capsules; the spare port, channel 8, appears where it is a control or a fact: Settings and the drawing. Later stages add sections, they do not reshape these | Done: [[Board site]], section What it shows; every note opens in plain words with its detail behind "More" |
| R21 | Two boards: with both boards plugged in, the site names each by the USB port it sits on, since the boards carry no serial number, captures from every board with the RAW firmware at once and addresses each sound card through its port, whatever ALSA named the card; the header chooses the board the sections show; the firmware tools take the port of the board to write, or list the boards and ask | Done: `web/board.py`, the site's header and section Settings; `tools/minipc/remote/flash.py`; [[Microphone array]], section What the board reports |
| R22 | Compare: a seventh section shows every capturing board side by side, the meter bridge of each, the level and Leq per capsule of each with their differences and the mean difference over the seven capsules, the mean difference over the last 60 s as a chart against the capsules' tolerance, and the spectrum of the chosen channel of every board on one chart, with notes on what the boards must share for the figures to agree; the sample rate and the processing settings are shared by the boards, the capture volumes, the switches and the scale offset are each board's own | Done: the site's section Compare; [[Board site]] |
| R23 | Listen: one channel of the board shown can be heard in the browser, with a gain of 0 to 80 dB and a limiter that keeps a loud sound from clipping, from a stream of the samples the service serves at the capture rate; the browser plays it, nothing is recorded and the board's own playback path stays unused. On a phone the site keeps every section reachable, its tables readable with the essential columns first, its controls large enough for a finger, and its chart readouts under a finger as under a mouse | Done: the header's Listen; [[Board site]], sections What it shows and On a phone |

Constraints of stage 2:

- The site runs on the mini PC as the `board` service on port 80 and
  replaces the stage 1 page, whose sentence it keeps as its first line.
- Python 3 with the standard library and `python3-numpy` from Ubuntu's
  repositories; capture through ALSA. The browser side is HTML, CSS and
  JavaScript kept in the repository, with no framework, no build step and no
  resource fetched from the internet, so the site works on an isolated
  network. The look is the project's own and stays plain and legible.
- The site never writes firmware; `tools/minipc/board-raw.sh` and
  `board-dsp.sh` do.
- The browser side uses the web platform as the browsers ship it (popovers,
  dialogs, container queries, pointer events, Web Audio, view transitions),
  with a fallback where a browser lacks one, and no library.
- The site opens the sound card of every board it captures; a recording
  with `arecord` from such a board fails with the device busy. The site
  says how to turn that board's capture off for the recording, while the
  other board stays captured.

## Stage 3

Not defined. It starts when stage 2 is closed with a commit, and it decides
how the project tells a drone's sound from the rest and where it comes
from. Open before it: recording sound to files on the mini PC, the
calibration of the scale against a sound level meter, planned for a later
stage when a meter is available, and a common time base for the two
boards, whose streams run on their own clocks.

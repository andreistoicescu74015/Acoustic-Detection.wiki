# Board site

One site at `http://minipc.local/` that shows what the UMA-8 boards hear,
each on its own and side by side, and holds every setting the boards offer
in RAW mode. Source in `web/`.

## What it shows

The site is written for a reader new to acoustics. Each section opens with
one sentence on what it is for; every note and every setting starts with a
few sentences in plain words and keeps its numbers, formulas and standards
behind a "More" fold; every setting lives in one place, Settings, and the
other sections name the current value with a link there. A channel is
always written with its capsule, "ch 2 · mic1", since channel N carries
mic N−1. A volume reads "127 · full" or "100 · −27 dB", signed figures take
a true minus sign, and a level carries its unit, dBFS or dB SPL.

The header carries one button per miniDSP board on the USB bus, named by
its port, "USB 3-4", "USB 3-6", the board the sections show marked; the
choice is kept in the browser. A button carries a dot, green while the
board captures, grey while its capture is off, amber otherwise, and when
the board does not capture, its state in a word: "USB 3-6 · off", "· DSP",
"· busy", "· error", "· starting", "· no card". Beside the buttons one
short sentence: "Both boards capturing at 48000 Hz." while all is well, and
otherwise the boards that capture followed by each board with a problem in
a few words, "USB 3-6: capture off."; with no board, "No UMA-8 board is
plugged in." Three buttons follow: Freeze, which stops the display while
the captures and the histories go on; Listen, which opens a panel to hear
one microphone of the board shown in the browser, with the channel, a gain
of 0 to 80 dB (30 by default) and Start; and Theme, which cycles the
system's choice, dark and light.

Under the header, at every width, a banner appears while the stream is
lost ("Lost contact with the mini PC at 14:03:12; reconnecting. The figures
shown are from that moment.", the page dimmed) or the display is frozen
("Display frozen at 14:03:12. The boards go on capturing and the minute
figures go on collecting.", with Resume).

When the board shown does not capture, Board, Levels and Spectrum show,
under their first sentence, a state line in place of their content, and
Settings shows the same line above the board's own settings: "USB 3-6's
capture is off, so nothing is measured on it; its sound card is free for
another program." with a button that turns the capture back on; "USB 3-6
has the DSP firmware, which mixes its microphones into one; this site needs
the RAW firmware, which keeps them apart. To switch, run
tools/minipc/board-raw.sh 3-6 on the laptop."; the sound card busy, with
the likely cause; a failed capture, with arecord's message; the board found
before its sound card; the capture starting; and with no board, "No UMA-8
board is plugged in. Plug one into a USB socket of the mini PC; it appears
here within a second."

Five sections, chosen from the menu or with the keys 1 to 5; Compare shows
every board, the others the board chosen in the header, whose port their
titles carry. Each has its content on the left and its notes on the right,
stacked on a narrow screen; Settings is one column. The meters, the charts
and the level tables show the seven capsules; channel 8, the spare port,
has its box in the drawing and its row in Settings:

- Board: the drawing of the board seen from the capsule side, USB socket at
  six o'clock, with a ring marked 0°, 90°, 180° and 270°, each capsule at
  its measured position in its channel's colour for the theme, captioned
  with its name, its channel and its level in dB SPL, glowing with its
  level; a click on a capsule makes it the channel of the spectrum. Under
  the drawing the tap test: the last channel a tap stood out on and how
  long ago, and Check the channel order, which asks for mic0 to mic6 in
  turn and says for each whether it answered on its expected channel, and
  at the end "All seven in order on USB 3-6" or which capsules answered
  elsewhere; the result stays in the browser until the page reloads. Beside
  the drawing the meter bridge, seven vertical meters with a dBFS scale on
  the left and on the right a dB SPL scale marked with three everyday
  levels, 30 quiet, 60 talk and 80 street, faint across the bars; a held
  peak tick and a dot that turns red above −3 dBFS. The dB SPL scale is
  drawn while the seven capsules share one volume; with different volumes a
  sentence says it is left out. Under them a line naming the weighting and
  the integration time and a table: ch · mic, its position as a clock face
  (centre, 3 o'clock, ...), its level in dB SPL and in dBFS, its peak and
  its input (full, the turn-down in dB, or off), the row of the spectrum's
  channel marked "in Spectrum"; a click on a row chooses that channel. The
  notes explain the drawing, the meters (what a decibel is, why dBFS is
  negative), dB SPL and why it is called nominal, the positions, the
  channel order and the tap test.
- Levels: a line naming the weighting and the integration time with a
  link to Settings; sixty seconds of block levels in dB SPL, one small chart
  per capsule on a shared scale ("each row 25 to 45 dB SPL"), with the last
  value at the line's end and a hover readout; a table of the level and the
  Leq per capsule in dB SPL and in dBFS, the Leq headed "Leq, 12 s so far"
  until a minute is in; a button that downloads a JSON snapshot of the
  state, the levels, the spectrum and the history. The note on Leq carries
  an example minute with its Leq drawn on it.
- Spectrum: the spectrum of one chosen channel, with the frequency axis
  "like the ear (log)" or "even in Hz (linear)", a range of 0 to −100 dB
  down to 0 to −160 dB, the strongest frequency marked and named, a hover
  readout, and the other switched-on channels behind it when asked, with a
  legend that hides or shows each; a line giving the channel, the detail in
  Hz, the stretch of sound used, the window and the averaging, with a link
  to Settings; a button that downloads the spectrum as CSV; a spectrogram of
  the last 60 s of that channel with its colour scale, which says how much
  of the minute it holds while it fills; the waveform of the last 25 ms of
  every capsule as a min and max envelope, with a vertical scale from full
  scale down to −80 dBFS.
- Compare: both capturing boards side by side. First the verdict, "The
  boards agree." or "The boards differ.", then the mean difference of their
  Leq over the seven capsules and the largest per-microphone difference,
  against the capsules' tolerance of 2 dB, and in the first minute how many
  seconds are in. With fewer than two boards capturing the section shows
  only why: the other board's capture off, with a button that turns it on,
  its problem, or a single board plugged in. Then the meter bridge of each
  board, captioned with its line style; a table with the level and the Leq
  of every capsule on both boards and their difference, headed "USB 3-4",
  "USB 3-6" and "3-4 − 3-6", with a mean row; the mean difference over the
  last 60 s, averaged over one second, as a line inside a band marked
  "agree, ±2 dB", which says how many seconds it covers while it covers
  less than the minute; the spectrum of the chosen channel on both boards,
  one board a solid line in the page's ink and the other a dashed line in
  its second ink, with a readout of both values and their difference under
  the pointer. The notes say what to expect from two factory boards, that
  the boards must sit side by side in the same sound, and that their clocks
  are separate so waveforms do not compare sample by sample.
- Settings: links to its three parts. Shared by both boards: the sample
  rate; the weighting and the integration time of the levels, introduced by
  how a level is worked out; the FFT size, the window and the averaging of
  the spectrum. This board only, with the board buttons repeated in its
  title: Capture, with the three steps to record with `arecord` from the
  board shown and the command with its sound card and rate, step one
  marked done while the capture is off; the master volume and the master
  switch; the eight channels' volumes and switches, folded under "The eight
  channels (leave as they are)"; a Reset of the volumes and switches to the
  values the board comes with (every volume 127, every switch on, channel 8
  off), followed by an Undo that sends back what the board reported before;
  the scale offset. Then the facts read from the board shown and the
  service, with every board on the bus, how the boards are named, where a
  setting lives and what cannot change; and at the end Restore the site's
  settings. Each setting has its name as a title, a short explanation in
  plain words, what it does, what to choose and its default, the detail
  behind "More", and beside the explanation its control, whose options say
  what each means and mark the default ("A, as the ear hears (default)"),
  a link back to the default while the value differs, a line saying what
  came back ("Sent to the board; ch 3 · mic2 reports 100 · −27 dB. The
  minute figures start again.", "Refused: ..."), and for most a figure
  drawn at the current value: the band the board captures at the sample
  rate, against the voice band and the hearing range; the Z, A and C curves
  with the chosen one marked and what it does to a 50 Hz hum; the level
  following a sound that starts, with 63 % and 95 % marked; a table of the
  detail and the stretch of sound for every FFT size at the current rate;
  one tone, halfway between two bins, as each window shows it, the chosen
  one against the other three; the display following a change over the
  averaged spectra; the dBFS scale beside the dB SPL scale the offset maps
  it to.

Restore the site's settings asks first, in a dialog that lists the
defaults, the offsets it would clear and the boards whose capture it would
turn back on, which stops a recording from them; Cancel has the focus. The
keys 1 to 5 open the sections, B switches the board shown and F freezes the
display, while the focus is not on a control, a link or a fold; the footer
lists them.

## On a phone

Under 760 px of width the header scrolls away with the page while the
banner stays at the top, the sentence of the boards moves behind a Status
button that opens it as a popover, the menu wraps if it must, the position
and the peak columns of Board, the dBFS columns of Levels and the live
level of Compare are left out, and in Settings each control sits under its
title, before its explanation. A table wider than the screen scrolls
sideways and shows a shadow at the edge that hides more. Under a finger,
buttons, selects, sliders, boxes, the menu's links and the "More" folds
grow, the key hints of the menu go, and a touch on a chart reads the values
at that point and keeps them after the finger lifts. The layout of Board
follows the width of its own column through a container query, so it
stacks when the column is narrow whatever the window.

A footer line gives the stream's state, the blocks a second, the overruns,
the server's CPU share of one core, its uptime, the number of clients and
the board's clock validity.

## Accessibility

Every control has a name for a screen reader, the eight channels' sliders
and switches included ("Volume, ch 2 · mic1"); every "More" fold says what
it is about to a screen reader; every chart has a text alternative pointing
to the table with its values; the state lines, the tap test and the
banner are announced when they change, and a server that does not answer
is announced as an alert. In the light theme the muted text reaches 4.5:1
against the page, and channels 3 and 5 are darkened to reach 3:1 against
the chart surface; channel 4's amber stays below 3:1, because every darker
amber the search tried merged with channel 6 for a protanope, and every
value is also in a table.

## The figures

- Level: the rms of the channel over the integration time, through the
  weighting, in dBFS with the AES17 convention, a full-scale sine reads 0.
  The server applies the weighting (Z flat, A and C as the IEC 61672-1
  analogue transfer functions, poles at 20.6, 107.7, 737.9 and 12194 Hz)
  as a filter: the transform of the channel's last 4096 samples (85 ms at
  48 kHz; the smallest power of two above one and a half blocks) is
  multiplied by the curve's complex response and taken back to the time
  domain, and the mean square of the newest 50 ms block of the result is
  the block's weighted power. Against a reference the block power is within
  0.1 dB on tones from 25 Hz up and on white, pink and 1/f² noise, and
  0.4 dB at 20 Hz, where the A curve is 50 dB down; the curve applied bin
  by bin on a single 50 ms block, the earlier method, read a 50 Hz tone
  5 dB high and a 1/f² rumble 3 dB high, because the block's leakage
  spreads low tones into the bins the curve favours (HEAD acoustics,
  application note Frequency weighting, makes the same point: weighting
  applied after a rectangular-window FFT differs from time-domain
  weighting at low frequencies). Only the chosen curve is filtered, so its
  60 s figures collect anew after a switch; with Z no filter runs, which
  halves the service's processor time (16 to 17 % of one core with A, 9 %
  with Z, two boards and one browser). The power is then averaged exponentially
  with the integration time as time constant, as Fast and Slow on a sound
  level meter (IEC 61672-1, time constants 125 ms and 1 s; the A and C
  curves from the poles 20.6, 107.7, 737.9 and 12194 Hz of its Annex E,
  normalised at 1 kHz).
- Peak: the largest sample of the block, unweighted, in dB relative to 2^31,
  held and let down at 20 dB a second. Not a quantity of IEC 61672, whose
  peak is frequency weighted (LCpeak) and held until reset; the release is
  this site's display choice, faster than a broadcast peak meter's 20 dB
  in 1.7 s (IEC 60268-18).
- dB SPL: level + 123 + offset + attenuation. 123 is the nominal full scale
  from the capsule datasheet, the offset is the board's own setting in
  section Settings, zero until a sound level meter measures it, and the
  attenuation is what the capture volumes take, 127 minus the channel's
  volume plus 127 minus the master, so that turning a volume down does not
  read as a quieter room. The figure is nominal until the offset is
  measured ([[Microphone array]], section From digital full scale to sound
  pressure).
- Leq: from the last 1200 blocks, 60 s, 10 log10 of the mean block power,
  the equivalent continuous level of IEC 61672-1 and ISO 1996-1.
  Recomputed when the live figures are read, five times a second at most.
  A change of a board's volumes or switches restarts that board's meters
  and 60 s figures half a second later, once the samples taken at the old
  values have come through, so that no minute mixes two volumes under one
  correction.
- History: the level of every 50 ms block on its own, through the
  weighting, not smoothed by the integration time. The browser loads the
  last 60 s from the server, for every capturing board when Compare opens,
  and adds the newest block of every live event. The server keeps it in
  dBFS; Levels draws it in dB SPL, each channel moved by its correction as
  it is at the moment of drawing, so a volume changed within the minute
  shows as a step.
- Spectrum: the last FFT-size samples of every channel through the window,
  magnitude normalised by 2 over the window's sum so that a full-scale sine
  reads 0 dB at its bin whatever the window (the coherent gain of Harris,
  1978), averaged exponentially over the chosen number of frames, a frame
  every 100 ms, computed while a stream wants it or within two seconds of a
  plain request and started over after a pause. The chosen channel is sent
  at full resolution; the others as 512 points on a log-spaced grid from
  20 Hz to half the rate, each the maximum of the bins it covers. The
  windows are numpy's: Hann, Hamming and the 0.42, 0.5, 0.08 Blackman,
  with equivalent noise bandwidths of 1.50, 1.36 and 1.73 bins and first
  side lobes of -31.5, -43 and -58 dB (Harris; the rectangular window
  1.00 bin and -13 dB).
- Waveform: the last 25 ms of every channel as 200 pairs of minimum and
  maximum over groups of samples, five times a second, as 24-bit values.
- A channel whose switch is off reads "off". The spare port, channel 8,
  has no capsule: the service switches it off at every start of a capture,
  and its samples are zero whatever the switch. The stream and the API
  carry all eight channels; the site draws the seven capsules and keeps
  channel 8 where it is a control or a fact, in Settings and in the
  drawing.
- Tap test: a live event names the loudest channel when its held peak
  stands more than 10 dB above every other channel's. The check of the
  channel order takes one such event per capsule, and counts a tap only
  after an event that named no channel, so that a peak held over several
  events answers one step.
- The comparison: the difference of a figure between two boards is the
  first board's minus the second's, in port order, per capsule; the mean
  row and the sentence average the seven differences, so that the capsules'
  own spread cancels and a steady offset between the boards remains. The
  chart of the difference over 60 s takes, block by block, the mean over
  the seven capsules of the first board's block level minus the second's,
  from the two histories the browser keeps, and averages it over the last
  twenty blocks, one second. The two streams are not aligned, so "now" is
  each board's latest 50 ms block, the two histories line up to within a
  block, and the raw block difference jumps by a few dB on every sound,
  which the one-second average removes.
- Listen: the samples of one channel as floats of full scale, streamed as
  they are captured (16 bits would put a quiet room, near -95 dBFS, at
  their own floor); the browser turns each chunk into an audio buffer at
  the capture rate and schedules it after the previous one, 150 ms ahead of
  its clock, so the sound arrives about 0.2 s late and a chunk that comes
  late leaves a gap rather than a delay. The gain multiplies the samples,
  and a limiter of Web Audio (a dynamics compressor at −6 dBFS, ratio 20,
  attack 1 ms, release 100 ms) keeps a loud sound at a high gain from
  clipping into a full-scale burst at the browser's output.

## How it works

`web/board.py` is a Python 3 program on the standard library and numpy. A
scanner thread reads the boards on the bus from `/sys/bus/usb` once a
second: every device with miniDSP's vendor id, with its port, its firmware
from the product id, its speed, and its ALSA card index and id from the
`sound/card*` entry under the board's first interface, which is the board's
own card whatever ALSA named it (the boards have no serial number and the
card ids `SPK` and `SPK_1` follow the order of enumeration,
[[Microphone array]]). For every board with the RAW firmware and a card it
starts a capture thread, and it halts the thread of a board that has gone
or changed card. Each capture thread reads its board through `arecord -D
hw:<card index> -f S32_LE -c 8 -r <rate> -t raw`, 50 ms of samples at a
time, computes the figures above and keeps the latest; a helper thread
reads that arecord's error output, counting its overrun reports. The HTTP
threads (`http.server`) only read what was computed. Each board's controls
are read once a second by its thread and written through `amixer -c <card
index>`, found by name: "Mic Capture Volume" and "Mic Capture Switch",
index 0 for the eight channels and index 1 for the master, and "miniDSP
Internal Clock Validity". When `arecord` stops, the board unplugged or the
card busy, the thread reports the error and retries after three seconds,
until the scanner halts it. A change of sample rate restarts every
`arecord`. A board whose capture is turned off, its port in the setting
`capture_off`, keeps its thread but no `arecord`: the thread reads the
board's controls once a second and waits, so the sound card is free for
another program, and starts `arecord` again when the capture is turned
back on.

The browser keeps one stream of server-sent events open,
`/api/stream?spectrum=0|1&wave=0|1&board=<port>|all`: `state` once and on
every change of a setting, `boards` once a second with every board on the
bus, its capture's status and counters and its controls, `live` twenty
times a second per board with the levels (among them the newest block's
level, for the browser's history), the 60 s statistics, the tap test and
the board's counters, `spectrum` ten times a second and `wave`
five times a second for the boards named by `board` while the sections
that draw them are open. A browser that falls behind loses events rather
than delaying the others. The same figures answer to plain requests:
`/api/state`, `/api/live` (every capturing board), `/api/history`,
`/api/spectrum` and `/api/wave` with `?board=<port>` (the 60 s of block
levels, the spectrum and the waveform of that board; without a port, the
first capturing board); `POST /api/settings` takes a JSON object of
settings, `offsets` among them as an object of port to dB and
`capture_off` as a list of ports, or a `mixer` object with `board` and
`volume`, `switch`, `master_volume` and `master_switch`, or `reset` for the
values the board comes with, refuses a bad value with its reason and
applies the rest.
`/api/audio?board=<port>&channel=<1 to 8>` streams that channel as 32-bit
little-endian floats of full scale at the rate given in the
`X-Sample-Rate` header, 192 kB a second at 48 kHz, for as long as the
browser reads it; it ends when the rate changes or the capture has sent
nothing for 15 s. Every `live` event carries `history_s`, the seconds of
the 60 s statistics collected so far for the chosen weighting (A and C
collect only while chosen). The browser side is `index.html`, `app.css`, `app.js`,
`charts.js` (the meters, the waveform, the history, the spectrum, the
spectra of the boards on one chart, their difference over time and the
spectrogram, drawn on canvases at the screen's pixel density) and
`figures.js` (the figures beside the settings and in the notes, inline SVG
drawn from the same formulas as the server, the weighting curves among
them): no framework, no build step, nothing fetched from the internet. The browser
side leans on the platform as the browsers ship it: the `popover`
attribute for the status and the Listen panel, `dialog` for the
confirmation, a container query for the Board layout, pointer events for
the readouts, Web Audio for Listen, and the view transitions API for the
section change where it exists, each with the plain behaviour where a
browser lacks it. The drawing
`board.svg` is loaded inline so that the script can light it. The eight
channel colours are the same on every chart, one set for the dark surface
and one for the light, chosen so that neighbouring channels stay apart for
colour-blind readers, and every value is also in a table.

The site's settings, each board's offset and capture among them, persist in
`settings.json` in the unit's state directory; each board's controls
persist in that board and in ALSA's saved state; the board shown persists
in the browser. Downloads carry the board's port in their file name. The program listens on IPv4, port 80, all addresses, and does not
log requests.

## Where it lives on the mini PC

| Path | Content |
| --- | --- |
| `/opt/board/board.py`, `index.html`, `app.css`, `app.js`, `charts.js`, `figures.js`, `board.svg` | copies of the files in `web/` |
| `/etc/systemd/system/board.service` | the unit, a copy of `web/board.service` |
| `/var/lib/private/board/settings.json` | the site's settings; the unit's `StateDirectory`, reached by the program as `/var/lib/board`, root only |

The unit runs the program under a dynamic user in the `audio` group, with
the capability to bind port 80, restarting on failure. `systemctl status
board` shows it running with `arecord` under it; `journalctl -u board` shows
systemd's start and stop lines and any Python error.

## Install

The mini PC needs numpy, and `alsa-utils` for `arecord` and `amixer`,
installed at step The board of [[Mini PC]]:

    sudo apt install python3-numpy

From the laptop, copy the files:

    scp -F tools/minipc/ssh_config web/board.py web/index.html web/app.css web/app.js web/charts.js web/figures.js web/board.svg web/board.service minipc:/tmp/

Then on the machine (`tools/minipc/console.sh`):

    sudo install -d -m 755 /opt/board
    sudo install -m 644 /tmp/board.py /tmp/index.html /tmp/app.css /tmp/app.js /tmp/charts.js /tmp/figures.js /tmp/board.svg /opt/board/
    sudo install -m 644 /tmp/board.service /etc/systemd/system/board.service
    sudo systemctl daemon-reload
    sudo systemctl enable --now board
    curl -s http://localhost/api/live | head -c 200

A changed file is installed the same way. `board.py` needs `sudo systemctl
restart board` afterwards and `board.service` a `daemon-reload` before it;
the other files are read at each request.

To remove it:

    sudo systemctl disable --now board
    sudo rm -f /etc/systemd/system/board.service
    sudo rm -rf /opt/board /var/lib/private/board
    sudo systemctl daemon-reload

## Verified

From the laptop: the five sections in a browser at 1280 px and at
400 px of width; the levels of the seven capsules and channel 8 switched off
at start; the 60 s statistics; the spectrum with the other channels behind
it, the spectrogram and the waveform; the stream delivering its events at
the stated rates; the sample rate changed and back with the capture
following; the master volume and a channel's switch written to the board
and read back; bad values refused with their reasons; the service restarted
with the settings kept. With two boards on the bus, both in RAW: two
`arecord` processes on the two card indices and both boards capturing in
`/api/state` and `/api/live`; the history, the spectrum and the waveform
of either board by its port, and a port with no board answered 404; an
offset written for one board and refused for a bad port or out of range;
a master volume written through `mixer.board` to one board's card and not
to the other's; a stream with `board=all` carrying the live events of both
boards and one with `board=3-6` those of that board only; the header's
buttons switching the sections between the boards; Compare with both meter bridges, the table and its mean row,
the difference chart and the sentence, the two boards side by side in a
quiet room reading within 1 dB of each other; the server at 16 to 17 % of
one core with both captures, A weighting and one browser, and 9 % with Z
(the mini PC's processor idles at a low clock between the 50 ms blocks, so
a burst of work there costs about three times what a busy benchmark
measures). One board's capture turned off and on again: while off, the
board read as off with its controls readable and writable, `arecord`
recorded one second from it, and the other board went on capturing; on
again, it captured without an error. A board's controls reset after a
channel volume of 100, the other board's untouched. After a channel's
volume changed, that channel's 60 s Leq in dB SPL agreeing with an
unchanged channel's within 1 dB one second later, and the meters leaving
out their dB SPL scale while the volumes differed. In the browser, with
one board's capture off: the board's button reading "off", the state line
with its button in Board, Levels, Spectrum and Settings, and Compare
showing only its sentence; Compare opened directly drawing a full minute of
difference for both boards; Freeze with its banner; the Restore dialog with
its list; the light theme with the drawing in the light colours; a
channel's volume set from Settings with the board's answer beside it, the
Reset with its Undo putting that volume back, and a value out of range
refused beside its control; the check of the channel order fed with
simulated taps, in order and out of order, a tap held over two events
counted once. The
weighting filters against a reference on synthetic tones from 20 Hz to
20 kHz and on white, pink and 1/f² noise, and the levels, the statistics,
the spectrum and the waveform of synthetic tones fed through the server's
own arithmetic. On a phone's width: the five
sections in the wrapped menu, the Status and Listen popovers, the folded
explanations, the Board table with its essential columns and the
Compare table with its differences, none of them wider than the screen;
the confirmation dialog on a laptop; the seven figures of Settings drawn
at the current values, the example minute of Levels, and the detail of
every setting and every note folded behind "More" on both widths.
The audio stream answering with the
rate header and the right number of samples for the seconds read, and 404
for a port with no board or a channel out of range. By hand, on the
boards and a phone: the sound of Listen through a loudspeaker and its
limiter; the check of the channel order with real taps, all seven in order
on USB 3-6; the banner of a lost stream; the menu on a touch screen, where
the key hints go; the header and the state lines with no board plugged in;
a board unplugged and plugged in again while the service runs.

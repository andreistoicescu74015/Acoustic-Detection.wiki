# Repository

The repository is `https://github.com/andreistoicescu74015/Acoustic-Detection`.
`docs/` holds the documentation; the only Markdown file outside it is the
`README.md` at the root, the entry a stranger reads first. Each script
carries a header comment that names its page. This wiki follows `docs/` page
by page.

## Pages of docs/

| Page | Content | On this wiki |
| --- | --- | --- |
| `docs/map.md` | The map of the repository and its conventions | this page |
| `docs/PRD.md` | Purpose, the requirements of stage 1 and stage 2 with their status, constraints, stage 3 | [[Requirements]] |
| `docs/uma-8.md` | The microphone array: vendor specifications, the two firmware modes as the board reports them, the DFU interface, capsule positions, the scale from samples to sound pressure, what the vendor does not document | [[Microphone array]] |
| `docs/minipc.md` | The mini PC: what it is, and how it is set up from zero, step by step, with the checks | [[Mini PC]] |
| `docs/tools/minipc.md` | The tools in `tools/minipc/`: ssh configuration, key, console, files, wifi, board-dsp and board-raw, line endings | [[Tools]] |
| `docs/web.md` | The board site: its five sections, the figures it computes, how it works and streams, where it lives, install and remove | [[Board site]] |

## Every folder and file

| Path | Purpose | Explained in |
| --- | --- | --- |
| `README.md` | The entry: what the project is, what is in the repository, how to start | this page |
| `LICENSE` | MIT licence for the project's own files | [[Requirements]], section Constraints |
| `.gitignore` | Keeps the vendor `drivers/` folder and `docs/private/` out of git | [[Requirements]], section Constraints |
| `.gitattributes` | Keeps LF line endings on the files that run on the mini PC, on every checkout | [[Tools]], section Line endings |
| `docs/MINIDSP UMA-8 Microphone Module MEMS USB 8 Channel/` | Vendor material: product brief and user manual, PDF | [[Microphone array]] |
| `docs/MINIDSP UMA-8 Microphone Module MEMS USB 8 Channel/drivers/` | Vendor firmware images, DFU tools and Windows drivers; the vendor's property, never committed | [[Microphone array]], section The two firmware modes |
| `docs/private/` | Credentials and notes that stay on the owner's computer; never committed | [[Mini PC]], step Access |
| `tools/minipc/ssh_config` | ssh client configuration for the mini PC, used by the shell tools | [[Tools]] |
| `tools/minipc/key.sh`, `key.ps1` | The ssh key of this computer for the mini PC: create, authorise, list, remove | [[Tools]] |
| `tools/minipc/console.sh`, `console.ps1` | A shell on the mini PC, or one command run there | [[Tools]] |
| `tools/minipc/files.sh`, `files.ps1` | An sftp session, or the mini PC's file system in a WinSCP window | [[Tools]] |
| `tools/minipc/wifi.sh`, `wifi.ps1` | The WiFi networks of the mini PC: a menu, or one command | [[Tools]] |
| `tools/minipc/board-dsp.sh`, `board-dsp.ps1`, `board-raw.sh`, `board-raw.ps1` | Write the DSP or the RAW firmware to the board | [[Tools]] |
| `tools/minipc/remote/wifi.sh` | The part of the wifi tool that runs on the mini PC as root | [[Tools]] |
| `tools/minipc/remote/flash.py` | The USB DFU client that runs on the mini PC as root | [[Tools]] |
| `web/board.py`, `web/board.service` | The board site: the server and its systemd unit | [[Board site]] |
| `web/index.html`, `web/app.css`, `web/app.js`, `web/charts.js`, `web/figures.js` | The board site in the browser: the page with its notes, its style and themes, its script, the charts drawn on canvases, and the figures beside the settings | [[Board site]] |
| `web/board.svg` | The drawing of the board with its capsules and channels, coloured by the site and shown in [[Microphone array]] | [[Board site]] |

## Not in the repository

miniDSP's firmware images, which the firmware tools need, and its DFU tools
and Windows drivers are the vendor's and are not committed; [[Mini PC]], step The
computer that runs the tools, says where they come from and where they go.
Passwords are not committed either: they live in `docs/private/` on the
owner's computer.

## Licence

MIT, in `LICENSE`, for the project's own files. The vendor's product brief
and user manual under `docs/` are miniDSP's public documents.

## Conventions of docs/

- Pages describe what exists and how it is used; git holds the history. A
  page does not date its statements or narrate what changed.
- A statement about the hardware or the machine comes with the command that
  shows it, so it can be checked on the machine at any time.
- One subject, one page. A page repeats a sentence rather than sending the
  reader to another page for it; it names another page only for a subject
  that page owns.
- Every top-level folder of the repository has one page at the same path
  under `docs/` (`tools/minipc/` has `docs/tools/minipc.md`, `web/` has
  `docs/web.md`). Hardware and the machine have their own pages at the root
  of `docs/`.
- A tool page has one section per tool, in this order: the usage lines, what
  the tool does, what it needs, its limits, what is verified and what is not.
- A procedure is a numbered list of steps, each with its commands and the
  check that shows it worked. References to a step or a section use its name,
  never its number.
- No page holds a secret. Passwords are in `docs/private/`.
- Text is English.

The wiki keeps these conventions, with one difference: its pages link to
each other, where a page of `docs/` repeats the sentence instead.

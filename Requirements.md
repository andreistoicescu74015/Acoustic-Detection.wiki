# Requirements

## Purpose

The project is academic work in acoustic detection. It is built on one
microphone array, a miniDSP UMA-8 v2, plugged into one Linux computer, a
Dell OptiPlex 3020M referred to as the mini PC. The deliverable is the
repository: hardware knowledge, tools, procedures and, in later stages, the
software that processes sound. The board is used in RAW mode, which gives
the seven capsules as separate channels; DSP mode stays available through
the firmware tools.

## Stage 1, hardware and access

Stage 1 is complete when every requirement below is done. All ten are, and
the stage is closed with the repository's first commit.

| Id | Requirement | Status |
| --- | --- | --- |
| R1 | The board is documented from the vendor material and from what it reports over USB | Done, [[Microphone array]] |
| R2 | The mini PC is documented: hardware, operating system, network, access | Done, [[Mini PC]] |
| R3 | The mini PC has a name on the local network, `minipc.local`, so that a browser on that network reaches it as `http://minipc.local/` | Done, avahi announces the name over IPv4; [[Mini PC]], step The name |
| R4 | Console tool: a shell on the mini PC from the laptop | Done, `console.sh` and `console.ps1` in [[Tools]] |
| R5 | Files tool: the mini PC's file system from the laptop | Done, `files.sh` and `files.ps1` in [[Tools]] |
| R6 | WiFi tool: which network the mini PC is on, the networks in range, connect to one with its password, forget one | Done, `wifi.sh` and `wifi.ps1` in [[Tools]]; two paths untested, listed there |
| R7 | The board works over USB: the kernel driver binds it and the normal account records from it | Done, [[Microphone array]], section What Linux sees; [[Mini PC]], step The board |
| R8 | Web page: one page at `http://minipc.local/` that says whether the board is connected, and nothing else | Done, [[Board page]] |
| R9 | Firmware tools: one puts the board into DSP mode, one into RAW mode, from the laptop | Done, `board-dsp` and `board-raw` in [[Tools]] |
| R10 | Access from any computer: one command creates that computer's ssh key and authorises it on the mini PC, so the tools work there | Done, `key.sh` and `key.ps1` in [[Tools]]; [[Mini PC]], step Access |

## Constraints

- Documentation lives in `docs/` of the repository; the only Markdown file
  outside it is the `README.md` at the root. Each script carries a header
  comment naming the page that explains it. Pages describe what exists; git
  holds the history. This wiki follows `docs/`.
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
  recorded in [[Mini PC]], section Beyond the installer's baseline.

## Open from stage 1

- What the project detects, and how, is not decided.
- The capsule positions are measured and the channel order is stated
  ([[Microphone array]], section Capsule positions); the tap test that
  confirms the order on this board is not done.

## Stage 2

Not defined yet. Its requirements are written here when they are known.

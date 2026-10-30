# Acoustic Detection

Academic work in acoustic detection, whose subject is the detection of
drones by their sound. It is built on two microphone arrays, miniDSP UMA-8
v2 boards, plugged into one small Linux computer, a Dell OptiPlex 3020M
called the mini PC. Each board gives its seven capsules as seven channels
over USB. Stage 1 made the hardware and the access work: the mini PC
records from the boards, is reached from a laptop on the same WiFi network,
and its tools write either board's firmware. Stage 2 made the raw signal
visible: a site on the mini PC shows what the seven capsules of each board
hear, in the digital scale and in sound pressure, whether the two boards
read alike, and every setting the boards offer, each explained for a reader
new to acoustics. Both stages are done. Stage 3, telling a drone's sound
from the rest and where it comes from, is not defined yet.

| Part | Role | Reached as |
| --- | --- | --- |
| Laptop | Holds the repository and runs the tools | |
| Mini PC | Captures both boards and serves the board site | `minipc.local` over WiFi: ssh on port 22, http on port 80 |
| UMA-8, two of them | Seven microphone capsules on a 90 mm board each | USB ports `3-4` and `3-6` of the mini PC, named by their socket since the boards have no serial number |

## How to read this wiki

The reference is the `docs/` folder of the repository: one page per subject,
every statement with the command that checks it on the machine. This wiki
tells the same content in the order a reader new to the project needs it,
links the subjects together, and collects in one place what was found out by
doing and is written in no manual. Where the two disagree, `docs/` is right.

| Page | Content |
| --- | --- |
| [[Requirements]] | What the project is for, the requirements of stages 1 and 2 with their status, the constraints, what is open |
| [[Microphone array]] | The UMA-8 as the vendor describes it and as Linux sees it, its two firmware modes, its DFU interface, the measured positions of the capsules and their channels, the scale from samples to sound pressure |
| [[Mini PC]] | The computer's hardware, and its setup from a bare Ubuntu install to a working machine, step by step with the checks |
| [[Tools]] | The commands on the laptop that open the machine, move files, choose its WiFi network and write either board's firmware |
| [[Board site]] | The site at `http://minipc.local/`: its five sections, the figures it computes, how it works, how it is installed |
| [[Findings]] | What the vendor documents and the Ubuntu installer do not say, learned on the hardware |
| [[Repository]] | Every folder and file, what it is for, and the rules the repository follows |
| [[Glossary]] | The terms used in these pages |

## Start

On any computer with git and an OpenSSH client, on the same network as the
mini PC:

    git clone https://github.com/andreistoicescu74015/Acoustic-Detection.git
    cd Acoustic-Detection
    tools/minipc/key.sh          # this computer's ssh key, authorised on the mini PC
    tools/minipc/console.sh      # a shell on the mini PC

From PowerShell the same tools are `key.ps1` and `console.ps1`. A browser on
the same network opens `http://minipc.local/`.

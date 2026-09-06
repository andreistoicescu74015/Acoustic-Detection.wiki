# Acoustic Detection

Academic work in acoustic detection, built on one microphone array, a
miniDSP UMA-8 v2, plugged into one small Linux computer, a Dell OptiPlex
3020M called the mini PC. The array gives its seven capsules as seven
channels over USB. The mini PC records them, is reached from a laptop on the
same WiFi network, and shows on one web page whether the array is plugged
in. That is stage 1, and it is done. Stage 2, the sound processing, is not
defined yet.

| Part | Role | Reached as |
| --- | --- | --- |
| Laptop | Holds the repository and runs the tools | |
| Mini PC | Records from the array and serves the board page | `minipc.local` over WiFi: ssh on port 22, http on port 80 |
| UMA-8 | Seven microphone capsules on a 90 mm board | A USB port of the mini PC, ALSA card `SPK` |

## How to read this wiki

The reference is the `docs/` folder of the repository: one page per subject,
every statement with the command that checks it on the machine. This wiki
tells the same content in the order a reader new to the project needs it,
links the subjects together, and collects in one place what was found out by
doing and is written in no manual. Where the two disagree, `docs/` is right.

| Page | Content |
| --- | --- |
| [[Requirements]] | What the project is for, the ten requirements of stage 1 with their status, the constraints, what is open |
| [[Microphone array]] | The UMA-8 as the vendor describes it and as Linux sees it, its two firmware modes, its DFU interface, the measured positions of the capsules |
| [[Mini PC]] | The computer's hardware, and its setup from a bare Ubuntu install to a working machine, step by step with the checks |
| [[Tools]] | The commands on the laptop that open the machine, move files, choose its WiFi network and write the array's firmware |
| [[Board page]] | The web page that says whether the array is connected |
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

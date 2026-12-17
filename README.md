# Start/Stop Motor Circuit – Interactive Simulation

> Interactive simulation · built with AI as a study project

Press Start and the motor runs and stays running. Press Stop and it turns off. A green light shows running, a red light shows stopped. The ladder logic on the right updates live, so you can watch each rung turn on and off.

![Start/Stop simulation](thumbnail.jpg)

**Try it live:** [www.sirnetz.com/projects/start-stop](https://www.sirnetz.com/projects/start-stop/)  
**Demo video:** [start-stop-demo.mp4](start-stop-demo.mp4)  
**Ladder logic print:** [start-stop-ladder-logic.pdf](start-stop-ladder-logic.pdf)

## Run it

Open `index.html` in any browser. No install, no build step.

- **Start / Stop** buttons on the trainer panel work like real push buttons
- **Remove the seal-in contact** shows the classic first mistake: the motor only runs while you hold Start
- **Cut the Stop wire** shows why Stop is wired normally closed: a broken wire stops the motor instead of leaving it running

## The ladder logic

| Rung | Logic | What it does |
|---|---|---|
| 0 | `Start_PB` OR `Motor` (seal-in), AND `Stop_PB` → `Motor` | Starts the motor and keeps it running until Stop is pressed |
| 1 | `Motor` → `Run_Light` | Green light while the motor runs |
| 2 | NOT `Motor` → `Stop_Light` | Red light while the motor is off |

### I/O list

| Tag | Address | Device |
|---|---|---|
| `Start_PB` | Local:1:I.Data.0 | Start push button, normally open |
| `Stop_PB` | Local:1:I.Data.1 | Stop push button, normally closed |
| `Motor` | Local:2:O.Data.0 | Motor contactor coil |
| `Run_Light` | Local:2:O.Data.1 | Green pilot light |
| `Stop_Light` | Local:2:O.Data.2 | Red pilot light |

### Symbols

| Symbol | Name | Meaning |
|---|---|---|
| `-] [-` | XIC, examine if closed | True when the bit is 1 |
| `-]/[-` | XIO, examine if open | True when the bit is 0 |
| `-( )-` | OTE, output energize | On while the rung is true |

## Files

| File | What it is |
|---|---|
| `index.html` | The interactive simulation and write-up (one self-contained file) |
| `start-stop-ladder-logic.pdf` | One-page ladder logic print with a comment on every rung |
| `start-stop-demo.mp4` | 25-second demo, recorded from the simulation |
| `thumbnail.jpg`, `video-poster.jpg`, `ladder-print.png` | Images used by the page and this README |

## Next

Wire and program the real start/stop circuit in the Robotics and Automation Technology program at Davis Technical College.

---

**Modeled on:** Allen-Bradley CompactLogix ladder logic  
**Built with:** HTML, CSS, JavaScript + AI  
**Author:** Alejandro Abonnanzieri

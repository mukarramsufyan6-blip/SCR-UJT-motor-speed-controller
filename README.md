# SCR Motor Speed Control Simulation

Interactive simulation of SCR motor speed control for Industrial Electronics, by Mukarram Sufiyan.

## Scenarios

1. **Simple SCR speed controller** — R-C timing with diac gate triggering.
2. **UJT + SCR speed controller** — full-wave bridge rectifier, zener-clipped timing supply, UJT relaxation oscillator firing the SCR gate (book Fig. 3.10 circuit values: 120 V AC, 2.2 kΩ, 10 kΩ speed-adjust, 0.47 µF, 470 Ω, 47 Ω, 0.01 µF across gate-cathode, 1 kΩ across the PM motor, freewheeling diode).

## How to use

Open `index.html` in a browser, or enable GitHub Pages (Settings → Pages → Deploy from branch `main`, root) and open the Pages link.

Move the speed-adjust resistor slider and watch together:
- capacitor charging curve reaching the UJT peak-point voltage Vp = η·V_BB + V_D
- gate pulse at firing angle α
- conduction angle (180° − α), average motor voltage and motor speed

Small resistance → fast charging → early firing → small α → high speed.
Large resistance → slow charging → late firing → large α → low speed.

Use Play/Pause, Step, or tap a stage name to freeze the cycle at each event. Simple-English concept notes are shown beside the simulation: definition and purpose, why a UJT is used, firing angle, positive and negative half-cycles step by step.

## Concept in one line

The UJT is the alarm clock, the gate pulse is the alarm, the SCR is the main power switch, and the firing angle is the alarm time in each half-cycle — average motor voltage and speed depend on that time.

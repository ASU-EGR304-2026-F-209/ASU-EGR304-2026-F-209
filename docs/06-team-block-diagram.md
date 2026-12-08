---
title: Team Block Diagram
---

# Team Block Diagram

![Team 209 Block Diagram](Team_Block_Diagram.png)

**Figure 1:** Team 209 block diagram for the Automated Laundry Folding Device.

The draw.io source file for this diagram can be downloaded [here](Team_Block_Diagram_Source.zip).

## How the Block Diagram Is Structured

The Automated Laundry Folding Device is split into **four subsystems, one per team member**. Each one is built on its own PCB with its own PIC18F57Q43 Curiosity Nano:

| Subsystem | Owner | Main Hardware | Role in the Folding Device |
|:---|:---|:---|:---|
| IR garment detection and DC motor panel | Diego Suarez | OPB732 IR sensor, MCP6004 op-amp, FAN8011N H-bridge, FIT0492-A DC gearmotor | Detects the garment and folds one of the short side panels |
| Linear actuator panel | Ruben Esquer | Linear actuator, FAN8011N H-bridge, status LED, button | Folds the long panel |
| Second DC motor panel | Kristen Giovanetto | FAN8100N H-bridge, DFRobot DC motor | Folds the second short side panel |
| User interface and photoresistor detection | Zainan Zarif | Photoresistor with op-amp filter, Start/Test and Stop buttons, status LED | Starts and stops the cycle, confirms garment placement, and shows system status |

The team structured the diagram this way for three reasons:

1. **Equal, independent workloads.** Giving each member a complete subsystem with its own microcontroller let everyone design, build, and test a PCB in parallel. This matched the course requirement for an individual PCB, and a problem on one board would not stop work on the others.
2. **One standard connector.** Every board uses the same two 8-pin connectors, with digital signals on pins 1–5 and analog signals on pins 6–7. Because the layout is identical, any board can connect to its neighbors without custom wiring, and boards can be swapped or tested on their own.
3. **A ring of boards.** Each board's Connector 1 links to the next board, and its Connector 2 links to the previous one. Each microcontroller therefore needs only one transmit line and one receive line, which keeps the pin count low on every board.

## How the Block Diagram Meets the Product Requirements

Requirement numbers refer to the [Product Requirements](04-Product-Requirements.md) page.

| Block Diagram Element | Product Requirements Supported |
|:---|:---|
| Three motor- and actuator-driven panels (two DC motors and a linear actuator) | **1.1** automated folding; **2.4** each panel reverses to return to its start position |
| Garment detection (IR sensor and photoresistor) | **6.3** no motion without a garment present; **2.1** confirms the start condition |
| Start/Test and Stop buttons, status LEDs | **3.3** a cycle starts with one input; **6.1** emergency stop; **3.2** visible cycle status; **1.4** controls sit outside the mechanism |
| UART links between boards | **2.1** and **2.2** the panels run in sequence without further user input |
| Four separate PCBs with standard connectors | **5.2** each subsystem can be removed and replaced; **5.4** each board can be accessed and tested separately |
| Commercially available parts (Curiosity Nano, MEAN WELL supply, DFRobot motor, op-amps) | **5.1** commercially available components |

## Message Structure

### Design Decisions

The first team block diagram connected the boards with **digital/parallel** lines: each connector pin carried one on/off signal, such as "start" or "done." As the design developed, the team switched to **UART serial communication**, for these reasons:

* **Fewer pins.** One TX line and one RX line per board can carry many different commands, while parallel signals need a separate pin for every command.
* **Room to grow.** New commands, such as a fold-size setting or an error code, can be added in software without changing any PCB.
* **Built-in hardware support.** The PIC18F57Q43 has five UART modules, and MCC can configure them and their pins quickly. For example, Diego's board uses UART3 on RF0 (TX) and RF1 (RX).

### Message Format

The link between Diego's board (IR sensor and motor) and Zainan's board (photoresistor) is **two-way**, with each board sending its current state to the other.

| Setting | Value |
|:---|:---|
| UART modules | Diego: UART3 (TX = RF0, RX = RF1). Zainan: UART1 (TX = RF0, RX = RF1) |
| Format | 9600 baud, 8 data bits, no parity, 1 stop bit (8N1), no flow control |
| Wiring | Diego RF0 → Zainan RF1, Zainan RF0 → Diego RF1, through a 1 kΩ series resistor on each data line, plus a shared ground |
| Message size | One ASCII character per message |

| Character (hex) | Sent By | Trigger | Receiver Action |
|:---:|:---|:---|:---|
| `'N'` (0x4E) | Diego's board | IR reading (16-sample average) rises to ≥ 2730 counts (~3.33 V): object near | Zainan's board turns on its RC4 LED |
| `'F'` (0x46) | Diego's board | IR reading falls to ≤ 2580 counts (~3.15 V): object gone. Also sent once at startup | Zainan's board turns off its RC4 LED |
| `'1'` (0x31) | Zainan's board | Photoresistor reading > 2048 counts: sensor covered (garment present) | Diego's board runs the motor (RB0 high, RB3 low) and turns on its red RF2 LED |
| `'0'` (0x30) | Zainan's board | Photoresistor reading ≤ 2048 counts: not covered | Diego's board stops the motor (RB0 and RB3 low) and turns off its RF2 LED |

### Design Decisions in the Message Structure

* **Send the state, not just the change.** Each board sends a message as soon as its state changes, then **repeats its current state about every 100 ms**. If a character is lost, the next repeat corrects it, so the link recovers on its own without acknowledgments or retransmissions.
* **Fail-safe timeout.** If a receiver gets no valid command for **0.5 s** (for example, a loose wire or the other board powered off), it turns its output off. On Diego's board, this means the motor stops, so a broken link can never leave the motor running (requirement 6.3). Both boards also start up in the "off" state.
* **Separate command characters for each direction.** Each receiver acts only on its own two characters ('N'/'F' on Zainan's board, '1'/'0' on Diego's board) and ignores every other byte. Diego's calibration printout shares the same TX line, so it was written in lowercase only, which guarantees it never contains a capital 'N' or 'F' that Zainan's board would act on.
* **Simple over complex.** There is no checksum or acknowledgment. For a short wired link sending repeated one-character states, the repeat-and-timeout scheme was reliable and much easier to debug in a serial terminal.
* **Lesson learned while testing.** Opening a serial terminal (PuTTY) on a Curiosity Nano makes its on-board debugger drive the RF1 pin, which blocks messages from the other board. With the link connected, both boards had to run without a terminal open.

### Demonstrated Communication

```mermaid
sequenceDiagram
    participant D as Diego's board (IR + motor)
    participant Z as Zainan's board (photoresistor)
    Note over D,Z: Both boards start "off" and repeat their state every ~100 ms
    D->>Z: 'F' (no object)
    Z->>D: '0' (not covered)
    Note over Z: User covers photoresistor (garment placed)
    Z->>D: '1' (covered)
    D->>D: Motor runs, red RF2 LED on
    Note over D: Object comes within range of IR sensor
    D->>Z: 'N' (object near)
    Z->>Z: RC4 LED on
    Note over Z: Photoresistor uncovered
    Z->>D: '0'
    D->>D: Motor stops, RF2 LED off
    Note over D,Z: No valid message for 0.5 s
    D->>D: Motor stops (fail-safe)
```

**Figure 2:** Two-way UART message sequence between Diego's and Zainan's boards.

In testing, Diego's IR sensor messages ('N'/'F') turned Zainan's RC4 LED on and off. For the final demonstration, covering Zainan's photoresistor sent '1' to Diego's board and turned on its red LED, the same output that runs the motor, showing that one subsystem's sensor could control another subsystem's output. Messaging with Kristen's and Ruben's boards is part of the [Version 2.0](08-Version2.md) plan.

## Top 5 Changes to the Software Design Since the Software Proposal

The [Software Proposal](07-Software%20Proposal.md) described one PIC18F57Q43 running a single folding sequence (Figure 1 on that page). The final software differs in five main ways.

**1. Distributed control instead of one central controller.**
The proposal had one microcontroller reading every sensor and driving both motors and the linear actuator in sequence. Once each team member built their own PCB, the system became four separate microcontrollers, and no single program could control everything directly. The team solved this with UART messaging between boards (Figure 2). In the final code, Zainan's photoresistor board decides when Diego's motor runs, and Diego's IR board reports its detection state back. Extending the link to all four boards is part of the Version 2.0 plan.

**2. A new role for the IR sensor.**
The proposal used the photoresistor for garment detection and planned the IR sensor as a "reset or repeat" input. In the final design, the OPB732 IR sensor on Diego's board also detects objects and reports them to Zainan's board ('N'/'F'), while Zainan's photoresistor decides when Diego's motor runs ('1'/'0'). This gives the system two independent detection methods, light-based and reflective IR, that share their results over the link.

```mermaid
flowchart TD
    A["Power on: init clock, pins, UART3, ADC; motor off"] --> B["Self-test: blink LEDs 3 times"]
    B --> C["Send 'F' (start state)"]
    C --> D["Read IR sensor: average 16 ADC samples"]
    D --> E{"IR state changed? (hysteresis thresholds)"}
    E -- Yes --> F["Update LED0; send 'N' or 'F' now"]
    E -- No --> G{"100 ms since last send?"}
    F --> H
    G -- Yes --> G2["Repeat current state 'N' or 'F'"] --> H
    G -- No --> H{"Character received from Board 2?"}
    H -- "'1'" --> I["Motor run, RF2 LED on, reset timeout"]
    H -- "'0'" --> J["Motor stop, RF2 LED off, reset timeout"]
    H -- "none / other" --> K{"No valid command for 0.5 s?"}
    K -- Yes --> L["Motor stop (fail-safe)"]
    K -- No --> M
    I --> M["Wait 20 ms"]
    J --> M
    L --> M
    M --> D
```

**Figure 3:** Final software flow for Diego's board (IR sensor and motor).

**3. Filtered sensor readings with hysteresis.**
The proposal compared a single sensor reading to one threshold. In testing, single readings were noisy and made outputs flicker near the threshold. The final code averages 16 ADC samples per measurement and uses two thresholds, one to turn on and a lower one to turn off (Figure 3). The output only changes when the reading clearly crosses a threshold. A calibration mode prints live readings over USB so the thresholds can be set from measured data.

**4. Simpler motor control.**
The proposal's references included PWM for motor speed control. The final motor code uses plain digital outputs to the H-bridge: one input high for forward, the other high for reverse, and both low for stop. The slow 50 RPM gearmotor did not need speed control, and the simpler code was easier to debug. The code also never drives both H-bridge inputs high at once.

**5. Reduced scope for the final demonstration.**
The proposal's flowchart covered the full sequence: start, detect, run Motor 1, Motor 2, then the linear actuator, and reset. Because of hardware and integration problems, only two of the four boards were working at the end of the semester. The team focused on proving the core of the design instead: sensor detection, a UART message between two microcontrollers, and a visible response on the receiving board (Figure 2). Completing the full sequence is the main goal of the [Version 2.0](08-Version2.md) plan.

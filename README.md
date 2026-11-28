# FPGA Digital Alarm Clock (VHDL)

> A collaborative project by **Jack Luk** and **Sumair Amrala**

A 24 hour digital alarm clock with a settable time and alarm, written in VHDL for the Intel Cyclone V FPGA on the DE10-Standard board. The design is built structurally, starting from our own D flip-flop and working up through BCD counters and control logic to a complete system that was simulated in ModelSim and tested on hardware.

| Language | Hardware | Tools | Size |
| :---: | :---: | :---: | :---: |
| VHDL | DE10-Standard (Cyclone V FPGA) | Quartus Prime, ModelSim | 11 modules |

## Design Highlights

| Feature | What we did | Skills shown |
| :--- | :--- | :--- |
| [Clock enables](#one-main-clock-with-enables) | Timekeeping and control logic share the 50 MHz clock and advance on one cycle pulses | Synchronous digital design |
| [Custom flip-flop](#built-up-from-one-flip-flop) | One flip-flop with prioritized reset, hold and enable forms every counter bit | RTL design, carry logic |
| [Module reuse](#reusing-hardware-for-the-alarm) | The clock and time setting modules are instantiated again to store and edit the alarm | Modular, structural VHDL |
| [Edge detection](#one-press-one-count) | Each button press produces exactly one clock cycle of input | Sequential logic, hardware interfacing |
| [State machines](#mode-control) | One FSM selects the operating mode and a second selects the field being edited | FSM design, control and datapath routing |
| [Verification](#verification) | Modules were checked with waveforms before integration | Testbenches, ModelSim debugging |

## System Architecture

![Quartus RTL Viewer schematic of the top level AlarmClock entity](docs/images/readme/toplevel_rtl.png)

*Top level design as synthesized, captured from the Quartus RTL Viewer.*

```text
AlarmClock                  Top level with mode FSM, button routing and display selection
├── PreScale                Divides the 50 MHz clock to create the time tick
├── PulseGenerate  (x4)     One cycle pulses for three buttons and the time tick
├── SetTime                 Selects which time field is being edited
├── RunningClock            Holds the current time
│   ├── BCDCounter60 (x2)   Seconds and minutes, 00 to 59
│   └── BCDCounter24        Hours, 00 to 23
│       (each counter above contains two 4 bit BCDCounters built from FF)
├── Alarm                   Compares times and manages the armed and ringing states
│   ├── SetTime             Reused to edit the alarm
│   └── RunningClock        Reused to store the alarm
└── SegDecoder     (x6)     Drives the six seven segment displays
```

## Key Design Decisions

### One main clock with enables

Our first idea was to clock the counters directly from a slowed down clock. We instead run the timekeeping and control registers from the same 50 MHz clock, and convert the slow prescaler output into a pulse that lasts a single cycle. That pulse acts as a count enable, so seconds, minutes and hours all update on the same edge and the same counters can be driven by either the time tick or a button press.

The prescaler is a 25 bit counter, which currently makes one clock second last about 0.67 real seconds (see [next steps](#next-steps)).

### Built up from one flip-flop

Every counter bit in both the running time and the stored alarm is an instance of one D flip-flop, 48 in total. Its inputs follow a fixed priority so that the counters behave predictably when several signals are active at once.

| Priority | Signal | Effect |
| :---: | :--- | :--- |
| 1 | `reset` | Asynchronous clear used for the system wide hard reset |
| 2 | `syncrst` | Synchronous clear used for counter rollover |
| 3 | `Hold` | Freezes the stored value |
| 4 | `Enable` | Loads the next value |

<p align="center">
  <img src="docs/images/figure5_dff_diagram.png" width="500" alt="Hand drawn block diagram of the D flip-flop with enable and hold multiplexers">
</p>

Four of these flip-flops and a carry chain make a 4 bit counter. Pairs of counters with added rollover logic then produce the 00 to 59 and 00 to 23 ranges.

### Reusing hardware for the alarm

An alarm needs to store a time and let the user edit it, which our `RunningClock` and `SetTime` modules already do. The `Alarm` module instantiates both again, compares all six stored digits against the current time, and uses two registers to remember whether the alarm is armed and whether it is ringing. The current time keeps counting while the alarm is being edited.

![Block diagram of the Alarm module showing reused modules, digit comparators and state registers](docs/images/figure17_alarm_diagram.png)

### One press, one count

The board already debounces its push buttons, but a single press still lasts for millions of cycles at 50 MHz and would count over and over. `PulseGenerate` passes the signal through two flip-flops and compares their outputs to detect the moment of the press, giving a pulse exactly one cycle wide.

<p align="center">
  <img src="docs/images/readme/pulsegen_rtl.png" width="600" alt="RTL schematic of PulseGenerate with two flip-flops and an AND gate">
</p>

![ModelSim waveform where two long button presses each produce a single cycle pulse](docs/images/readme/pulsegen_wave.png)

*Signals from top to bottom are clock, reset, button (active low) and pulse. Each long press produces one short pulse.*

## Mode Control

The top level state machine reads two switches and decides what the buttons, counters and displays are connected to.

<p align="center">
  <img src="docs/images/figure19_alarmclock_state.png" width="420" alt="State diagram with running, set and alarm set states">
</p>

| `SW1 SW0` | Mode | Clock behaviour | Displays show |
| :---: | :--- | :--- | :--- |
| `00` or `10` | Running | Counting | Current time |
| `01` | Set time | Paused for editing | Current time |
| `11` | Set alarm | Counting in the background | Alarm time |

While editing, a second state machine in `SetTime` cycles through seconds, minutes and hours. Only the selected field can change and the other two are held.

## Verification

We simulated modules in ModelSim as we built upward, so that problems could be found in small blocks before integration. The system was then tested on the FPGA.

![ModelSim waveform of the hour counter rolling over from 23 to 00](docs/images/readme/hour_rollover_wave.png)

*The 24 hour counter rolling over from 23 to 00. The bottom two rows are the ones and tens digits in binary.*

| Module | What the waveforms check |
| :--- | :--- |
| [`FF`](docs/display_time_module.md#d-flip-flop-component) | Priority between reset, hold and enable |
| [`BCDCounter`](docs/display_time_module.md#base-counter-bcdcounter) | Counting, wraparound, hold and synchronous reset |
| [`BCDCounter60` and `BCDCounter24`](docs/display_time_module.md#bcd-counter-60-bcdcounter60) | Digit carries and rollover at 59 and 23 |
| [`RunningClock`](docs/display_time_module.md#running-clock) | Cascading between time fields |
| [`PulseGenerate`](docs/clock_input_handling.md#pulse-generate-module) | One pulse per button press |
| [`SetTime`](docs/set_time_state.md) | Field selection and signal routing |

## Controls

| Input | Function |
| :--- | :--- |
| `SW1`, `SW0` | Select the mode |
| `KEY3` | Hard reset of the time and alarm to 00:00:00 |
| `KEY2` | Select the next field (seconds, minutes, hours) |
| `KEY1` | Increment the selected field |
| `KEY0` | Arm the alarm in alarm set mode. Stops and disarms an armed or ringing alarm |
| `LEDR0` to `LEDR2` | Show running, set time or set alarm mode |
| `LEDR3` | Alarm armed |
| `LEDR4` to `LEDR9` | Alarm ringing |

## Build and Run

1. Create a Quartus Prime project for the DE10-Standard (device `5CSXFC6D6F31C6`).
2. Add the files in [`src/`](src) and set `AlarmClock` as the top level entity.
3. Set the VHDL input version to VHDL 2008, since some port maps contain logic expressions.
4. Assign pins using the DE10-Standard user manual, then compile and program the board.

## Next Steps

* Replace the power of two prescaler with a counter of exactly 50,000,000 cycles for an accurate 1 Hz tick
* Add the ModelSim testbenches and Quartus pin assignments to the repository

## Detailed Documentation

| Document | Covers |
| :--- | :--- |
| [Clock and Input Handling](docs/clock_input_handling.md) | Prescaler and pulse generator |
| [Display Time Module](docs/display_time_module.md) | Flip-flop, counters, decoder and running clock |
| [Set Time State](docs/set_time_state.md) | Time setting state machine and state table |
| [Set Alarm State](docs/set_alarm_state.md) | Alarm comparison, arming and triggering |
| [Top Level FSM](docs/top_level_alarmclock_fsm.md) | Mode control, signal routing and integration |

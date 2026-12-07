# Bathroom mirror controller (ESPHome / ESP32-C3)

> **Context for Codex and future maintainers.** Read this document and `mirror-controller-mini.yaml` before changing the firmware. This README describes the known physical setup, the intended behavior, and the behavior of the current implementation. Hardware details not verified from a schematic are marked as such. **Do not assume the firmware is safe to deploy solely because it builds.**

## Purpose and system boundaries

An existing, working bathroom mirror has a factory capacitive-touch controller for its LED backlight. The goal is to **add Home Assistant on/off control without removing the factory controller or disabling its manual touch functions**.

- The factory mirror electronics remain responsible for supplying and driving the LED strips, brightness control, and warm/cold CCT mixing.
- An ESP32-C3 SuperMini (4 MB flash), running ESPHome with ESP-IDF, emulates a **short capacitive touch** to toggle the mirror.
- The ESP32-C3 **observes** the warm and cold LED-channel PWM signals to infer whether the real light is on or off. It does **not** drive either LED strip directly.
- Home Assistant exposes an ESPHome `binary light` called **Подсветка зеркала**. The intended contract is: request a target power state, trigger at most one simulated tap if needed, and report real hardware state from feedback.
- Manual touch must continue working. A long touch is the factory brightness/CCT interaction, not an ESPHome dimming command. The present Home Assistant entity only supports on/off.

The actual firmware is `mirror-controller-mini.yaml`. The previously tested `xm319_monitor.h` file is **not included or referenced** by the current firmware.

## Hardware / connections

### Components

- ESP32-C3 SuperMini, configured as `esp32-c3-devkitm-1` / `esp32c3`, ESP-IDF.
- Factory mirror controller: **Eleganz EL-WS088D1-S5**, controlling separate warm and cold LED outputs; factory touch electronics are retained.
- Capacitive touch interface in the mirror: **XM319-1D-V02** (identified during investigation). A separate **EL-XM319-1** single-channel touch board was used for earlier bench experiments; **do not confuse that test board with the actual installed two-channel mirror**.
- An optocoupler used to couple a simulated touch to the factory touch input; approximately **1 pF capacitor** in the experimental touch-coupling arrangement.

### Logical wiring map

```text
                          FACTORY MIRROR ELECTRONICS
 Physical finger ---> [Factory capacitive touch sensor]
                                  |
                                  v
                         [Factory LED/CCT controller]
                           |                   |
                     Warm LED PWM         Cold LED PWM
                           |                   |
                    feedback tap          feedback tap
                           |                   |
                        GPIO6                GPIO7
                            \                 /
                             [ESP32-C3 / ESPHome]
                                      |
                               GPIO5 digital out
                                      |
                                [Optocoupler]
                                      |
                            capacitive touch coupling
                              (~1 pF, floating side)
                                      |
                         factory touch-sensing point

 Home Assistant <------ ESPHome encrypted native API ------> ESP32-C3
 ```

**Important limitations of this diagram:** it is a functional/block diagram, **not** a pin-by-pin electrical schematic. The exact optocoupler part number, resistor values, isolation topology, sensor IC pins, voltage levels on the PWM feedback taps, and supply/ground wiring are **not documented here as verified facts**. Do not invent them. Before changing wiring, confirm with measurements/photos and check that all ESP32 GPIO inputs stay within the board's safe voltage limits. Never connect raw 12 V LED outputs directly to ESP32 GPIOs.

### GPIO contract

| Pin | Firmware ID | Direction | Meaning |
| --- | --- | --- | --- |
| GPIO5 | `xm319_touch_output` | Output | Activates the optocoupler/touch emulator. Firmware turns it on briefly and then off. |
| GPIO6 | `warm_high_duty` | Input | Duty-cycle measurement for the **warm** LED channel. |
| GPIO7 | `cold_high_duty` | Input | Duty-cycle measurement for the **cold** LED channel. |

Do not reassign the GPIOs or invert their behavior without checking the assembled hardware. The current firmware uses regular GPIO input mode for the two feedback sensors.

## How on/off feedback works

Each channel uses ESPHome `duty_cycle` with `update_interval: 100ms`, and the values are **internal** (not exposed as separate HA sensors).

The measured quantity is **fraction of time that the GPIO reads HIGH**, not LED brightness. In the verified experimental setup, both monitored lines being HIGH almost all the time corresponds to the mirror being **OFF**, while at least one duty dropping below the threshold indicates **ON**. This apparently inverted interpretation is intentional; **do not change it to “duty > 0 means ON.”**

The 100 ms `interval` applies hysteresis to the latest sensor readings:

- If **either** channel has HIGH duty **< 98.5%**, the observed candidate becomes **ON**.
- Else, if **both** channels have HIGH duty **> 99.7%**, it becomes **OFF**.
- Otherwise, preserve the previous candidate to avoid chattering.
- A candidate must remain unchanged for at least **300 ms** before updating the accepted state (`mirror_known`, `mirror_on`).

Initial state starts **unknown**. After valid feedback has stabilized, `mirror_known = true`. The 98.5/99.7 thresholds and 300 ms debounce were carried over from physical tests; treat them as empirical values. Do not tune them merely for style or refactor convenience.

**Careful:** the existing code sets `candidate_since` when `observed_candidate` changes, and can accept an unchanged initial candidate after 300 ms from boot. Test startup carefully rather than assuming it requires 300 ms of continuously valid fresh measurements.

## Command path / state machine

```text
Home Assistant light ON/OFF
          |
          v
ESPHome binary light -> template binary output
          |
          v
script request_power(desired)
          |
          +-- reject if real state unknown
          +-- reject if command already pending
          +-- skip if real state already equals desired
          |
          v
set command_pending and target
          |
          v
interval loop / command_phase 0
          |
          v
GPIO5 ON (simulate touch) -> phase 1
          |
      >= 200 ms
          |
          v
GPIO5 OFF -> phase 2 (await PWM feedback)
          |
          +-- feedback reaches target -> SUCCESS
          |
          +-- elapsed >= 2200 ms -> TIMEOUT, NO RETRY
```

- `request_power` has `mode: single`, and also uses its own `command_pending` guard.
- `command_started` is set when the command is accepted. A pulse begins on the next interval iteration.
- The pulse lasts **at least** 200 ms (actual timing is quantized by the 100 ms interval).
- Timeout is **2200 ms from command acceptance**, not 2200 ms after touch release.
- The command is considered successful when feedback-derived `mirror_on` equals `command_target`. It does **not** attempt to distinguish a command-caused transition from a simultaneous manual touch.
- There is **no automatic retry**. A capacitive touch is a *toggle*, so a blind retry might turn a correctly toggled light back off (or on).
- `command_number`, `command_before`, duty readings, and timing are used for diagnostic logging.

## Current implementation caveat: reported HA state vs real state

The firmware currently updates its `light` from observed PWM feedback with:

```cpp
auto call = id(mirror_light).make_call();
call.set_state(observed);
call.perform();
```

This is a **light control call**, not a pure feedback publication method. It can invoke the light's output and thereby run `request_power` again; a command originating in HA can likewise cause an **optimistic light state update** before the mirror physically changes. As a result:

- `mirror_on` is the accepted, feedback-derived internal state.
- The HA light entity's displayed state should **not** be assumed to be perfectly authoritative in the current implementation.
- The guards may suppress unnecessary taps, but they do not establish a proper separation between reporting hardware feedback and requesting a change.
- **This is a known area for future engineering work**, not a claim that the current code already guarantees feedback-only reporting.

Any refactor must retain manual-touch detection, avoid output-command feedback loops, avoid optimistic false state reporting, and be validated against real hardware behavior. Do not silently “fix” it by publishing a desired state as if it were measured.

## Physical/manual behavior and constraints

- A manual short press toggles the factory controller and should be reflected after PWM feedback/debounce.
- A manual long press changes factory brightness/CCT. The ESPHome implementation does **not** command or measure the exact brightness, Kelvin temperature, or per-channel output setpoints; it only infers on/off.
- The original capacitive sensor must remain functional independently of Home Assistant and the ESP32.
- During physical tests, simulated short taps reliably toggled the assembled mirror, including repeated test cycles. This is **empirical test history**, not a formal guarantee for every environmental condition.
- There was an intermittent observation of **brightness/CCT continuing to change after a finger was released**. Capacitive coupling/loading is a plausible hypothesis, **not a confirmed root cause**. Investigate with hardware measurements before editing firmware to compensate.
- If mirror power is cut with the wall switch, ESP32 boot and feedback stabilization matter. The current firmware initializes its `light` with `restore_mode: ALWAYS_OFF`; this is a software startup setting, not proof of actual mirror state.
- The factory controller's behavior under power loss/restart, changes in brightness, or simultaneous human/ESP touches should be tested explicitly before claiming it is handled.

## Important software identifiers

| ID | Purpose |
| --- | --- |
| `mirror_known` | Whether an accepted hardware state has been established. |
| `mirror_on` | Last accepted ON/OFF state derived from PWM. |
| `observed_candidate` / `candidate_since` | Hysteresis/debounce candidate and timestamp. |
| `command_pending` / `command_target` | Current in-flight command and requested final state. |
| `command_before` | State when the command was accepted. |
| `command_started` / `command_phase` / `pulse_started` | Timed touch pulse and feedback-wait state machine. |
| `command_number` | Incrementing log-only command identifier. |
| `mirror_command_output` | ESPHome template binary output forwarding light requests to `request_power`. |
| `mirror_light` | Home Assistant-facing binary light entity. |

The Wi-Fi credentials, native API encryption key, and fallback access-point password come from ESPHome `!secret` references. **Never hardcode, expose, or commit their actual values.** `esphome/secrets.yaml` is ignored.

## Guidance for Codex / change checklist

1. **Read `mirror-controller-mini.yaml` as the source of truth for current code.** Use this README for intent and physical constraints; if they diverge, report the discrepancy rather than assuming the README or firmware is automatically correct.
2. Keep the factory controller in charge of brightness and CCT. Do not replace the two PWM feedback inputs with direct drive outputs or introduce unrequested dimming controls.
3. Preserve the GPIO5 touch-toggling semantics, GPIO6/GPIO7 feedback semantics, pulse duration, hysteresis, debounce, and no-retry principle unless a physical test justifies changing them.
4. Distinguish **desired/commanded state**, **measured/accepted hardware state**, and **HA-reported state** in any implementation and in tests.
5. On a timeout, do not assume the device stayed unchanged. Report the latest observed state and do not send a second tap automatically.
6. Treat boot, Wi-Fi/API reconnect, manual touch, rapid repeated requests, simultaneous user and HA actions, and physical power interruption as explicit edge cases.
7. For changes affecting touch hardware or voltage sensing, request physical measurements/confirmation instead of inventing resistor, pin, capacitor, polarity, or supply values.
8. Keep diagnostic logs useful: target, before/after state, PWM readings, pulse timings, success/timeout. Avoid logging credentials.
9. Validate ESPHome configuration/build with the user's ESPHome version (e.g. `esphome config esphome/mirror-controller-mini.yaml` and `esphome compile esphome/mirror-controller-mini.yaml` from a properly configured environment with secrets available). Static analysis alone cannot validate touch timing.
10. After deployment, test: boot with mirror on and off, manual short taps, manual long presses/CCT, HA ON and OFF, repeated same-state commands, commands during an in-flight command, and timeout/no-retry behavior. Confirm both real light state and HA representation.

**Design principle:** this project is a feedback-aware *touch-button emulator*, **not** a replacement LED driver.

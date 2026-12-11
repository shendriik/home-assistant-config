# Bathroom mirror controller (ESPHome / ESP32-C3)

> **Context for Codex and future maintainers.** Read this document and `mirror-controller-mini.yaml` before changing the firmware. This README describes the known physical setup, the intended behavior, and the behavior of the current implementation. Hardware details not verified from a schematic are marked as such. **Do not assume the firmware is safe to deploy solely because it builds.**

## Purpose and system boundaries

An existing, working bathroom mirror has a factory capacitive-touch controller for its LED backlight. The goal is to **add Home Assistant on/off control without removing the factory controller or disabling its manual touch functions**.

- The factory mirror electronics supply and drive the LED strips, including the factory dimming and warm/cold CCT mixing. ESPHome adjusts a common V+ feed through GPIO4 → MCP1416 → IRF4905.
- An ESP32-C3 SuperMini (4 MB flash), running ESPHome with ESP-IDF, emulates a **short capacitive touch** to toggle the mirror.
- The ESP32-C3 observes the warm and cold LED-channel PWM signals at V− independently of the common V+ dimming.
- Home Assistant exposes the template entity `light.mirror_backlight` called **Подсветка зеркала**. The intended contract is: request a target power state, trigger at most one simulated tap if needed, and report real hardware state from feedback.
- Manual short touch toggles power. Long touch still controls factory brightness and CCT. The Home Assistant slider sets the common V+ brightness.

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
| GPIO4 | `mirror_pwm` | LEDC output | Common V+ dimming at 1000 Hz. LOW opens the P-MOSFET and HIGH closes it. |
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
HA template light -> ESPHome mirror_power action
          |
          v
script request_power(desired)
          |
          +-- reject if real state unknown
          +-- reject if command already pending
          +-- skip if real state already equals desired
          |
          v
set command_pending and target; apply selected PWM before an ON tap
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

## Brightness and Home Assistant feedback

HA's native ESPHome light integration sends a brightness adjustment as an ON command with a brightness parameter. The template light in `packages/mirror.yaml` routes brightness to its own `set_level` action. The ESPHome brightness action accepts changes only while the mirror is confirmed ON. Use a power-only `light.turn_on` to turn the mirror on from OFF.

- `base_brightness` is stored in ESP32 preferences. `scheduled_brightness` is temporary and starts at zero. Home Assistant may prefix their entity IDs with the device or area name. Both can be renamed in the entity registry to `number.base_brightness` and `number.scheduled_brightness`.
- Factory/manual ON uses base brightness. An accepted HA ON selects scheduled brightness if nonzero, or base brightness otherwise, and applies it before the tap. The slider changes the applied brightness without writing either setting.
- A confirmed OFF or an ON timeout with confirmed OFF resets PWM to base. The signed `mirror_feedback` sensor publishes power and the last applied brightness together. Positive means ON, negative means OFF. HA shows brightness on its standard light UI while the light is ON.
- LEDC starts with GPIO4 LOW. ESPHome applies `max(mirror_min_duty, brightness^mirror_gamma)` as the MOSFET on-time fraction, with brightness normalized to 0–1. At 100% GPIO4 stays LOW. Confirm on the assembled mirror that the minimum PWM gives visible light.
- Set `input_datetime.mirror_night_start`, `input_datetime.mirror_day_start`, and `input_number.mirror_night_brightness` in HA. Equal times select day. HA restores the intended schedule on startup and ESPHome reconnect. The motion automation uses `light.mirror_backlight`; update dashboard and UI automation references to the retired light if present.
- ESPHome logs commands and their feedback with a shared request ID. The `mirror` tag includes DEBUG PWM calculations, INFO state changes and WARN rejections or timeouts. HA schedule logs are available in the raw log under `mirror.schedule`.

## Physical/manual behavior and constraints

- A manual short press toggles the factory controller and should be reflected after PWM feedback/debounce.
- A manual long press changes factory brightness/CCT. The ESPHome implementation does **not** command or measure the exact brightness, Kelvin temperature, or per-channel output setpoints; it only infers on/off.
- The original capacitive sensor must remain functional independently of Home Assistant and the ESP32.
- During physical tests, simulated short taps reliably toggled the assembled mirror, including repeated test cycles. This is **empirical test history**, not a formal guarantee for every environmental condition.
- There was an intermittent observation of **brightness/CCT continuing to change after a finger was released**. Capacitive coupling/loading is a plausible hypothesis, **not a confirmed root cause**. Investigate with hardware measurements before editing firmware to compensate.
- If mirror power is cut with the wall switch, ESP32 boot and feedback stabilization matter. The HA light becomes available after ESPHome publishes the first confirmed hardware state.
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
| `mirror_feedback` | Signed feedback report carrying accepted ON/OFF and applied brightness. |
| `request_number` | Incrementing log identifier for HA commands and brightness setting changes. |

The Wi-Fi credentials, native API encryption key, and fallback access-point password come from ESPHome `!secret` references. **Never hardcode, expose, or commit their actual values.** `esphome/secrets.yaml` is ignored.

## Guidance for Codex / change checklist

1. **Read `mirror-controller-mini.yaml` as the source of truth for current code.** Use this README for intent and physical constraints; if they diverge, report the discrepancy rather than assuming the README or firmware is automatically correct.
2. Keep the factory controller in charge of its channel PWM and CCT. Keep V+ dimming separate from the two V− feedback inputs.
3. Preserve the GPIO5 touch-toggling semantics, GPIO6/GPIO7 feedback semantics, pulse duration, hysteresis, debounce, and no-retry principle unless a physical test justifies changing them.
4. Distinguish **desired/commanded state**, **measured/accepted hardware state**, and **HA-reported state** in any implementation and in tests.
5. On a timeout, do not assume the device stayed unchanged. Report the latest observed state and do not send a second tap automatically.
6. Treat boot, Wi-Fi/API reconnect, manual touch, rapid repeated requests, simultaneous user and HA actions, and physical power interruption as explicit edge cases.
7. For changes affecting touch hardware or voltage sensing, request physical measurements/confirmation instead of inventing resistor, pin, capacitor, polarity, or supply values.
8. Keep diagnostic logs useful: target, before/after state, PWM readings, pulse timings, success/timeout. Avoid logging credentials.
9. Validate ESPHome configuration/build with the user's ESPHome version (e.g. `esphome config esphome/mirror-controller-mini.yaml` and `esphome compile esphome/mirror-controller-mini.yaml` from a properly configured environment with secrets available). Static analysis alone cannot validate touch timing.
10. After deployment, test: boot with mirror on and off, manual short taps, manual long presses/CCT, HA ON and OFF, repeated same-state commands, commands during an in-flight command, and timeout/no-retry behavior. Confirm both real light state and HA representation.

**Design principle:** the ESP32 emulates touch with hardware feedback and dims both LED strips over the common V+ feed.

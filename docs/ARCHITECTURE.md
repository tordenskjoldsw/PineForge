# Architecture

## Crates

Four, and the split is what decides what can be tested without a watch.

- `pineforge-state`: product state and protocol logic. No Embassy, no nRF, no
  drawing. Every rule that fails silently - a settings invariant, a paginated
  list's arithmetic, what a dismissal does to the notification cursor - lives
  here and is tested on the host.
- `pineforge-ui`: every screen, drawn against `Canvas`, which borrows any
  `Surface`. On the watch that is the panel; in a test it is a recording buffer,
  so layout and the opaque-drawing contract are checked on the host too. The
  `diagnostics` feature is the only thing that pulls in Embassy, because timing
  a transition needs a clock. `registry::Screens` owns one of every screen and
  answers which one a `ScreenId` names - the display task holds no screen table
  of its own, and the host tests walk `ScreenId::ALL` through the same registry,
  so a screen that exists is a screen they check.
- `pineforge-services`: the sensor drivers that speak over a bus, and the
  runners that own their lifecycle and cadence. Generic over the `embedded-hal`
  traits they need, and given their IPC endpoints rather than reaching for
  globals, so a host test hands a runner a table of register answers and its own
  channels. `defmt` is a feature here, off in tests, because its macros need a
  logger at link time.
- `pineforge`: the firmware. Peripherals, tasks, and the composition root - the
  part that genuinely cannot run anywhere but the watch.

**The rule the split enforces:** if a piece of logic can be wrong without being
visibly wrong, it does not belong in the firmware crate. The boundary costs
about 1.2 KiB of flash in lost cross-crate inlining, which is the price of being
able to fail a build instead of noticing on the wrist.

## Layers within the firmware crate

- `board`: immutable PineTime hardware facts, especially pin assignments.
- `drivers`: the devices that cannot leave. The backlight and the motor are
  GPIO writes with no bus to abstract; touch and the external flash are generic
  but owned by tasks with no runner half, so they stay with their owners.
- `ipc`: the bus between tasks - channels, watches, signals, and the reasoning
  for each one's depth. Declarations only.
- `tasks`: everything the executor runs. Binds board resources and IPC
  endpoints to a runner, or does the work itself where there is no portable
  half.
- `main`: composition root only; owns concrete peripherals and scheduling.

**The rule between a runner and its task, and which way it runs.** A runner in
`pineforge-services` owns a subsystem's lifecycle and cadence and exposes
`run()`; the task is the few lines that hand it a concrete bus, its endpoints,
and a spawn. `AccelerometerRunner` and `HeartRateRunner` are the shape - both
generic over `I2c`, both taking a `MotionPorts` or `HeartRatePorts` rather than
naming a static.

The rule is one-directional: **a task needs no runner half.** Where there is
nothing portable to extract - a motor that pulses, a watchdog that is petted,
deadline arithmetic that only `embassy-time` can do - the task is the whole
subsystem and no wrapper is invented for symmetry.

**Why this is a crate and not a directory.** It was a directory, `src/services/`,
and the boundary was held by `scripts/check-layers.sh` grepping it for the
string `embassy_nrf`. That is a spelling rule: a runner reaching the chip
through `crate::drivers::backlight` would have passed it untouched. It also
never delivered the testability it was justified by - the firmware crate is
`no_main` and depends on `embassy-nrf`, so `cargo test` could not build it at
all, and `src/` had no test in it. Cargo checks the boundary now, and the
runners have host tests.

The ports are the other half of that change. A runner used to reach directly
for the `ipc` statics, which is what tied it to the binary; each now takes its
endpoints capacity-erased, so the firmware hands it the real bus and a test
hands it one of its own.

`scripts/check-layers.sh` still holds what cargo cannot see: that `ipc` declares
no task, that the runner crate's manifest has not quietly grown a chip
dependency, and that every task module is spawned from `main.rs`, so the layer's
contents and the composition root cannot drift apart.

## RAM

65,528 bytes, filled from both ends. Statics grow up from the bottom and are
exact - the linker vends every byte, and CI holds the total to a budget. The
stack grows down from the top and is not exact: it moves with call depth, and
the deepest it goes depends on which paths overlap.

Two decisions follow, and they are separate:

- **`flip-link` links the stack below the statics** rather than above them. On
  the default layout an overflow grows down into `.bss` and silently overwrites
  a suspended task's state, so the watch misbehaves later and elsewhere.
  Flipped, it grows out of RAM into unmapped addresses and faults at the point
  of overflow. Rearrangement only; no runtime cost.
- **The firmware measures its own high-water mark.** `src/boot/stack.rs` paints
  the region before `main` and the watchdog task reports the deepest point
  whenever it grows, and a diagnostics build shows it on screen. Reading it for
  the *pairing* peak takes one precaution that is easy to miss: the bond lives in
  external flash and survives a DFU, so flashing a build and reconnecting runs no
  key exchange at all. The phone has to forget the device first, or the mark that
  comes back is an ordinary connection's - which is exactly how a 13,000-byte
  reading once set this budget 456 bytes too loose and broke pairing. Async is why the reserve can be modest at all: a task's
  state across its await points lives in a static the compiler sized exactly -
  `ble::run::POOL` is 12 KiB of it - so the stack only has to cover the deepest
  synchronous chain plus interrupts, not a worst case per task the way
  per-task stacks would.

The RAM budget in CI is not a design target. It is the hardware ceiling minus a
stack reserve, and raising it means measuring rather than deciding.

The peak is measured, and it moves: **16,900 bytes** before the heart-rate and
weather services existed, **17,292** with both, and **17,364** on the shipping
`1.0.2` image, the highest reading so far. Roughly 200 bytes a service,
which is the half of a service's cost that is easy to miss - the other is the
attribute table it takes out of the statics. Adding a BLE service therefore
means re-measuring, not just checking the budget.

The reserve is 18 KiB, so a build spending the whole ceiling keeps 6.2 % over
the peak and the shipping image keeps 7.8 %. The margin is not decoration: that
figure is one reading, and DFU, a notification arriving mid-pairing and the
alarm path are all outside it.
That distinction was learned the expensive way: a budget set as a target once
permitted statics 672 bytes past the point that already made every pairing
attempt reboot the watch, and every gate stayed green while it happened.

What the reading does not cover is DFU. A transfer streaming into external flash
is the other deep path, and the mark cannot survive a completed update because
the reboot clears it - aborting a transfer part-way and reading the mark would
settle it. Part of the 22 % margin is held for that.

## Concurrency model

Embassy is the runtime. Each stateful peripheral is assigned to one long-running
owner task. The production firmware has:

- input task: owns the touch controller and publishes `UiEvent` values
- accelerometer runner: exclusively owns the BMA42x, its interrupt and its step
  counter, including the reset the day boundary asks for; the concrete Embassy
  task only binds PineTime peripherals and its ports and starts the runner
- heart-rate runner: exclusively owns the HRS3300, its 100 ms
  acquisition cadence, and its power transitions
- power task: owns the inactivity deadlines and publishes the system power state
- battery task: owns the SAADC and both charger-status inputs
- display task: owns the LCD and backlight, consumes UI events, and renders the
  active `Screen`
- storage task: owns the external flash and serializes settings, clock
  checkpoints, bonds, and DFU writes
- BLE task: owns the radio and stack, the persistent runtime radio gate, GATT
  services, pairing, time sync, music, and the DFU protocol
- button task: owns the side button, including back, panel-off, and held reset
- vibration task: owns the motor and plays bounded haptic patterns
- watchdog task: feeds the watchdog inherited from the bootloader

Use bounded `embassy-sync` channels for events. The current UI channel has a
fixed capacity of eight events. Never share the display or SPI peripheral
behind a global mutex merely for convenience; prefer single-owner tasks and
message passing.

Long-running subsystems follow Embassy's runner pattern: executor-independent
runner objects in `pineforge-services` own their state and expose `run()`, while
small concrete task functions bind board peripherals and IPC endpoints and spawn
them. PineTime-specific register
sequences are cross-checked against InfiniTime and Bosch's Sensor API; their
central FreeRTOS `SystemTask` architecture is not copied into the async design.

The touch controller and accelerometer are an intentional exception at the bus
transport boundary because PineTime wires both devices to the same TWIM
peripheral. They receive independent `embedded-hal-async` I²C device handles
backed by Embassy's blocking shared-bus adapter. Short transactions are
serialized on the single thread executor. The latency-sensitive CST816S path
uses `BlockingAsync` directly, while motion additionally uses `YieldingAsync`
to preserve cooperative scheduling. Each driver still owns its local state,
and no driver can access another device.

The board layer programs TWIM with InfiniTime's nRF52832 workaround value of
approximately 390 kHz instead of the faulty exact-400-kHz timing. Every shared
transaction uses Embassy's bounded blocking API with a 10 ms timeout before it
is adapted to async device drivers, preventing a frozen peripheral from
starving the cooperative executor until the bootloader watchdog resets it.

## Power policy

The pure `SystemPowerPolicy` lives in `pineforge-state`, independently from
Embassy and hardware. A dedicated coordinator owns inactivity deadlines and
publishes the latest `SystemPowerState` through an Embassy `Watch`. Input sends
activity commands through a bounded channel; display and motion independently
subscribe to the resulting state. The display task only applies LCD and
backlight transitions and no longer decides global policy.

A validated `PowerConfig` supplies the persisted dim and sleep timeouts without
changing consumers or hardware boundaries. The same coordinator boundary is
reserved for typed wake locks and a future nRF power backend. Wake fully
redraws the active screen before enabling the backlight, preventing stale
framebuffer content from becoming visible.

The persisted wake-gesture picker offers independent switches for single tap,
double tap, and raise wrist, so any combination can be active. The side button
and charger remain unconditional wake sources even when all three switches are
off. While the panel sleeps, the input task discards every touch except an
enabled CST816S gesture, including the complete touch that caused wake so it
cannot activate the screen underneath. Whenever raise wrist is enabled, the
motion service maintains InfiniTime's eight-sample, 10 Hz BMA42x history before
and during sleep. The hardware-independent detector compares the stable newest
pair with the stable pair from roughly 0.6 seconds earlier and requires a
rotation of more than roughly 45 degrees into the PineTime viewing orientation.
Without raise wrist, the tilt sampling is suspended while sleeping, so touch-only
combinations do not pay its power cost. The step counter is still read on a slow
cadence throughout - see the section on the step count below, and note that
"suspended while sleeping" once meant the counter too, which quietly cost a
companion every step taken while the watch was dark.

The battery task owns SAADC plus PineTime's two active-low charger inputs, and
**watches both of them for changes**. Which one moves when a watch is set down
depends on how full it is: a flat one starts charging and moves both, but a
nearly full one never enters constant current, so the charge indication stays
put and external power is the only thing that changes. Watching one and merely
reading the other - the charge pin here, the power pin in InfiniTime - misses
one of those two cases each. A change on either pin also sends a
`PowerCommand::UserActivity`, so the watch lights up when it is set down, which
is what InfiniTime's `GoToRunning()` does on the same event.

What the pins *mean* is not decided in the task. `ChargerPins` in
`pineforge-state` turns a pair of levels into `charging`, and `PowerSource`
turns a `BatteryStatus` into the `CHG`/`PWR`/`BAT` tag the watchfaces show -
each with host tests over all four pin combinations, including the two that
only occur when something is wrong. Charging requires *both* pins: the charge
pin has no pull, so an unpowered charger can leave it floating, and that pair
must not read as a watch charging on a desk.

The battery task owns SAADC plus PineTime's active-low charge-status and
external-power inputs. It uses Embassy one-shot conversions every ten minutes
while discharging in production, every minute on external power, and every 30
seconds in diagnostics. Charger edges publish power flags immediately without
taking a capacity sample. A hardware-independent estimator applies the
InfiniTime direction rule and limits visible movement to one percentage point
per elapsed minute. This keeps diagnostic cadence from accelerating capacity
changes and prevents charger terminal voltage from becoming an immediate
percentage jump. The diagnostics UI retains raw millivolts for validation;
future low-voltage protection must continue to use that raw measurement.

Heart-rate acquisition is part of the production firmware. The HRS3300 register
layer owns explicit configure, power-up, coherent register-block reads, and
power-down operations; BPM processing stays outside the driver. An
executor-independent runner owns the 100 ms acquisition cadence and sensor
lifecycle. It samples at the cadence used by InfiniTime and decodes coherent
HRS and ambient-light values from the same eight-byte transaction. Diagnostics
publishes the paired raw sample to the UI only once per second, keeping display
traffic independent from signal acquisition; production feeds the same 10 Hz
stream directly into the PPG processor. Board startup uses one-shot Embassy
signals to enforce touch, then motion, then heart-rate shared-bus
initialization, matching PineTime's proven sequential peripheral bring-up
rather than racing any clients at boot. The runner is deliberately independent
of the system power state: a reading has to be able to happen while the watch
is asleep, or a background interval means
nothing on a watch that sleeps twenty seconds after every touch. It used to
abandon a measurement the moment the display went dark, in three places, which
made the periodic setting effectively unreachable - the same shape of bug as a
charger reading that only arrived while the panel was on. What limits the
sensor now is the setting alone. Settings and background-measurement policy
belong above this runner rather than in the register driver.

Heart-rate acquisition is command-driven and disabled by default. The pulse app
asks for a reading now with `MeasureNow` and gives up on one with `Stop`;
neither disturbs the background setting. That setting is a single list, as
InfiniTime presents it - off, continuous, then intervals from thirty seconds to
thirty minutes - where continuous is an interval of zero rather than a mode
beside them, so the service needs no second persisted concept to honour it.
Interval and on-demand sessions stop after their first validated result (or
after the acquisition limit), but continuous mode keeps the sensor and PPG
window active and publishes every later validated BPM result. The watchface
therefore keeps updating after the first value without flashing back to a
measuring state between estimates, matching InfiniTime's foreground
acquisition behavior. The runner remains the sole sensor owner and always
disables the conversion engine and LED when a session ends. This command
boundary is independent from display rendering; persistent disabled, on-demand,
continuous, and periodic policies all reach the same runner through it.

The PPG processor is hardware-independent and heapless. It uses a
64-sample window at 10 Hz, linear detrending, a four-stage 0.5--4 Hz band-pass,
a generated Hann window, an in-place real FFT, unique-peak and signal-to-noise
validation, and three consistent overlapping windows before publishing a
40--230 BPM result. Host tests exercise synthetic 60 and 120 BPM signals plus
constant, competing-frequency, and ambient-light rejection. Raw samples remain
visible while the first 6.4-second window is collected; validated analysis
results then replace them in the same partial-redraw diagnostics UI row. The
production UI receives only session state and validated BPM results.

## The display task: ingest before render

The task's event loop has two halves, and the order between them is a
correctness property rather than a style.

**Ingest** runs first and may never be skipped. Every model the task owns - the
status corner, and the shared `WatchState` the watchface renders - absorbs the
event here. An event is consumed from `UI_EVENTS` whichever way the rest of the
loop goes, so a model that misses one never sees it again: a dropped reading is
not shown late, it is not shown at all.

**Render** runs second and may be skipped freely. A sleeping watch paints
nothing, a modal claims the panel, an event that reaches no screen draws
nothing. All of those are `continue`, and all of them are safe precisely
because the models above are already current.

`AppEvent::is_reading()` is what tells the two halves apart. A reading is a fact
about the watch rather than something addressed to whichever screen is up, and
the watchface is the only screen that keeps one, so it is applied once during
ingest instead of being routed through the active screen. Ordinary repaint
ticks are the exemption: the display task raises them itself only while awake.
A running countdown adds one deliberate deadline to the sleeping select, so
reaching zero becomes an input that wakes the UI rather than a repaint that
waits until something else does.

This ordering is what a firmware bug came down to. The dispatch to the active
screen sat below the sleep gate, and the one path that fed the face directly
covered two event kinds and only while the face was *not* showing - so the
ordinary case, face showing and watch asleep, dropped every reading it
received. With sleep at twenty seconds and a battery sample every ten minutes,
that was nearly all of them: the percentage sat where it was at boot, and a
charger on the pad never turned `BAT` into `CHG`, because that reading arrives
exactly when the panel is off. `WatchState`'s host tests now assert that
anything the state absorbs is something `is_reading()` routes to it.

## What an effect earns, and what it does

The display task resolves a gesture into an `AppEffect` and then has to answer
three questions about it: which haptic acknowledges it, how much of the panel it
owes, and whether the repaint cadence restarts. Those answers are
`AppEffect::plan()` in `pineforge-state`, and they are host-tested.

They used to be written out per arm, and that is what made the dispatch long
enough to need `allow(clippy::too_many_lines)`: ten arms each ending in some
arrangement of the same three things, so a repaint became something you could
forget rather than something the effect declared. Collapsing them removed 1,284
bytes of flash - the duplication was real code, not just noise.

What stays in the task is what is not a decision: confirming an image, resetting
the core, sending on a channel, entering the screen that navigation landed on.
One override survives and is documented at both ends - a countdown that reaches
zero on the touch that started it swaps the acknowledging tick for the alarm,
which is the timer model's answer rather than the effect's.

Every repaint reaches the panel through one `paint` function, including the ones
outside the effect dispatch: the first draw at boot, the redraw on wake, the
screen coming back from behind a modal. That is the one place naming
`Canvas::new(&mut display)` and the watchdog closure.

## The version reported over BLE is a protocol field, not a label

The firmware revision this watch reports is read by Gadgetbridge as a statement
of what it can handle, and what it sends back changes accordingly. Below `0.15`
a notification arrives as the message body alone, with the sender discarded on
the phone before it is ever transmitted; from `0.15` it arrives as
`title NUL body`, which is the shape the notification parser has always split
on. So the sender's name reaching the watch at all is a consequence of that
number, not of anything in the parser. Weather is the second gate: nothing below
`1.8`, CBOR-framed through `1.13`, and the simple binary form this firmware
reads from `1.14`.

That number was the release number for a while, which is why the release skipped
from `0.6.2` to `0.15.0` and then to `1.14.0`. It is a separate constant now -
`COMPANION_PROTOCOL_VERSION` in `build.rs` - because a project cannot both
choose its own version and let a companion's feature gates choose it. The two
say different things: one names a protocol generation this firmware answers for,
the other names this project's work. A watch running PineForge `1.0.0` reports
`1.14.0`, and shows `1.0.0` beside its commit on the About screen.

The constant is not free. The guard beside it refuses a value below `0.15`,
because notifications would silently lose their sender again, and anywhere in
`1.8` to `1.13`, because Gadgetbridge frames weather as CBOR there and only the
simple form is implemented. A value landing in that gap would have a phone
sending packets the watch cannot decode and saying nothing about it, so it fails
the build instead of the wrist. Raising it means checking what a companion does
differently above the new number first.

It is written as a bare triple with no build metadata, because the parser on the
other end calls `Integer.parseInt` on each component with nothing around it -
the `0.6.2+8` that used to go out there threw on `2+8`, and the device was never
registered at all.

## The one bus that runs outwards

Every channel in `ipc` carries a subsystem reporting to the display: a battery
reading, a notification, a DFU result. Music control is the first that goes the
other way, and it is worth naming because the shape is different.

A control on the watch puts a `MusicControl` on `MUSIC_CONTROL`, and the BLE
task turns it into one notified byte on the music service's event
characteristic. Two rules keep that honest. The channel is **emptied when a
connection opens**, so a button pressed with no phone connected cannot fire
minutes later on reconnect - the same reasoning that stops a DFU flash result
from one connection being reaped by the next. And the sender uses `try_send`,
so a stalled radio drops the command rather than blocking a repaint: a dropped
transport command is a button that did nothing, which is recoverable by
pressing it again.

The state comes back on a `Watch` rather than a channel. The phone reports one
field per characteristic, so a track change arrives as a burst of writes; a
bounded channel would have to block the GATT loop or drop one, and a dropped
write leaves the wrong artist standing under the right title. The BLE task
assembles the record and publishes it whole, so a subscriber that misses an
update misses nothing.

The wall clock uses the same latest-value primitive with three possible
producers: a valid BLE Current Time write, TIME/DATE APPLY, or boot restoration
from storage. A BLE connection by itself changes nothing. The display task
anchors any accepted calendar value to its absolute Embassy uptime and uses it
immediately; the storage task independently observes that complete reference
and persists it, so UI code never owns the flash.

There is no battery-backed RTC in this design. The external-flash record is a
calendar checkpoint, not an estimate of powered-off duration: after a reboot
the saved value resumes from the new monotonic zero. An hourly checkpoint limits
loss across an uncontrolled reset, while every manual or BLE update is written
immediately. The next valid phone update intentionally replaces the restored or
manual anchor.

The persisted Bluetooth enable flag travels on the settings `Watch`; display,
power and BLE are its three fixed subscribers. Storage publishes that snapshot
before any potentially long first-boot data-area format, so a saved OFF state
never advertises briefly during formatting and the default ON state is not held
offline waiting for it.

The controller runner remains alive in both states so it can process a clean
advertising cancellation or disconnect and can resume without rebuilding the
stack or losing the installed bond. The sibling radio-gate future selects the
active advertise/GATT future against a settings change. Selecting OFF drops an
advertiser (which Trouble cancellation-stops) or the last live connection
handle (which requests a disconnect), then publishes `BleState::Off`. The UI
refuses to change the setting while a DFU transfer is active.

**Where the elapsed time is anchored, and why it has to be there.** The phone
writes a position when it changes, not once a second, so the watch keeps it
moving itself. It does that by storing the position with the uptime it arrived
at rather than by counting seconds - the music screen does not hold the panel
on, so a counter would fall behind by exactly however long the watch slept. The
anchoring happens in the *display* task, not the BLE task, and that is not a
detail: the two tasks read their clocks from different zeros, and the elapsed
time is a difference between two readings. Only the task that raises the tick
can supply the base the tick uses.

## The step count, and the day it belongs to

The count is the sensor's own: the BMA42x feature engine keeps it, and it
survives the watch sleeping because nothing stops the sensor - see the note on
`AccelerationPowerMode::Off` for why it is never powered down.

What the sensor does not have is a calendar. Without a day boundary the "day's
steps" every gauge divides against the goal is really the count since the last
boot, and it only ever climbs. So the boundary is told to it: the display task
holds the wall clock, notices the date change on a tick, and raises `STEP_RESET`;
the motion runner serves it, because it is the only owner of the sensor, and
publishes the resulting zero at once rather than waiting for the next ordinary
read.

`StepDay` in `pineforge-state` is the whole policy, and its one rule worth
stating is that **the first date is never a rollover**. A watch boots with the
counter at zero and often without knowing the date at all; treating the first
one it learns as a new day would throw away every step taken since boot, every
time the clock was synchronised.

The reset is raised from a tick, and ticks stop while the watch sleeps - so a
midnight crossed in the dark lands at the first wake after it. That is the cost
of not running a timer purely to notice midnight.

**The count leaves the watch as well.** `InfiniTime`'s motion service is
declared with the one characteristic anything reads: the step count, a
little-endian `u32` of steps so far today. Gadgetbridge subscribes to exactly
that on connect and stores the difference against what it already holds for the
day; the branch that ends a day only runs when the watch reports a zero, which
is what makes the midnight reset a protocol requirement rather than a nicety.
The raw X/Y/Z characteristic `InfiniTime` declares beside it is not, because
Gadgetbridge has the line that would subscribe to it commented out against its
own issue 2527 - so declaring it would cost attribute-table RAM for something
nothing reads. Six of the music service's twelve are missing for the same
reason.

The count travels to the BLE task on its own `Watch` rather than through
`UI_EVENTS`, which the display task alone consumes. A `Watch` because only the
latest matters and a missed one costs nothing: the count is cumulative, so the
next reading carries whatever the last would have said.

## Countdown deadline and alarm ownership

The timer is not decremented by UI ticks. `TimerState` stores one monotonic
deadline while running and one remaining duration while paused; every displayed
second is derived from those values. The display task already owns the retained
screen models, Embassy time and the system-modal boundary, so it schedules that
deadline beside its normal repaint wake instead of adding a second task and an
IPC copy of the same clock. This also avoids another statically allocated task
future in the nRF52832's tight RAM budget.

The deadline remains in both the awake and sleeping `select`. Crossing it once
changes the retained model to `Expired`, latches the distinct alarm haptic and
raises `Modal::TimerExpired`; showing that modal sends the existing activity
command, which wakes the power coordinator and panel. Pairing, DFU and storage
formatting outrank the alarm, but `ModalState` retains a pending bit and restores
the alarm when the higher-priority flow closes. Only deliberate touch, swipe or
side-button input dismisses it; Bluetooth state changes cannot acknowledge an
alarm on the user's behalf. The alarm repeats for about five seconds, and the
same acknowledgement sends a cancellation signal so the motor stops at once.

## UI contract

Screens implement the `Screen` trait. A screen receives hardware-independent `UiEvent` values, updates its private state, renders through an `embedded-graphics` draw target, and may return a high-level `ScreenAction`. It does not own or access touch, SPI, BLE, or sensor peripherals directly. Watchfaces will use the same boundary with application state supplied by services.

## Memory policy

- no heap
- no full-screen RGB565 framebuffer
- fixed-capacity `heapless` containers
- bounded channels
- stack usage inspected from linker map
- release builds use LTO and size optimization

CI enforces capacity budgets rather than early-project baseline sizes.
Production is limited to 456 KiB of flash and diagnostics to 460 KiB, and both
to 47,096 bytes of static RAM. Size changes remain visible in CI output even
when they stay below the limits.

The two are not the same kind of limit, because they fail in opposite ways:

- **RAM** is the tight one, and it is not a target. It is the 65,528-byte
  region minus an 18 KiB stack reserve, and that reserve stands against a
  measured 17,364-byte pairing peak - a hardware observation read off the
  watch's own screen, not a build output. A static that outgrows what is left
  eats into the stack, and the failure is silent, on hardware, and late.
  Diagnostics is held to the same ceiling rather than a looser one: it pairs
  over the same radio with the same elliptic curve underneath, and an
  instrumented image that cannot pair is no use for diagnosing pairing.
- **Flash** is the loose one, and it is a target. An image that outgrows the
  475,104-byte slot is refused by imgtool at packaging time, so the worst case
  is a build that produces nothing. The budget exists to catch unnoticed
  growth, not to prevent a failure. The earlier 360 KiB target left 104 KiB of
  the slot unused and had begun shaping features rather than catching bloat.

BLE remains the dominant flash contributor: a build without default features is
roughly a third of a production image.

**What this document does not carry is the current size.** It used to, and both
numbers had drifted by the time anyone read them - flash by over 20 KiB, which
was the difference between the comfortable margin the text described and the few
hundred bytes actually left. A measurement in prose is a measurement nobody
re-runs. `scripts/check-size.sh` prints both figures against both budgets on
every CI run and locally in one command:

```bash
./scripts/check-size.sh "" 466944 47096          # production
./scripts/check-size.sh diagnostics 471040 47096 # diagnostics
```

Those four numbers are the size job's matrix in `.github/workflows/ci.yml`,
which is where they are maintained. The pair written here has been stale before,
through two budget raises, so read them there before trusting them here.

The display-transition scratch holds 4,320 bytes - nine 240-pixel rows of
RGB565. It is the one large allocation whose size trades purely against render
time, because the screen is composed once per stripe, and it came down from
twelve rows to six when the other side of that trade turned out to be pairing.
Three came back from the display interface's buffer, which went from 2,040 bytes
to 510 for a measured 3 to 4 ms per slide, so the stack paid nothing. BLE and
DFU capacity reductions require a complete OTA hardware test because their
previous undersizing caused an end-of-transfer deadlock.

The four largest static allocations are the BLE task future, the BLE packet
pool, this scratch, and the Nordic controller memory; together they hold about
two thirds of static RAM. Every screen in the firmware shares the display task
future rather than owning one future apiece. Measure with:

```bash
rust-nm --print-size --size-sort --radix=d \
  target/thumbv7em-none-eabihf/release/pineforge |
  awk '$3 ~ /^[bBdD]$/ {print $2, $3, $4}' | tail -20
```

## Error policy

Drivers return typed errors. The state crate owns the product policies that have
been made explicit - DFU, storage, pairing, and modal precedence - while sensor
and I2C failures are still handled locally by their runners. A general policy
for a bus or sensor that stops answering remains open. Recoverable failures are
logged with `defmt`, and a failed subsystem exits or retries without bringing
down unrelated tasks where that is safe.

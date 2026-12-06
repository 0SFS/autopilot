# ArduPilot Plane SITL integration specification

The first-release design is ready to implement. The reference Plane build, C172P tuning, and closed-loop flight tests are pending.

Initial proposal 2026-09-08. Implementation handoff 2026-12-04, reviewed against `0SFS/fly` `bf39df7` and `0SFS/autopilot` `67f27d7`.

## First flight

Add ArduPilot Plane SITL as an optional controller of the existing browser-hosted C172P. Keep JSBSim/WASM as the sole flight dynamics engine and FOSS Earth as the scenery/runtime provider. Connect them through a small local bridge using ArduPilot's external JSON simulator interface for the physics loop and MAVLink for commands and status.

After a manual climb, select **Circle here** to engage Plane LOITER at the current altitude. **Take control** returns authority to the pilot in one action. During development, use FBWA to verify corrective roll and pitch with the pilot managing throttle. [Plane LOITER](https://ardupilot.org/plane/docs/loiter-mode.html), [Plane FBWA](https://ardupilot.org/plane/docs/fbwa-mode.html)

## First-release scope

Stages 0–2 deliver the first release: one browser, one local ArduPilot Plane SITL instance, and the bundled C172P. The user initializes on known ground, climbs manually, engages Circle here, sees confirmed autopilot status, and can take over locally. Basic telemetry, deliberate pause/resume, and recovery from a lost connection are part of that release.

Mission planning, autonomous takeoff/landing, additional aircraft and vehicle types, hardware controllers, remote/cloud bridges, and a browser-only ArduPilot build are deferred. Stage 3 describes possible follow-on work and is not required to complete the first release. Normal manual flight remains usable without the optional bridge or SITL installation.

## Review findings that shape the design

| Finding | Evidence | Consequence |
| --- | --- | --- |
| The ownership boundary is already suitable. 0SFS owns JSBSim and flight UI; shared rendering is imported from FOSS Earth. | [Application composition](https://github.com/0SFS/fly/blob/main/src/flight/createFlightSimApp.ts), [package boundary](https://github.com/0SFS/fly/blob/main/docs/foss-earth-relationship.md) | Keep autopilot code in 0SFS and its local tooling. |
| The control arbiter, normalized input writer, and Autopilot tab already exist. The application supplies a disconnected status and the Connect SITL button is disabled. | [Arbiter](https://github.com/0SFS/autopilot/blob/main/src/controlArbiter.ts), [Autopilot panel](https://github.com/0SFS/autopilot/blob/main/src/AutopilotPanel.tsx), [application composition](https://github.com/0SFS/fly/blob/main/src/flight/createFlightSimApp.ts) | Use the existing writer and UI. Add live status, decoded commands, and a single authority decision for Plane. |
| The physics loop offers a render-driven accumulator and accepts a per-flight rate of 30, 60, or 120 Hz. The browser default is 60 Hz. | [Fixed-step loop](https://github.com/0SFS/fly/blob/main/src/flight/physics/fixedStepLoop.ts), [rate policy](https://github.com/0SFS/fly/blob/main/src/flight/physics/physicsRate.ts) | Extract a single accepted step shared by the render-driven and external session drivers. |
| `FlightState` contains display position and velocity. The external protocol also needs a simulation timestamp, body rates, specific force, and air data. | [FlightState](https://github.com/0SFS/ground-contact/blob/main/src/flightState.ts), [readFlightState](https://github.com/0SFS/ground-contact/blob/main/src/ecefBridge.ts) | Read dedicated simulator truth at the physics step boundary. |
| Bootstrap now sets `ic/lat-geod-deg`, calls `sdk.setDt()`, and checks the native rate when exposed. | [bootstrapC172.ts](https://github.com/0SFS/fly/blob/main/src/flight/jsbsim/bootstrapC172.ts) | Keep geodetic spawn and native timestep checks as real-WASM regression gates. |
| Reposition, terrain correction, collision response, and fault restoration can rebuild JSBSim initial conditions. A prior WASM probe observed the clock rewind after `resetToInitialConditions(2)`. | [Location reset](https://github.com/0SFS/fly/blob/main/src/flight/jsbsim/resetFlightLocation.ts), [fault restoration](https://github.com/0SFS/ground-contact/blob/main/src/safeFlightState.ts) | Invalidate the active session on a state discontinuity. Continuous ground contact can advance normally. |
| The manual adapter flips rudder sign; the aircraft model adds pitch trim to elevator before clipping. | [rudder conversion](https://github.com/0SFS/controls/blob/main/src/flightInputManager.ts#L174), [C172 flight controls](https://github.com/0SFS/C172/blob/main/public/jsbsim-data/aircraft/c172p/c172p.xml#L239) | Calibrate each actuator explicitly and prevent stale manual trim from changing autopilot commands. |

The September review reported 19 files and 69 passing tests, including real-WASM propulsion, roll, and yaw checks. The December review inspected the current source. The staged acceptance checks below establish simulator and SITL compatibility.

## Architecture

```mermaid
flowchart LR
    I[Keyboard / gamepad] --> C[Control arbiter]
    C --> J[JSBSim WASM]
    J --> T[Truth adapter]
    J --> V[Display snapshot / Babylon]
    T -->|WebSocket: state| B[Local bridge]
    B -->|WebSocket: actuators| C
    B -->|UDP: JSON truth| A[ArduPilot Plane SITL]
    A -->|UDP: binary PWM| B
    U[Autopilot panel] <-->|WebSocket: commands / status| B
    B <-->|MAVLink| A
```

Use ArduPilot's external simulator interface over UDP for physics exchange. Use MAVLink for mode changes, arming, readiness, and status. [ArduPilot JSON simulator interface](https://ardupilot.org/dev/docs/sitl-with-JSON.html)

Use a Python `asyncio` bridge with `websockets` and `pymavlink`, pinned in an isolated environment. The bridge validates and translates messages, owns socket and transport lifecycle, and exposes a narrow command API. JSBSim owns the aircraft state. The browser owns actuator arbitration.

Support one local browser session and one Plane instance initially. Bind listeners to loopback, validate browser origin and a per-launch session token, and keep telemetry work from blocking physics messages. Start with the app served locally. Test hosted HTTPS-to-local connectivity separately before promising support from GitHub Pages.

ArduPilot's [native JSBSim backend](https://github.com/ArduPilot/ardupilot/blob/master/libraries/SITL/SIM_JSBSim.cpp) launches and controls a native JSBSim executable. It is a useful reference, but selecting that backend would not connect to this existing WASM instance. A native-physics renderer-only variant and an ArduPilot-to-WASM port are outside this proposal.

### Where custom flight code runs

ArduPlane flight modes and custom controller backends are C++ extensions compiled into the firmware. Lua is available for scriptable behavior such as Guided or scripted aerobatic commands. ArduPilot schedules Lua callbacks with execution limits and variable timing, which matters for control algorithms that need a fixed-rate inner loop. [ArduPilot development languages](https://ardupilot.org/dev/index.html), [Plane flight modes](https://ardupilot.org/dev/docs/plane-adding-a-new-flight-mode.html), [Plane custom controller backends](https://ardupilot.org/dev/docs/plane-adding-custom-controller.html), [Lua scheduling](https://ardupilot.org/plane/docs/common-lua-scripts.html)

Rust is suitable for simulator-native controller kernels. The same controller contract can support the TypeScript reference and a Rust/WASM implementation. Safe Rust prevents classes of memory errors in the kernel. The runtime still needs bounds on execution time, finite-value and actuator checks, and tests for signs, units, limits, and handoff. A Rust controller inside ArduPlane would require separate build and C ABI integration. This release runs stock Plane SITL. [Safe and Unsafe Rust](https://doc.rust-lang.org/nomicon/meet-safe-and-unsafe.html)

## Simulator truth and coordinate contract

Introduce `readAutopilotTruth(sdk, session)` alongside the existing render adapter. Read after each successful physics step, before interpolation. Required properties must exist in the SDK catalog and return finite values; missing properties must fail session setup rather than silently becoming zero.

Use SI units at the external boundary, NED earth axes (north/east/down), and FRD body axes (forward/right/down). The rendering quaternion uses different axes and must never enter the autopilot path.

| Quantity | Proposed source / conversion |
| --- | --- |
| Simulation time | Session step counter × fixed step; compare against `sdk.getSimTime()` to detect unexpected resets. Wall time is only for pacing and diagnostics. |
| Geographic truth | `position/lat-geod-deg`, `position/long-gc-deg`, `position/h-sl-ft` × 0.3048. |
| Local position | NED displacement relative to an immutable SITL startup origin; down is startup altitude minus current altitude, both in meters above mean sea level. Match the pinned backend's horizontal geographic reconstruction. |
| Earth velocity | `velocities/v-north-fps`, `v-east-fps`, `v-down-fps`, each × 0.3048. Do not derive it from airspeed or render positions. |
| Attitude | JSBSim roll, pitch, heading in radians, initially using JSON's Euler attitude field. |
| Body angular rate | `velocities/p-rad_sec`, `q-rad_sec`, `r-rad_sec`; these are body rates, not Euler-angle derivatives. |
| Accelerometer | Validate `accelerations/a-pilot-{x,y,z}-ft_sec2` × 0.3048 as body specific force at the pilot sensor location. |
| Airspeed | Use JSBSim equivalent airspeed, `velocities/ve-fps` × 0.3048, for the JSON `airspeed` field; confirm the pinned backend's EAS/pitot behavior in Stage 0. Do not reuse HUD calibrated knots or ground speed. |

The installed SDK exposes the listed angular-rate, earth-velocity, pilot-acceleration, equivalent-airspeed, and time properties. Availability is confirmed; their complete sensor interpretation remains a Stage 0 validation gate. JSBSim's [auxiliary acceleration implementation](https://jsbsim-team.github.io/jsbsim/FGAuxiliary_8cpp_source.html) includes rotational effects at the pilot eyepoint. Document that sensor location, or add a CG-mounted accelerometer model if tests require it. A stationary level accelerometer should report approximately `[0, 0, -9.81]` m/s²; do not subtract gravity again without verifying the source convention.

Use one agreed origin for browser initialization and SITL startup. Its latitude must be geodetic and its altitude must have a documented datum. The renderer currently consumes JSBSim's sea-level altitude directly, so do not claim surveyed terrain/datum accuracy. Check north/east/up displacements against SITL telemetry, including nonzero origin elevation and dateline handling. Camera floating-origin updates must have no effect on navigation coordinates. Scope the first scenario to a bounded area around its origin; long-distance globe navigation needs separate geographic-error validation.

JSBSim owns wind. Feed its resulting air data to SITL, avoiding a second independently configured wind model. The current [JSON backend](https://github.com/ArduPilot/ardupilot/blob/master/libraries/SITL/SIM_JSON.cpp) assigns supplied airspeed to its EAS/pitot variables; validate wind and density effects at altitude rather than depending on its missing-airspeed fallback. SITL remains responsible for generating its simulated sensor behavior from this truth; do not also inject a separate MAVLink sensor stream.

## Transport and time ownership

The initial profile uses 16 PWM channels. Bind UDP to `127.0.0.1:9002` and reply to the source address and port of the accepted Plane instance. Accept a 40-byte little-endian request consisting of `uint16` magic `18458`, `uint16` reported rate, `uint32` frame count, and 16 `uint16` PWM values in microseconds. Capture a real packet from the supported build and host to verify the byte order. Report the 72-byte, 32-channel variant with magic `29569` as unsupported. [ArduPilot JSON wire format](https://github.com/ArduPilot/ardupilot/blob/master/libraries/SITL/examples/JSON/readme.md), [ArduPilot packet structs](https://github.com/ArduPilot/ardupilot/blob/master/libraries/SITL/SIM_JSON.h)

Reply with one compact JSON object in one UDP datagram, bracketed by LF bytes. Serialize finite values only. In the reference profile the fields are `timestamp` in seconds, `imu.gyro` in rad/s and `imu.accel_body` in m/s², NED `position` in meters and `velocity` in m/s, Euler `attitude` in radians, and `airspeed` in m/s. Keep simulator time and lockstep enabled. [ArduPilot JSON parser and receive loop](https://github.com/ArduPilot/ardupilot/blob/master/libraries/SITL/SIM_JSON.cpp)

The browser initiates a WebSocket `hello` with protocol version `1`, a per-launch token, the aircraft and profile IDs, the geographic origin, and the physics rate. The bridge validates the origin and profile and returns the new session ID or an actionable error. After setup, every message includes version, session ID, and kind. The bridge sends `actuator` with frame count, reported rate, and PWM. The browser sends `truth` with the matching frame count and SI snapshot. Commands and status use separate message kinds on the same socket. A command includes a request ID and one of the actions in the Controls section. Status reports connection, current or stale mode, arm state, readiness, and any pending or failed request. A second browser, unexpected UDP peer, or frame from a previous session cannot advance the flight. Keep tokens out of URLs and diagnostic logs.

Refactor a reusable **single physics step** from `fixedStepLoop.ts`, retaining its contact checks and fault validation. Keep the current accumulated-time driver for offline manual flight. An external-session driver must be the only caller of that step while connected:

1. Stop the local driver, agree the origin and aircraft profile, and initialize both sides. Answer the first actuator request with the validated initial state at session time zero, without advancing physics. Validate this first response on the pinned build.
2. For each subsequent fresh actuator frame, select the current control owner, apply its controls, advance JSBSim once, and return the resulting truth with the next simulation timestamp. A held or refused step emits no new truth.
3. Keep one transaction in flight. Coalesce retries while the result is pending. Cache the browser's accepted truth under session ID and frame count so repeating the WebSocket request cannot step twice. Ignore delayed frames older than the current transaction. Accept `uint32` wrap only as the exact next counter from the current peer. A gap or unexpected counter reset invalidates the session. Reject stale session IDs and malformed messages before applying controls.
4. Send at most one UDP reply per transaction in protocol v1. Upstream replies carry no frame count, and an equal timestamp can still increment the SITL counter. If the bridge receives the current counter again after issuing its reply, invalidate the session and require reinitialization. The bridge cannot distinguish a lost reply from a retry that overlapped a just-sent reply. Verify both cases on the pinned build and log the reason for invalidation. [ArduPilot retry and timestamp handling](https://github.com/ArduPilot/ardupilot/blob/master/libraries/SITL/SIM_JSON.cpp)
5. Pace against wall time to target real time. Generate timestamps from accepted steps at the profile rate. Render stalls can slow the session. Come out of a hold with the next step and no accumulated backlog.

Start the reference profile at `SIM_RATE_HZ=120` with JSBSim at 120 Hz and an integer step counter. Select the reference rate when initializing the flight. The browser's existing rate setting applies to the next flight, so a rate mismatch must be reported before connection or resolved by starting a new reference flight. The frame's reported rate is diagnostic. Verify expected startup and steady-state values on the pinned build and stop on a sustained mismatch against that profile. A rate field fluctuation cannot change browser `dt`. If the 120 Hz pairing fails estimator or control tests, publish one corrected pairing and rerun the gates. [0SFS rate policy](https://github.com/0SFS/fly/blob/main/src/flight/physics/physicsRate.ts), [SITL rate defaults](https://github.com/ArduPilot/ardupilot/blob/master/libraries/SITL/SITL.cpp), [JSON time sync](https://github.com/ArduPilot/ardupilot/blob/master/libraries/SITL/SIM_JSON.cpp)

Render callbacks should consume completed display snapshots and request new draws, without advancing an external session again. Initially run the external driver on the browser main thread with bounded work and no blocking waits. Measure round-trip latency and real-time factor before considering a Worker; moving JSBSim alone would still require a terrain-query design because current collision queries access the renderer.

## Controls and user behavior

Track **control owner**, **confirmed Plane mode**, **MAVLink readiness**, and **simulation hold/fault** independently. The browser grants authority only after accepting fresh output from a ready Plane session and confirming the requested mode.

Use the existing normalized control writer. Feed either pilot commands or the mapped outputs from the current Plane frame. For this profile Plane takes roll, pitch, yaw, and throttle together for LOITER. Keep the per-axis settings and temporary override policy on the built-in autopilot. With Plane selected, show which surfaces are coupled, and transfer all four back to the pilot on takeover. Explicitly assign trim, flaps, and brakes during ownership changes.

Version the C172P profile with channels 1 aileron, 2 elevator, 3 throttle, and 4 rudder. Record ArduPilot functions and parameters separately from the simulated linkage. For centered surfaces, map PWM piecewise around each linkage's fixed neutral using its endpoints. For throttle use the linkage's full operating range. `SERVOn_TRIM` and `SERVOn_REVERSED` already affect outgoing PWM. Apply the calibrated linkage-to-JSBSim sign, clamp valid values to the physical range, and reject missing or invalid values on mapped channels. Validate disarmed outputs separately and ignore unmapped channels. [Plane servo functions and calibration](https://ardupilot.org/plane/docs/servo-functions.html)

Real-WASM pulses confirmed that positive direct JSBSim elevator pitches down, positive aileron rolls right, and positive rudder yaws left. Use these as model-side evidence; establish the complete PWM-to-aircraft response with the pinned profile and single-axis tests.

Keep flaps and brakes at zero for the first airborne autopilot profile. Use an explicitly recorded JSBSim pitch-trim baseline; clear or transfer manual trim through a tested handoff so it cannot be added unexpectedly to autopilot elevator. Engine ignition and mixture remain the aircraft runtime's responsibility. Validate disarmed/arming output behavior and C172 speed, throttle, bank, pitch, and energy-controller settings before enabling engagement.

Add Connect/Disconnect, status, Arm/Disarm where appropriate, Circle here, and Take control to the existing Autopilot tab. Bind the MAVLink endpoint to the reference Plane instance and select its autopilot system and component from a fixed-wing ArduPilot heartbeat. Ground setup acquires usable GPS and estimator position before arming. The pinned profile records the required estimator and air-data flags and the airspeed/height envelope for engagement. Circle here requires a valid profile, an armed aircraft within that envelope, fresh actuators, and a recent matching heartbeat and readiness status. Request LOITER through `MAV_CMD_DO_SET_MODE`. Track one pending mode command, report rejection or timeout, and apply Plane output only after a fresh heartbeat confirms the requested mode for that session. An external mode change or lost readiness clears engagement. [Plane LOITER and pre-arm GPS](https://ardupilot.org/plane/docs/loiter-mode.html), [MAVLink mode commands and heartbeat](https://ardupilot.org/dev/docs/mavlink-get-set-flightmode.html)

Take control returns actuator authority to the pilot synchronously. The next applied frame uses pilot commands even if a MAVLink response arrives late. If external progress is blocked, atomically invalidate the session, cancel held/in-flight work, and return stepping to the offline manual driver. Preserve an explicit user pause until Resume. Seed manual throttle and surfaces from the last applied controls to avoid a discontinuity, then accept live inputs. A meaningful pilot stick deflection or a dedicated takeover key performs the same action. Use pilot input before command shaping and ignore camera input and ordinary gamepad noise. Releasing the stick keeps manual authority until explicit re-engagement. The HUD displays the actual control owner and applied throttle and trim.

While the healthy external session is in local-manual control, continue synchronized truth exchange using pilot commands in the browser. Request Plane MANUAL after takeover. Re-engagement still requires current readiness and a new confirmed LOITER request. Use calibrated [MAVLink RC input](https://ardupilot.org/dev/docs/mavlink-rcinput.html) for the developer FBWA exercise, with sender identity, RC calibration, mode-channel behavior, override release, and timeout configured. Define the C172P profile's LOITER stick-mixing and RC behavior so the firmware sees a stable pilot baseline during engagement.

## Pause, disconnect, and discontinuities

| Event | Proposed behavior |
| --- | --- |
| User pause or hidden tab | Stop generating new truth timestamps and hold the pending step. Keep the UI/bridge responsive; resume without accumulated wall-time catch-up. Prove SITL hold/resume behavior against the pinned build. |
| Missing required terrain | Hold the physics transaction until coverage is ready. Report terrain wait separately from link loss. |
| Stale link or bridge exit while ArduPilot owns controls | Pause at the last valid state, clear engagement, and offer local Take control / Resume. Do not silently keep flying on stale PWM or automatically re-engage on reconnect. |
| Fresh link with unexpectedly changed Plane mode or failed readiness while engaged | Clear engagement, pause at the last valid state, and offer local Take control / Resume. Require explicit re-engagement. |
| Link loss while locally controlled | End the external session and continue under the offline manual driver after clearing pending external work. |
| Reposition or a reset that changes JSBSim state/time | Invalidate the session, discard queued commands, apply the local reset, and restart/reinitialize SITL before another engagement. |
| Collision recovery, terrain snap, or fault rollback that resets state or time | Use the same discontinuity path. Continue ordinary simulated contact that advances continuously. |
| Destroy / route change | Close sockets, cancel callbacks, release RC overrides where possible, and prevent late packets from writing controls. Release the SDK instance when the application is destroyed. |

Use distinct wall-time watchdogs for actuator progress and low-rate MAVLink status. Choose initial thresholds from the pinned build and measured latency. A deliberate pause or terrain hold suspends progress alarms. If telemetry ages during the hold, show the last mode as stale and resume under local control until the pilot explicitly re-engages. This lets the lockstep loop advance to provide fresh readiness. A disconnected WebSocket remains a fault. [SITL lockstep and timestamp handling](https://github.com/ArduPilot/ardupilot/blob/master/libraries/SITL/SIM_JSON.cpp)

## Delivery stages and acceptance

| Stage | Deliverable | Exit criteria |
| --- | --- | --- |
| 0 — Reference profile and physics contract | Add truth conversion and the one-step API. Pin a Plane build, bridge dependencies, and C172P parameter file. Verify ground initialization with a minimal protocol harness. | Real-WASM tests prove geodetic spawn, requested timestep, acceleration and rate signs, airspeed units, reset detection, and known NED displacements. A deterministic ground-start scenario reaches healthy SITL navigation with normal arming checks enabled. |
| 1 — Closed loop, developer workflow | UDP/WebSocket bridge, cached frame transactions, control arbitration, telemetry readiness, command acknowledgments, and lifecycle handling. Use MAVProxy for early inspection. | Same actuator sequence gives equivalent physics state across simulated render rates; duplicates never add steps; delay, pause, hidden-tab, terrain wait, reset, and disconnect cases behave as specified. A short FBWA exercise confirms corrective roll/pitch response. |
| 2 — First user-facing autopilot | Panel and HUD, Circle here, immediate takeover, C172P tuning, local setup instructions. | Ground initialization followed by manual takeoff/climb and LOITER stays stable for 10 simulated minutes. After settling, aim for altitude error ≤30 m and airspeed error ≤5 kt in calm air, without persistent actuator saturation or estimator faults. Record the configured orbit radius, observed orbit and tuned targets, and repeat in a defined 10 kt wind. Takeover applies by the next successful physics step. |
| 3 — Navigation extensions | Selected-target navigation, RTL, and mission upload through standard MAVLink mission handling. | Explicit home/altitude semantics, mission acknowledgments and progress, and repeatable route tests. Add autonomous takeoff/landing and flap control only after ground-contact and air-data behavior are validated. |

The first acceptance flight starts supported on known terrain, initializes SITL while stationary, then climbs manually within the same continuous session. The current default airborne spawn is not by itself a verified estimator initialization procedure. Any automated airborne test must have a separately validated initialization recipe.

Capture JSBSim truth, actual applied controls, actuator/frame counters, simulation time, wall-time latency, real-time factor, mode transitions, and SITL logs in a bounded diagnostic trace. The performance target is approximately 1× real time on a documented reference machine; report p50/p95 latency and render performance. Cross-platform determinism is not assumed.

## Validation gates

The supported reference profile needs evidence for each of these gates.

| Gate | Evidence required | Response if it fails |
| --- | --- | --- |
| Reproducible upstream baseline | Record an exact ArduPilot commit and build target, bridge dependency lock, C172P parameter file, supported host environment, initial pose and origin, and tested launch command. Capture a real actuator packet and initial-state exchange. | Resolve profile and protocol mismatch before enabling the user-facing controls. Pin the reviewed upstream source alongside the fixtures. |
| Clock and sensor compatibility | At the reference rate, verify body specific force, angular rates, EAS, geographic origin, initial time-zero response, hold/resume, and sustained estimator health. Compare browser step count and time against the real SITL trace. | Revise the rate or adapter and repeat the reference scenario with normal estimator checks enabled. |
| Frame recovery and ownership | Exercise dropped requests and replies, duplicate and delayed packets, retry overlap, restart, wrap, stale browser messages, and takeover with an in-flight transaction. Compare accepted steps and timestamps across both sides. | Keep the session only where request identity is still agreed. Verify that ambiguous UDP replies end the session and that local control can resume with one action. |
| C172 control stability | Verify fixed linkage signs and trim, then corrective FBWA response and the Stage 2 LOITER tolerances using a recorded tuning profile. | Keep engagement unavailable until tuning and model behavior meet the criteria. Default Plane parameters are not assumed suitable for a C172. |
| Interactive performance and recovery | Measure the complete browser/bridge/SITL loop on a documented machine, including terrain waits, tab visibility, connection loss, and takeover during a stalled transaction. | Profile the bottleneck, revise scheduling or terrain access, and retest. A connection-only demo does not satisfy release acceptance. |

## Implementation assignments

Agree on the wire envelope and one-step result contract first. The first three assignments can run in parallel with fake peers and fixtures. Assign one integrator to the application composition file when those seams are ready.

| Assignment | Ownership and deliverable | Dependency and acceptance |
| --- | --- | --- |
| Reference Plane | `autopilot/config/ardupilot/` and opt-in reference tests. Own the pinned launch and parameter profile, isolated per-session state, loopback packet capture, reference ground initialization, C172P servo linkage, FBWA checks, and LOITER tuning evidence. | Start with a minimal local truth harness and MAVProxy. Give the bridge owner a real PWM packet and startup transcript and the browser owner the exact origin and rate. Run the final flight with the integrated browser. |
| Bridge and protocol | `autopilot/tools/ardupilot_bridge/` and a browser transport client under `autopilot/src/`. Own typed messages and shared fixtures, peer validation, lockstep transactions, duplicate handling, and the MAVLink command and status adapter. | Test against fake Plane and browser peers first. Recheck arrival and retry behavior against the pinned packet trace and live SITL. |
| Browser physics | `fly/src/flight/physics/` and `fly/src/flight/jsbsim/`. Own the accepted-step API, truth adapter, known-origin conversions, native clock and rate tests, and reset/discontinuity signals. | Use the existing render driver tests plus a synthetic external driver. Keep the accepted-step callback common so replay, G force, contact, and state validation run once per accepted step. |
| Authority, UI, and integration | `autopilot/src/controlArbiter.ts`, `ardupilotStatus.ts`, `AutopilotPanel.tsx`, and `fly/src/flight/createFlightSimApp.ts` and HUD integration. Own the full Plane authority transfer, frame-driven single-step calls, pause and recovery, readiness and command UI, and local setup instructions. | Build authority and UI tests against fakes while the first three assignments run. Join the tested transport and step API in the application and prove ground start, stability, and local takeover on the reference profile. |

The setup guide should specify the Plane JSON model, matching startup origin, parameter file, dedicated MAVLink endpoint, and how to restart and stop both processes. Enable Connect for the tested local browser origin. Document the working local WebSocket scheme alongside the browser version. Verify exact launcher arguments against the pinned checkout in Stage 0. Begin with the developer's macOS environment and a reproducible Linux validation path.

Keep normal manual flight and static deployment usable without Python or ArduPilot. Use the existing FOSS Earth runtime and terrain query boundary.

# Implementation plan

## System design

The iQOO 16 is the session host, game simulation, renderer, and inference device. The second phone sends control inputs and renders its own controller interface. The two hardware services connect independently to the receiver on a dedicated Wi-Fi LAN. The camera and Arduino each have a distinct role and can be enabled or disabled without changing the controller pairing.

```mermaid
flowchart LR
    P["Android controller<br/>Kotlin, IMU, touch, haptics"]
    U["Arduino UNO Q<br/>MCU buttons, Bridge, Python relay"]
    R["Raspberry Pi<br/>Camera, Picamera2, OpenCV"]
    H["iQOO 16 receiver<br/>Godot game and Kotlin plugin"]
    M["LiteRT<br/>Adaptive smoothing"]
    P -->|"Pose, stick, touch actions"| H
    H -->|"Confirmed events and haptic cues"| P
    U -->|"Physical button events"| H
    H -->|"Capture request"| R
    R -->|"Layout manifest and optional preview"| H
    H <-->|"Features and motion-state scores"| M
```

| Component | Stack | Responsibility |
| --- | --- | --- |
| Receiver | Godot 4, GDScript, Android Kotlin plugin | Host session, validate input, render the level, run authoritative physics and map game events to haptics |
| Controller | Native Android Kotlin | Sample orientation and motion, capture thumbstick and action buttons, apply haptic preferences |
| Adaptive stabilization | Kotlin, LiteRT, compact supervised classifier | Estimate motion state on the iQOO 16 and recommend bounded smoothing |
| Button module | UNO Q sketch, Bridge RPC, Python on Linux | Debounce physical inputs, relay action edges and report connection state |
| Camera module | Raspberry Pi OS, Camera Module, Picamera2, OpenCV, Python | Capture controlled views, identify tabletop markers and publish a scene manifest |
| Calibration and replay | Python command-line tools | Inspect traces, replay controller events, compare tuning and export the trained model |

Godot exports the game to Android. Use a v2 Kotlin plugin for device capability checks, Android permissions, and inference interop. Start with primitive 3D assets in the Compatibility renderer, profile on the supplied iQOO 16, and change renderer only if it improves the demo on that phone. [Godot Android export](https://docs.godotengine.org/en/stable/tutorials/export/exporting_for_android.html) · [Godot Android plugins](https://docs.godotengine.org/en/stable/tutorials/platform/android/android_plugin.html)

### Role of Python

Start with Python in replay tooling and both hardware services. The receiver processes live input in its native game loop. If a Python file running on the host phone is a project requirement, test Chaquopy in a separate build spike using the receiver’s Android Gradle export. Give a packaged script one bounded job such as computing the calibration summary or validating candidate scene layouts on a worker. Prove APK installation, compatible Android Gradle and ABI versions, and unchanged frame pacing before adopting it. Python replay should consume the same schemas and calibration parameters whichever receiver build ships. [Chaquopy Android integration](https://chaquo.com/chaquopy/doc/current/android.html)

## Two-phone gameplay loop

1. The host starts a session, shows its LAN address and a short-lived pairing credential, and selects the bundled scene. A QR code can carry the same data later. Manual entry remains available.
2. The controller connects, reports whether orientation, gyro, and vibration are available, and starts the guided recenter gesture. The game shows the active control mode and links it to the current controller.
3. The player’s relative yaw and pitch rotate the camera. The left virtual stick sets forward and lateral motion in the horizontal camera frame. The camera’s pitch has no effect on movement direction. Collision, gravity, stairs, and floor triggers determine in-game position.
4. The player uses primary action, reload, and recenter. The game validates action availability against its own state, including cooldown, in-game energy, and current target state, then acknowledges the outcome.
5. A confirmed drone interaction triggers a single short pulse. A floor transition triggers a distinguishable double pulse, with a cooldown to prevent buzzing at the boundary. Include mute, intensity presets where supported, and matching visual confirmation. Use a predefined effect or a simple one-shot fallback if amplitude control is missing. [Android haptics APIs](https://developer.android.com/develop/ui/views/haptics/haptics-apis)

### Orientation and recentering

- Use Android `TYPE_GAME_ROTATION_VECTOR` when available, initially requesting about 100 Hz and measuring actual delivery. Its reference excludes the geomagnetic field, so yaw can drift and the interface needs a visible recenter action. Raw gyro and acceleration magnitude are optional signals for motion classification. Fall back to touch-look when fused orientation is unavailable. [Android position sensors](https://developer.android.com/develop/sensors-and-location/sensors/sensors_position) · [Sensor rates and delivery](https://developer.android.com/develop/sensors-and-location/sensors/sensors_overview)
- Lock the first controller layout to landscape and explicitly remap Android’s sensor axes. At recenter, wait for a short steady hold and average about 300 ms of sign-aligned unit quaternions to get a neutral orientation. Treat the display-aligned quaternion as device-to-reference. Compute `q_relative = inverse(q_neutral) × q_current`, then convert that local delta into game axes using a fixed, tested basis transform. Verify the transform with isolated left, right, up and down turns on each test phone.
- Maintain continuous yaw across wraparound, clamp pitch initially to ±75°, and use roll only for diagnostics. For the demo, use limited physical rotation from the neutral pose and let the player recenter without snapping their current game heading. Provide a configurable sensitivity and touch-look so a player can make larger turns comfortably.
- Start with a time-based low-pass filter using shortest-path quaternion interpolation. Reject invalid and discontinuous samples after reconnects, and require recentering when switching devices or rotation mappings. Use hysteresis with small motion thresholds so that a steady hold feels stable. Thumbstick input has its own dead zone and should zero on release or cancellation.
- Keep GPS and controller-camera permissions out of the gameplay path. Floor changes come from the scene graph and physics. Raw acceleration integrated over time is unsuitable as the character’s indoor position for this prototype. The optional controller camera can scan a pairing QR code.

### Session and data contract

Use Godot `TCPServer` and `WebSocketPeer` for the host’s bidirectional controller and Arduino connections. Start at up to 60 pose updates per second and apply the freshest sample available each frame. Keep camera preview on a separate HTTP connection. Use a dedicated local router with client isolation disabled, verify Android permission handling on the actual target SDK, and test the receiver as a LAN listener. Android requires `ACCESS_LOCAL_NETWORK` for apps targeting API 37 or higher. A demo over plain WebSockets and HTTP uses a team-controlled LAN with no public binding or port forwarding. Pairing credentials identify roles and sessions on this LAN. Shared-network deployment requires authenticated encrypted transport and persistent device trust. [Godot WebSocket server](https://docs.godotengine.org/en/stable/tutorials/networking/websocket.html) · [Android local-network permission](https://developer.android.com/privacy-and-security/local-network-permission)

| Message | Producer → consumer | Contract |
| --- | --- | --- |
| `hello` / `welcome` | Peer ↔ host | Protocol version, requested role, role-scoped credential, host-assigned session and connection ID, capabilities |
| `ping` / `pong` | Controller ↔ host | Echo sequence and monotonic times for round-trip time and approximate clock offset |
| `pose` / `pose_ack` | Controller ↔ host | Sequence, sensor timestamp, normalized quaternion `x,y,z,w`, signed stick axes in `[-1,1]`, optional gyro and acceleration magnitudes, calibration epoch. Host acknowledges highest pose sequence consumed or discarded |
| `action` / `action_ack` | Controller or UNO Q ↔ host | Per-source event ID, semantic action, down/up edge, host response such as applied, ignored, or already seen |
| `haptic` | Host → controller | Host event ID, cue type, and expiry relative to host clock. Controller deduplicates cues by event ID |
| `scene_manifest` | Pi → host | Schema version, capture ID, template ID, ordered placements, confidence and optional preview IDs |

- Start with versioned JSON. Specify timestamp and units in field names, such as `sample_time_us`, `gyro_rad_s` and `accel_m_s2`. Use microseconds relative to each peer’s monotonic connection start, including Android sensor time from the same elapsed-time base. Zero or map the sensor origin once per connection. Estimate clock offset from low-round-trip ping samples, refresh it periodically, and treat estimated one-way age as uncertain. [Android SensorEvent timestamp](https://developer.android.com/reference/android/hardware/SensorEvent)
- Keep a single pending pose at the sender and cap each connection at two unacknowledged poses. Drop intermediate samples before enqueueing. The host drains buffered input with a bounded budget, collapses pose messages to the newest valid sequence, and preserves action order per source. Drop pose older than 150 ms when the offset estimate is usable. Enter a paused state after 250 ms without a usable fresh sample, zero movement, clear held actions, and prompt for recenter before resuming. If transport buffering blocks actions repeatedly, test a separate connection or a sequenced datagram channel for pose as a later optimization.
- Reject stale connection IDs, unexpected message types, excessive message sizes, unknown actions, out-of-range axes, and non-finite orientations. Keep short-lived event IDs for duplicate suppression within the host session. After disconnect, require a fresh connection and do not replay any pre-disconnect action. Apply the game’s cooldown to prevent near-simultaneous touch and Arduino presses from counting twice in the same interaction. If the Arduino disconnects, clear only its held inputs and leave controller touch actions available.
- Send pose while the controller stays in the foreground. On pause, permission denial, or network change, show a clear state and reconnect through the same pairing flow. Log aggregate metrics locally by default. Record raw traces or preview images only through a separate test control that participants know is enabled.

## Arduino UNO Q button module

- Use the official UNO Q pinout to choose three spare GPIO inputs. Connect three momentary switches to ground using the selected inputs with internal pull-ups after verifying board settings. Use a 20–30 ms stable-state debounce as a starting point. A button held at boot or reconnection must release before it can trigger its first action.
- The sketch emits edges for primary action, reload, and recenter through Bridge. A Python service on the Linux side reads those events and sends them over its own authenticated role connection to the receiver. Recenter received from the board requests a new controller neutral pose through the host. The phone reports success only after a fresh calibration epoch is available.
- Prototype with a simple handheld cradle and clearly labeled buttons. Use a separate power source for the UNO Q, check strain relief, secure the phone, and leave the touchscreen accessible. Keep both the touch controls and the board connected while testing so dropping either path can be diagnosed quickly. [UNO Q hardware and pinout](https://docs.arduino.cc/hardware/uno-q/) · [UNO Q Bridge and App Lab guide](https://docs.arduino.cc/tutorials/uno-q/user-manual/)

## Raspberry Pi scene capture

1. **Prepare an authored level.** Build three connected platforms in Godot with fixed floor elevation, collision, stairs and discrete placement slots. Make an open-sided tabletop model or three removable trays with matching identifiers.
2. **Calibrate and capture.** Label each floor with four reference points of known planar coordinates and place unique ArUco IDs at candidate positions. Capture two or three stills from complementary views with Picamera2. For each visible floor, use reference points to map undistorted marker centers to a normalized floor plane. Capture and confirm one floor at a time when a deck is occluded. [Raspberry Pi camera software](https://www.raspberrypi.com/documentation/accessories/camera-software.html) · [OpenCV marker detection](https://legacy-docs.opencv.org/4.x/d5/dae/tutorial_aruco_detection.html)
3. **Build the manifest.** Each placement contains marker ID, floor ID, normalized coordinates, nearest allowed slot, template object type and a confidence flag. Validate the reference transform using known check points or agreement across views, then validate marker bounds and slot collisions. Use a deterministic closest-slot rule with a maximum distance for automatic placement. Conflicting, low-confidence and unseen markers require explicit confirmation or get omitted.
4. **Preview on the iQOO 16.** Offer a still-image preview and a floor map showing accepted and unresolved placements. The host validates allowed floors, IDs, template versions and slots. Apply only after explicit confirmation before a run. Keep the last valid scene available and provide **Use bundled level** on the same screen.
5. **Keep capture optional.** Cap preview file sizes, delete test images when the session ends unless an operator explicitly exports them, and frame the camera on the model. If time remains, add a low-rate live preview during setup and benchmark whether it affects motion latency. Two or three images support this guided layout under controlled conditions. Dense mesh reconstruction and floor discovery in an unfamiliar building would require a separate depth or multi-view system and a separate validation programme.

## On-device adaptive stabilization

The model classifies *how the phone is being moved*. It does not infer a player’s real location or select a target. The game still owns the view, movement and interaction controls.

1. **Baseline.** Ship the fixed filter and touch-look first. Record the same short sequences with steady holds, small corrections, deliberate turns, and incidental motion. Use instructed phases and observer review as labels. Store sensor and game timestamps, device ID as a random test code, and reference markers for held-out delay measurements.
2. **Train.** Resample compact windows of orientation deltas, angular speed, acceleration magnitude, and short-window variance. Start with a small multilayer perceptron over window summary features. Split by participant and keep at least one controller device out of training when available. Include different grips and avoid labeling a person’s tremor as deliberate intent. Export a LiteRT artifact with feature schema, preprocessing parameters, and model version. Quantize only after a float model passes the comparison.
3. **Deploy.** Run inference on a background worker on the iQOO 16 at roughly 15–20 Hz. For example, smooth more during a steady hold and less during a deliberate turn. Blend updates with hysteresis and clamp the filter time constant within measured bounds. When inference is unavailable, stale, or low-confidence, use the fixed profile. Do not block frame rendering or movement on the result. [LiteRT on Android](https://developers.google.com/edge/litert/android)
4. **Check benefit.** Replay identical inputs through both profiles. Report steady-hold jitter, deliberate-turn lag, and confusion by motion class. Pair that with a short live comparison. An explicit toggle and the fixed-filter default are available if the model adds lag or behaves inconsistently. A larger on-device language model such as Gemma or Qwen is a possible later experiment for optional onboarding help. Motion inference uses a small model tailored to sensor windows.

## Controller reuse

Define a game-facing adapter that consumes `look`, `move`, `primary`, `reload`, and `recenter` and exposes haptic feedback events. Keep per-game mappings, sensitivity presets and button labels in a profile. Test the same controller against a small second scene with a different action mapping once the first scene passes.

Long-term paths include a Godot add-on, another engine adapter, or an Android-compatible controller transport. A future compatibility table should verify accepted input sources, exact app and Android versions, remapping behavior, and publisher terms for each game. The proposed demo uses the team’s own game and public engine APIs.

## Delivery sequence

| When | Work | Exit criterion |
| --- | --- | --- |
| Round 1 | Proposal, architecture, and test plan | Reviewers can understand the two-phone demo, the AI’s role and what the hardware adds |
| Prototype day 1 | Export the Godot scene to Android, build controller sensor diagnostics, connect over LAN | Live orientation values reach the receiver while both apps remain foregrounded |
| Day 2 | Calibrate look, add movement, collision, touch actions and game feedback | A player completes the bundled route and gets the correct haptics |
| Day 3 | Measure delay, implement recovery and record model data with consent | Logs support replay and disconnects cannot leave the character moving |
| Day 4 | Train and integrate model. Spike UNO Q buttons and Pi still capture in parallel if team capacity allows | Adaptive toggle runs on-device. Each available peripheral passes its standalone test |
| Day 5 | Repeat demo on a clean setup and record mobile prototype evidence | Two-phone demo works without optional hardware and metrics are captured |
| Final, first 6 hours | Verify iQOO 16 install, permissions, local networking, performance and haptics | Core demo passes on supplied hardware |
| Final, next 12 hours | Integrate button module and camera layout if their stand-alone tests pass | Each module can be enabled or disconnected and the game recovers |
| Final, remaining time | Benchmark, rehearse, record evidence, tag the demo build before the organizer’s freeze | A repeatable live run and fallback are ready. The tested revision matches the submitted artifacts |

For three contributors, assign **receiver and gameplay**, **controller and measurement**, and **AI and peripherals**. For two contributors, split the receiver and controller first and share one optional integration. For one, prioritize the bundled scene, controller, and inference before hardware. A laptop is development and measurement equipment. Gameplay runs on the phones, with the optional boards providing inputs.

### Planned repository structure

| Path | Planned contents |
| --- | --- |
| `apps/receiver/` | Godot project, Android export preset, Kotlin plugin |
| `apps/controller/` | Android app, controller UI, haptics, sensor and network modules |
| `hardware/uno-q/` | Sketch, Bridge relay and wiring notes |
| `hardware/pi-camera/` | Capture service, layout schema and calibration instructions |
| `tools/` | Python replay, model training/export and measurement scripts |
| `docs/` | Proposal, interface decisions and demo validation |

Check in the model card and attribution with the eventual model. Use original level geometry and credit any third-party tooling, data or assets used during the event. Keep credentials, Android signing keys, raw participant traces, and camera captures out of source control.

Continue to the [demo and validation plan](demo-and-validation.md).

# Demo and validation plan

All thresholds below are prototype acceptance targets. Record the actual result, sample size, phone models, Android versions, APK and model revisions, network setup, scene profile, and thermal conditions with each run.

## Three-minute demo

| Time | Show | What evaluators can observe |
| --- | --- | --- |
| 0:00–0:30 | Pair the controller phone with the iQOO 16 and recenter | The receiver shows a game view. The controller shows a thumbstick, buttons, and its connection state |
| 0:30–1:05 | Tilt the phone to look, move the thumbstick, climb, and tag a fictional drone | Look and movement are independent. The game confirms the action and floor transition with distinct haptic cues |
| 1:05–1:35 | Show the same motion with fixed and adaptive stabilization | A short side-by-side replay shows steady-hold jitter and turn response for the same input |
| 1:35–2:00 | Press the Arduino action and reload buttons, then pause the board connection | A labeled physical button triggers a game action. Touch controls continue working when the board disconnects |
| 2:00–2:40 | Move one marker to another valid tabletop slot and capture the affected floor | The iQOO 16 previews the still and changes one virtual placement after confirmation |
| 2:40–3:00 | Summarize measured results and show the next use case | Share actual pairing and latency measurements. Explain how a second game can attach to the same action profile |

For a demo without boards, use the bundled scene and a clearly labeled prerecorded capture fixture for the optional layout preview. Keep the controller and iQOO 16 live for the gameplay segment. A receiver-local touch mode can demonstrate the level if the local network fails.

## Verification matrix

| Capability | Acceptance target | How to measure |
| --- | --- | --- |
| Pairing | At least 9 of 10 cold starts pair. Median at most 15 seconds | Start timing at the controller’s join screen with both phones already on the LAN. Include credential entry and stop at the first valid calibrated pose. Record Wi-Fi joining time separately |
| Look latency | Median at most 60 ms and p95 at most 100 ms on an idle dedicated LAN | Film both devices in one high-frame-rate shot. Use a physical motion reference and a high-contrast in-game angle indicator. Count from a consistent physical motion threshold to the first corresponding display change over at least 40 turns of both signs |
| Frame pacing | Aim for 60 fps. p95 frame interval at most 25 ms on the iQOO 16 | Log a continuous five-minute run with inference on. Repeat with camera preview on if shipping it. Record frame intervals, warmup, and device temperature or thermal status if available |
| Haptic response | p95 at most 120 ms from game confirmation to physical vibration onset | Film the receiver confirmation and record a contact sensor or microphone at the vibration motor, with a shared timing reference. Group by cue type. If only software timings are available, report dispatch delay as a separate metric |
| Hold stability | Adaptive mode reduces RMS steady-hold view jitter at least 20% versus fixed tuning, while adding at most 15 ms to p95 turn response | Run both modes on identical held-out traces. Compute wrapped yaw/pitch error during stable windows and measure when the filtered view crosses a fixed motion threshold. Repeat with live turns to check end-to-end response |
| Model runtime | Inference p95 at most 10 ms on the deployed CPU or delegate and no rendering-thread blocking | Measure warmed worker inference separately from feature building and game frames. Also measure cold start and report the normal fallback rate |
| Connection recovery | Movement zeroes within 250 ms of the last usable sample and resumes only after fresh pairing state and recenter | Disconnect Wi-Fi while holding the virtual stick. Allow a one-frame scheduling tolerance or report the overshoot. Reconnect and check for unintended movement, queued actions, and duplicate haptics |
| Physical buttons | 30 presses per button yield 30 intentional actions without duplicate presses | Repeat slow and fast presses, long holds and disconnect while pressed. Compare host logs with the observer count. Keep the reload test in a game state that accepts reload |
| Camera placement | At least 9 of 10 controlled layouts produce the intended placement, with no silent application of unresolved markers. Median under 15 seconds from first shutter to preview | Use ground-truth marker positions and cover all three decks across trials. Include a dim view, a partially obscured marker and a conflicting slot as separate failure cases |
| Eyes-off confirmation | Participants can distinguish action and floor cues after a short practice | Pilot each cue in a seated optional test with audio and visuals disabled. Randomize cue order and log correct identification. Repeat with haptics muted and optional audio enabled as a separate condition |

For percentiles, report the sample size and measurement resolution. Report algorithmic turn lag from replay separately from optical motion-to-display latency. Use app timestamps for diagnosis and a shared physical timebase for cross-device end-to-end claims.

## Failure drills

- **No usable motion sensor.** The controller exposes touch-look and the host clearly shows which mode is active.
- **Network denial, disconnect, stale packets, or controller backgrounding.** The host pauses the controller’s movement, resets held inputs, and prompts for reconnection or recentering. No replayed action changes the game.
- **Duplicate input or a button held at reboot.** The same event ID changes game state at most once. The physical button must release before it can send a new press. Touch remains usable when the board reconnects.
- **Axis or calibration error.** Test left, right, up, and down from at least two grip angles. Check recenter while facing a new virtual heading and turn through the yaw wrap boundary in a diagnostic scene.
- **Model unavailable or uncertain.** The receiver applies fixed stabilization and keeps the player in control. Record that the fallback was active when capturing performance results.
- **Low light, occluded floor or malformed manifest.** The preview identifies unresolved placements. The active layout stays playable and the operator can use the bundled layout immediately.
- **Preview degrades frame pacing.** Close the preview before gameplay and measure again. Add live preview only if the latency and frame targets still pass.

## Participant pilot and reporting

Start with three to five consenting participants for formative feedback. With each participant, alternate which profile they try first and ask them to complete the same route with touch-look and motion-look. Record route completion, missed actions, recenter count and comfort rating, and ask which control mapping they preferred. Evaluate tremor, grip, reach and haptic recognition with the people for whom those controls are intended before making claims about accessibility. Keep self-reported comfort and observed performance separate.

Capture a one-page results summary with target, measured value, sample size, and test conditions. Mark failures and missing measurements explicitly. Keep aggregate logs and reproducible sample fixtures with the build. Record or export identifiable data only with permission.

## Demo package checklist

- [ ] Tested iQOO 16 receiver APK and Android controller APK, with release commit and setup instructions
- [ ] Core route completed on two phones, with Wi-Fi recovery rehearsed
- [ ] Short demo recording showing both devices and the full input-to-feedback loop
- [ ] Fixed versus adaptive comparison, measured targets and known limitations
- [ ] Optional board and camera instructions for the modules used in the live demo
- [ ] Asset and model attribution, and credentials excluded from source control
- [ ] Repository, video, and presentation submitted through the event portal when required by the organizer. [Official build and submission rules](https://iqoobuilderscup.reskilll.com/terms/)

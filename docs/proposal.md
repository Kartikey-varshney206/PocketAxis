# PocketAxis

**A second phone becomes a motion controller for an original first-person 3D game.**

iQOO Builders Cup · Round 1 idea proposal

## The problem

On a phone, the same surface has to show the game and absorb the player’s inputs. In a first-person game, thumbs can cover part of the view while the player tries to move and look in different directions. A dedicated controller frees up the screen, but adds a device the player may have to buy and carry. PocketAxis puts an available second Android phone to work as the input device, using its motion sensors, touch surface, and vibration motor.

## What we will build

The iQOO 16 renders an original three-level first-person challenge, accepts inputs from the controller phone, and owns the rules of the game. On the second Android phone, the player tilts and turns to look around, uses a thumbstick to move, and taps to interact. A physical button module built around an Arduino UNO Q can mirror the virtual action, reload, and recenter controls in a simple handheld cradle. The game uses fictional drone targets and an original virtual blaster. Each completed interaction generates a short vibration on the controller, while a distinct pattern marks a floor transition.

To demonstrate how a physical setup can shape the virtual experience, a Raspberry Pi camera captures two or three views of a tabletop model with marked floors. The iQOO 16 shows the captures and uses confirmed marker positions to place stations or stationary virtual drones on the lower, middle, and upper decks of a predefined 3D level. Players can move a marker and immediately see which part of the game changes after recapture. The playable space uses authored geometry and stairs. The camera provides a guided layout for recognizable scene elements.

## The player’s first minute

1. Open **Host** on the iQOO 16 and **Controller** on a second Android phone. Connect them on a local network using the host’s pairing details.
2. Hold the controller comfortably and tap **Recenter**. Move the phone to steer the camera. Use the thumbstick to walk and climb.
3. Complete an interaction on each floor. Feel the game confirm each action, independently of what is visible under your thumbs.
4. Compare standard and adaptive stabilization on the same short challenge. The adaptive mode uses an on-device model to distinguish a steady hold, small movements, and deliberate turns, then changes the amount of smoothing.
5. In the hardware version, try the physical buttons and capture a changed tabletop layout to start a new run.

## Where it can help

- **Mobile players and local game events.** An extra Android phone can become a controller without a console or purpose-built gamepad. A quick trial can measure how often the player covers the view, how quickly they pair, and whether motion control feels comfortable.
- **Game developers and student teams.** An action-based input adapter can serve experiences with different controls. The first proof is a first-person scene. A second small scene can test whether a different action profile works with the same controller.
- **Guided simulations and accessible interactions.** In a training game or low-visibility *virtual* scene, distinct vibrations and an optional audio cue could confirm checkpoint arrival or an interaction when it is hard to watch the display continuously. Adjustable sensitivity, touch-look, left-handed layouts and remappable buttons give players alternatives to holding a steady aim. Evaluate these with intended users before drawing accessibility conclusions.

## Delivery and evidence

The first build ships one local gameplay loop from pairing to haptic confirmation. The team then profiles the AI mode on the iQOO 16 and adds the Arduino and Pi as independent integrations. The core continues to work with a bundled level and touch buttons if either peripheral is unavailable. We will record pairing time, motion-to-display delay, haptic response, connection recovery, and a paired comparison of adaptive and fixed stabilization. The [implementation plan](implementation.md) defines the build and the [validation plan](demo-and-validation.md) defines the measurements.

The prototype starts with two Android phones. The iQOO 16 is the receiver and renderer in the final demo. The event’s prototype phase runs December 16–20 and the final is scheduled for December 26–27. [Official event programme](https://iqoobuilderscup.reskilll.com/) · [Build rules](https://iqoobuilderscup.reskilll.com/terms/)

---

## Round 1 scoring summary

- **Innovation** — One controller loop combines continuous 3D orientation, independent movement, game-triggered tactile feedback, and an optional way to place virtual content from a real tabletop layout. The controller can be reused through action profiles.
- **Mobile relevance** — The iQOO 16 owns the live simulation and runs adaptive input inference. The second phone provides the gyroscope-backed orientation, thumbstick, and haptics. The two phones alone deliver the core experience.
- **Feasibility** — Start with a small original level, Android’s fused orientation, and a local connection. Stage learning, physical buttons, and guided camera capture independently. Each milestone has a measurable exit criterion.
- **Real-world impact** — A spare phone may lower the cost of trying motion input. Remappable controls and complementary haptic or audio cues may help some players and can be evaluated with specific tasks and intended users.

# Implementation queue • The First Awakening

Each heading is an assignment. Use [engineering rules](README.md). Dependencies refer to working code interfaces. Device verification is tracked separately in [Progress](Progress.md). Keep one shared gameplay state for both modes.

## T00 • Launch | No dependency

Find or scaffold the UE5 C++ project, game/editor targets, game module, default game mode and playable test room with floor, light, player start and a visible cube. Set up Enhanced Input and OpenXR for the installed UE version. Desktop is default. Explicit VR launch checks runtime availability and offers retry or desktop fallback. Document exact launch steps and build prerequisites for this checkout.

Pass when desktop boots without a headset, VR starts with tracked pose on supported hardware, and missing runtime gives a recoverable fallback. Restart twice and check that only one pawn spawns.

## T01 • Pick up an apple | T00

Implement Interact and UseFruit separately per [controls](../PC-VR.md). A reachable apple has a stable pickup ID. Desktop trace, gamepad and VR overlap or ray feed the same request. Reject blocked line of sight and out-of-range grabs. On success increment inventory once, hide pickup and notify UI. Bind inputs once per possession.

Test empty inventory, two hands grabbing one ID on the same frame, and a second E press. Expected inventory after duplicate requests is 1. A wall blocks all three input methods.

## T02 • Three forms and gate | T01

Implement [size rules](../Game-Concept/size-inversion.md). Derive all scales from the original dimensions. Use a 60 cm high opening for a roughly 30 cm tiny player. Place a second mango in an open clearing. Return to Normal from the quick menu. Check clearance before committing form, collision and fruit consumption together. Use a swept path for teleport through size gates.

Tests — Normal cannot cross, Tiny can, blocked Giant leaves fruit count and form unchanged, normal return under the roof fails safely, ten full cycles produce no height drift. Add an apple replacement when none remains and the gate is still required.

## T03 • Snake and defeat | T02

Implement patrol → warning → strike → recover → patrol. Initial tuning values are 1.5 s warning and 2 s recovery. Start with 2 health, one hit per strike ID, 1 damage per hit. Leaf cover breaks sight before commitment. Signal danger by sound, movement and icon. Apply [respawn](../Death-Scene/respawn.md) with in-memory checkpoint state until T05.

Test repeated overlap, cover during warning, zero health once, pause during fade and a safe respawn. Preserve VR head tracking.

## T04 • Mission | T03

Implement [demo beats](../workflow.md) in order. Persist stable step IDs Radio, Battery, Roots, Trap, Bridge, Diary, End. Gate each event by expected step and object ID. Battery sets A, rescue sets B. Trap requires Tiny, bridge requires Giant, diary requires Normal. Kairo follows after rescue. If unreachable, return him to the nearest safe companion anchor. Play [story](../Story.md) text with subtitles and a skippable ending.

Test early diary interaction, repeated rescue, death after B and replay. No duplicate companion, rewards or locked return route. End on Varkhan reveal, no boss battle.

## T05 • Shared local save | T04

Implement the [save contract](../PC-VR.md). Use stable IDs and a schema version. Preserve previous valid slot until the new one loads and validates. Restore world flags before spawn. Unsupported newer versions must remain untouched. Separate device preferences from campaign data.

Test new game, round trip, truncated slot, newer schema, missing anchor and PC → VR → PC plus reverse. Verify companion, fruit count and bridge flag after each load.

## T06 • Release candidate for private playtest | T05

Add remapping, accessible journal, subtitle controls, comfort options and disconnect pause. Package locally when tools permit. Record three passes of the [profiling route](../Optimization/performance.md) and complete [production checks](../Production.md). Repeat failed tests after fixes. Flag unverified hardware explicitly.

## Later backlog

Keep full mutations, [adaptive boss](../Adaptive-AI/code.md), [side quests](../Missions/random-generator.md), [endless encounters](../Levels/formulas.md) and standalone headsets outside the demo. Before implementing each, write a separate contract with inputs, outputs, failure cases and matching Human checks.

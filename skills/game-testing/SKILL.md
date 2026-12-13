---
name: game-testing
description: Codeless testing of browser games on real phones with RobotActions — list the objects of a game drawn on a canvas, tap them by name or tag, read a game value or wait for a game event to prove the outcome, and save it all as a replayable test. Use when asked to test a web game, when locators and the page snapshot do not reach what is drawn on a canvas, or when working with webpage_game_objects or the tapGameObject, readGameValue and waitForGameEvent steps.
license: MIT
---

# Testing browser games on real phones

A browser game draws everything on one canvas. To the page, the whole game is a single
element: there is no button to snapshot, no text to assert, no locator that reaches the
cup the player is meant to tap. Tapping coordinates read off a screenshot works once and
breaks on the next screen size.

The game steps go past the canvas into the game itself. You address objects by the
names and tags the game gives them, and you prove the outcome with the game's own state
or events, not with pixels.

## When to use

- The game is drawn on a canvas, and `webpage_snapshot` shows one canvas element where
  you expected buttons.
- You need to prove that an action changed the game: a score, a counter, a level, a
  reward.
- You want a test that replays on any phone, whatever its screen size.

For the menus and forms around the game (sign-in, settings pages built from normal page
elements), use the ordinary web steps. Mix both in one test.

## Workflow

### 1. Open the game in the phone browser

Open it in the browser of a real Android or iOS device, as for any web page, and play
past any loading screen. The game must be running before you can list its objects.

### 2. List the objects

```
webpage_game_objects(udid)
```

Each object comes back with its name, path, tags, whether it is enabled, and whether it
is on screen right now. Narrow a large scene:

- `query: "cup"` keeps objects whose name, path or tags contain the text
- `onScreenOnly: true` keeps only what the player can see now
- `enabledOnly: true` drops objects the game has switched off

Prefer a **tag** or a **name** that says what the object is (`checkout`, `CoffeeStation`)
over a deep path that will change when the scene is rearranged.

### 3. Find the value that proves the outcome

A tap that "worked" proves nothing until something in the game changed. Look inside an
object for the value that changes:

```
webpage_game_objects(udid, inspect: { by: "name", value: "Root" })
webpage_game_objects(udid, inspect: { by: "name", value: "Root", property: "script" })
```

`inspect` lists the readable properties of one object with a short preview of each.
`property` goes one level deeper; `script` lists the scripts on the object, and from
there you can follow a path to a counter, a score or a state flag. Note the full path,
e.g. `script.reactInterfaceLogic.correctOrderCounter`. It becomes the `property` of a
`readGameValue` step.

Inspect the value **before** and **after** you play the move by hand. The one that
changed is your assertion.

### 4. Pick the step

| Step | Does | Key fields |
|---|---|---|
| `tapGameObject` | Taps an object where it is drawn right now | `object` `{by: "name" \| "tag" \| "path", value}` |
| `readGameValue` | Reads a property, or waits until it matches | `object`, `property`, `expect` `{op, value}`, `saveAs`, `timeoutMs` |
| `waitForGameEvent` | Waits for an event the game sends | `event`, `source` `window` \| `app`, `payload` `{path, op, value}`, `timeoutMs` |

`expect.op` is one of `equals`, `notEquals`, `contains`, `gt`, `lt` or `exists`.
With `expect`, `readGameValue` waits until the value matches or the timeout runs out.
`saveAs` stores the value in a variable for later steps.

`waitForGameEvent` listens for an event fired on the page window (`source: "window"`) or
by the game engine's app (`source: "app"`). `payload` is optional and makes only an
event carrying that value count. `timeoutMs` defaults to 15 s, at most 120 s.

## The steps in JSON

These come from a working test. Each step names the engine.

Tap an object by tag:

```json
{"action":"tapGameObject","engine":"playcanvas","object":{"by":"tag","value":"checkout"}}
```

Read a counter and wait until it is above -1:

```json
{"action":"readGameValue","engine":"playcanvas","object":{"by":"name","value":"Root"},"property":"script.reactInterfaceLogic.correctOrderCounter","expect":{"op":"gt","value":-1},"timeoutMs":30000}
```

Wait for a reward event whose `result` is `increase`:

```json
{"action":"waitForGameEvent","event":"RewardTrigger","source":"window","payload":{"path":"result","op":"equals","value":"increase"},"timeoutMs":30000}
```

Write the test with `flow_import`, change it later with `flow_export` then
`flow_update`, and run it with `flow_recording_replay`.

## Rule: game steps, not scripts or coordinates

- **Prefer these steps to `runScript`.** A script that reaches into the game is code you
  have to maintain, and its failure says only "script failed". The game steps report
  what they looked for and what they found.
- **Never compute tap coordinates by hand.** `tapGameObject` finds where the object is
  drawn at the moment of the tap, on whatever screen the test runs on. A coordinate you
  worked out today is wrong on the next phone, and wrong on the same phone when the
  camera moves.

## Pattern: before, act, after

Assert the state before the action, act, then assert the state after:

1. `readGameValue` — the counter is `-1` (`expect: {op: "equals", value: -1}`)
2. `tapGameObject` — tap `checkout`
3. `readGameValue` with `gt -1`, or `waitForGameEvent` for the reward

The "before" step is what makes the test honest. Without it, a counter that was already
at 3 when the test started passes the "after" check and proves nothing. With it, the
change can only have come from the action.

## Timing

- **An event fired just before the wait still counts.** The run listens for game events
  from its start, so a `waitForGameEvent` placed right after the `tapGameObject` that
  triggers it passes even when the event fired between the two steps.
- **An event fired before a page reload is lost.** A reload starts the page again, and
  what was heard before it is gone. Put the wait after the last reload.
- Use `expect` with a `timeoutMs` instead of a fixed wait. The step passes as soon as the
  value matches.

## Reading failures

Read the step result with `flow_replay_summary`, then `flow_replay_step` for the failed
step.

- **"covered"**: something is drawn over the object. The message names the text over
  it — usually a tutorial hint, a pop-up or a dialog. Dismiss it in an earlier step.
- **A failed event wait lists what did fire**, as "Seen: …". The event you wanted is
  often there under another name or with another payload. Pick the right one from the
  list.
- **"No object named X" or "no enabled camera"**: the game's scene did not load. This is
  usually a device or page problem (slow network, the game stuck on its loading screen),
  not a test problem. Rerun on another device before you change the test.

## Limits

- **PlayCanvas web games only, so far.** Other engines are not read yet.
- **Native game apps are out of reach.** A Unity or Unreal game installed as an app is
  not a web page, so these steps cannot see inside it.
- **A game in a frame from another site cannot be read.** If the page embeds the game
  from a different site, open the game's own address instead.

## Worked example: a drive-thru order game

The game: orders roll up to a drive-thru window, the player taps stations (coffee,
drinks, food) to build the order, then taps checkout. A correct order fires a reward
and raises a counter.

Open the game on a phone and play one order by hand. `webpage_game_objects` with
`onScreenOnly: true` shows the stations by name and the checkout button with the tag
`checkout`. Inspecting `Root` with `property: "script"` leads to
`reactInterfaceLogic.correctOrderCounter`, which reads `-1` before the first order and
`0` after a correct one.

The test then reads like the game: tap play, wait until the counter reads `-1`, tap
each station the order needs with `tapGameObject` by name, tap `checkout` by tag. Then
wait for `RewardTrigger` with `result` equal to `increase`, and read the counter with
`gt -1`. Save it with `flow_import` and replay it with `flow_recording_replay` on a
second phone with a different screen. The taps land because they follow the objects,
not the pixels.

If the reward wait fails, its "Seen: …" list shows what the game did fire. A
`RewardTrigger` with `result: "decrease"` means the order was wrong, so the station
taps are the bug, not the wait.

Actions define what Vayl does when an event, command, redeem, or trigger fires.

Actions are executed **top to bottom** in a single action chain.

---

## Action Syntax

```
action | prefix:value | prefix:value
```

- `|` and `;` are equivalent separators
- Argument order does not matter
- Tags are resolved before execution
- Unknown actions or prefixes are skipped with a warning

---

## Execution Model

Actions run sequentially in the order they are defined.

### Conditionals

When a `conditional` action is encountered:

1. The condition is evaluated
2. The matching branch actions are executed immediately
3. Execution then resumes **after** the conditional in the original action chain

Conditional branches share the same variable scope as the parent action chain.

---

### Actionpacks

Actionpacks inline a predefined list of actions at runtime.

- Actionpacks share the **same variable scope** as the calling chain
- Variables created before the actionpack are available inside it
- Variables created inside the actionpack persist after it completes

---

## OBS Actions

<details><summary><strong>obs:scene</strong></summary>

Switches the active OBS program scene.

**Arguments**
- `s` (required) — Scene name

**Example**
```
obs:scene | s:Starting Soon
```
</details>

<details><summary><strong>obs:show / obs:hide / obs:toggle</strong></summary>

Shows, hides, or toggles visibility of an OBS source.

**Arguments**
- `s` (required) — Source name

**Example**
```
obs:show | s:Webcam
```
</details>

<details><summary><strong>obs:image</strong></summary>

Updates the file path of an OBS image source.

**Arguments**
- `s` (required) — Source name
- `p` (required) — Image path

</details>

<details><summary><strong>obs:label</strong></summary>

Updates a text (GDI+) source.

**Arguments**
- `s` (required) — Source name
- `t` — Text
- `c` — Color
- `f` — Font face
- `sz` — Font size
- `a` — Alignment
- `o` — Opacity

</details>

<details><summary><strong>obs:audio</strong></summary>

Adjusts audio volume over time.

**Arguments**
- `s` (required) — Source name
- `p` — Target percent (absolute or relative)
- `st` — Steps
- `du` — Duration (seconds)

</details>

<details><summary><strong>obs:mediafile</strong></summary>

Sets the media file for a media source.

**Arguments**
- `s` (required) — Source name
- `p` (required) — File path

</details>

<details><summary><strong>obs:media</strong></summary>

Controls media playback.

**Arguments**
- `s` (required) — Source name
- `st` (required) — Action or timestamp

</details>

<details><summary><strong>obs:filteron / obs:filteroff</strong></summary>

Enables or disables an OBS source filter.

**Arguments**
- `s` (required) — Source name
- `f` (required) — Filter name

</details>

---

## Variable Actions

<details><summary><strong>text</strong></summary>

Sets a global text variable using eval.

**Arguments**
- `n` (required) — Variable name
- `t` — Expression

</details>

<details><summary><strong>number</strong></summary>

Sets a global numeric variable using eval.

**Arguments**
- `n` (required) — Variable name
- `v` — Expression

</details>

<details><summary><strong>boolean</strong></summary>

Sets a global boolean variable using eval.

**Arguments**
- `n` (required) — Variable name
- `v` — Expression

</details>

<details><summary><strong>variable</strong></summary>

Creates a local variable for the duration of the action chain.

**Arguments**
- `n` (required) — Variable name
- `v` — Expression

</details>

<details><summary><strong>list actions</strong></summary>

Modifies a global list variable.

**Actions**
- `list:append`
- `list:prepend`
- `list:remove`
- `list:removeall`
- `list:clear`
- `list:shuffle`
- `list:az`
- `list:za`

</details>

<details><summary><strong>table</strong></summary>

Creates or updates a table entry.

**Arguments**
- `n` (required) — Table name
- `entry` / `k` — Key path
- `value` / `v` — Value

</details>

---

## Control Flow

<details><summary><strong>conditional</strong></summary>

Evaluates a condition and executes a matching action branch.

**Arguments**
- `n` (required) — Conditional file and section

</details>

<details><summary><strong>actionpack</strong></summary>

Executes a named actionpack.

**Arguments**
- `n` (required) — Actionpack name

</details>

---

## Chat & Moderation

<details><summary><strong>chat:message</strong></summary>

Sends a message to chat.

**Arguments**
- `m` (required) — Message

</details>

<details><summary><strong>chat:announce</strong></summary>

Sends a chat announcement.

**Arguments**
- `m` (required) — Message
- `c` — Color

</details>

<details><summary><strong>chat:addvip / chat:removevip</strong></summary>

Adds or removes a channel VIP.

**Arguments**
- `u` (required) — Username

</details>

<details><summary><strong>chat:timeout</strong></summary>

Times out a user.

**Arguments**
- `u` (required) — Username
- `t` (required) — Duration (seconds)
- `r` — Reason

</details>

---

## Stream Actions

<details><summary><strong>stream:clip</strong></summary>

Creates a clip.

</details>

<details><summary><strong>stream:marker</strong></summary>

Creates a stream marker.

</details>

<details><summary><strong>stream:raid</strong></summary>

Starts a raid.

**Arguments**
- `u` (required) — Target channel

</details>

---

## Redeems

<details><summary><strong>redeem:create</strong></summary>

Creates a template channel point redeem owned by the bot.

**Arguments**
- *(none)*

</details>

<details><summary><strong>redeem:enable</strong></summary>

Enables an existing channel point redeem.

**Arguments**
- `n` (required) — Redeem name

</details>

<details><summary><strong>redeem:disable</strong></summary>

Disables an existing channel point redeem.

**Arguments**
- `n` (required) — Redeem name

</details>

<details><summary><strong>redeem:toggle</strong></summary>

Toggles the enabled state of a channel point redeem.

**Arguments**
- `n` (required) — Redeem name

</details>

<details><summary><strong>redeem:update</strong></summary>

Updates redeem properties such as cost.

**Arguments**
- `n` (required) — Redeem name
- `c` — New cost

</details>

<details><summary><strong>redeem:complete</strong></summary>

Marks the currently handled redemption as completed.

**Arguments**
- *(none)*

**Notes**
- Can only be used during a redeem event
- Uses event-scoped variables to identify the redemption

</details>

<details><summary><strong>redeem:reject</strong></summary>

Rejects the currently handled redemption.

**Arguments**
- *(none)*

**Notes**
- Can only be used during a redeem event
- Uses event-scoped variables to identify the redemption

</details>

---

## Currency

<details><summary><strong>currency:set</strong></summary>

Sets a user currency balance to an explicit value.

**Arguments**
- `u` (required) — Target user
- `v` (required) — Value (supports expressions)

</details>

<details><summary><strong>currency:modify</strong></summary>

Modifies a user currency balance by a delta.

**Arguments**
- `u` (required) — Target user
- `v` (required) — Delta value (supports expressions)

</details>

---

## Spinner

<details><summary><strong>spinner:spin</strong></summary>

Queues a spin for a spinner widget.

**Arguments**
- `name` (required) — Spinner name

</details>

<details><summary><strong>spinner:populate</strong></summary>

Populates a spinner from a list variable.

**Arguments**
- `name` (required) — Spinner name
- `list` (required) — List variable name

</details>

---

## Misc / System

<details><summary><strong>wait</strong></summary>

Pauses execution for a duration.

**Arguments**
- `t` (required) — Time in seconds

</details>

<details><summary><strong>notify</strong></summary>

Displays a local notification.

**Arguments**
- `t` (required) — Message text

</details>

<details><summary><strong>playsound</strong></summary>

Plays a local sound file from the resources directory.

**Arguments**
- `s` (required) — Sound name or relative path

</details>

<details><summary><strong>tts</strong></summary>

Plays a text-to-speech message.

**Arguments**
- `m` (required) — Message text
- `v` (required) — Voice identifier
- `h` — Halt current TTS (`true` / `false`)
- `l` — Character limit

</details>

<details><summary><strong>syscmd</strong></summary>

Executes a system command.

**Arguments**
- `c` (required) — Command and arguments

</details>

<details><summary><strong>webhook</strong></summary>

Sends a Discord webhook defined in configuration.

**Arguments**
- `n` (required) — Webhook name

</details>

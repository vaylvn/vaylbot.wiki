Before diving into commands, events, or actions, it helps to understand **how Vayl thinks**.

Vayl is built around a simple idea:

> **Something happens → Vayl checks conditions → Vayl performs actions**

Everything else is just structure around that.

---

## The core flow

At its core, Vayl works like this:

1. **An event occurs**
2. **Optional conditionals are evaluated**
3. **One or more actions are executed**

That’s it.

If you understand this flow, the rest of the documentation will make sense.

---

## Events: *when something happens*

An **event** is the trigger.

Examples:
- A chat message is sent
- A command is used (`!hello`)
- A channel point redeem is redeemed
- A specific phrase appears in chat
- A timer fires

Events do **nothing by themselves** — they only define *when* something should happen.

---

## Actions: *what Vayl does*

An **action** is the thing Vayl actually performs.

Examples:
- Send a chat message
- Play a sound effect
- Modify a variable
- Control OBS
- Wait, loop, or branch logic

Events don’t contain logic — actions do.

Most setups are simply:
> One event → several actions

---

## Conditionals: *should this run?*

**Conditionals** are optional checks that decide whether actions run.

Examples:
- Only run if a variable is above a value
- Only run if the user is a moderator
- Only run if a cooldown has expired

If a conditional fails:
- The actions are skipped
- Nothing breaks
- The event simply ends

---

## Variables: *memory*

**Variables** let Vayl remember things between events.

Examples:
- Counters
- Scores
- State flags
- Tables of data

Variables can be:
- Read
- Modified
- Compared in conditionals
- Inserted into messages via tags

---

## Tags: *dynamic values*

**Tags** are placeholders that get replaced at runtime.

Examples:
- Usernames
- Variable values
- Event data

Tags allow actions and messages to adapt based on context.

---

## Putting it together

A typical setup looks like this:

- **Event:** Chat command `!death`
- **Conditional:** User is not on cooldown
- **Action 1:** Increase a counter
- **Action 2:** Send a message using a tag
- **Action 3:** Play a sound effect

Nothing here is special — it’s just the same flow applied repeatedly.

---

## Important mindset

- Vayl is **event-driven**
- Nothing runs unless an event triggers it
- Configuration files describe behaviour, not code
- You don’t need to use everything to get value

You can start simple and layer complexity over time.

---

## Where to go next

If you’re new, the usual next steps are:
- **Commands** – for chat interaction
- **Events** – to understand triggers
- **Actions** – to see what Vayl can do

There is no required order — use what you need.

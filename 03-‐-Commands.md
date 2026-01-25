Commands allow chat messages like `!hello` or `!airhorn` to trigger behaviour in Vayl.

From the user’s perspective, a command is simple:  
Type a command → something happens

Under the hood, commands follow the same flow as everything else in Vayl.

---

## How commands work

When a command is used:

1. A user types the command in chat
2. Vayl checks permissions and cooldowns (if configured)
3. Vayl executes the command’s actions

Commands themselves do not contain logic — they execute **actions**.

---

## Command types

Vayl supports multiple command types. While they live in different configuration files, they all behave in broadly the same way.

### Default commands

Default commands:
- Ship with Vayl
- Are pre-defined

They follow the same execution rules as custom commands, but require little or no setup.

---

### Custom commands

Custom commands are user-defined commands that:
- Trigger on a chat message
- Can run one or more actions
- Support cooldowns and permissions

These are the most flexible and commonly used command type.

---

### SFX commands

SFX commands are specialised custom commands designed for sound playback.

They:
- Trigger from chat
- Still use actions internally
- Support cooldowns like normal commands

Conceptually, they are just custom commands with a focused purpose.

---

## Basic command structure

At a high level, most commands define:
- A command name
- Optional cooldowns or permissions
- A list of actions to execute

Example (custom command):

```yml
universal-cooldown: 0
command:
    hello:
        cooldown: 
            global: 0
            user: 0
        permission: all
        actions:
        - chat:message | m:Hello!
```

This command:
- Triggers on `!hello`
- Has a 10 second cooldown
- Sends a chat message when run

---

## SFX command example

```yml
universal-cooldown: 0
global-cooldown: 0
sounds:
    airhorn:
        cooldown: 
            global: 0
            user: 0
        permission: all
        sound: airhorn
```

This command:
- Triggers on `!airhorn`
- Plays a sound effect
- Prevents spam via a cooldown

---

## Actions in commands

Commands do not “do” things directly.

Instead, they execute **actions**, such as:
- Sending chat messages
- Playing sounds
- Modifying variables
- Controlling OBS
- Running logic

A single command can run multiple actions in sequence.

See the **Actions** page for a full breakdown of available actions.

---

## Cooldowns and permissions

Most command types support:
- Cooldowns (per-user or global)
- Permission checks (viewer, moderator, broadcaster, etc.)

If a cooldown or permission check fails:
- The command does not run
- No actions are executed
- Nothing breaks

---

## Using dynamic values

You may see examples that include placeholders such as usernames or values.

These are called **tags** and are resolved at runtime.

Tags allow commands to adapt based on:
- Who ran the command
- Event data
- Variable values

Tags are explained in detail on the **Tags** page.

---

## Summary

- Commands are chat-triggered events
- They execute actions when run
- Different command types exist, but behave similarly
- Most complexity lives in actions, not commands

If you understand how a command triggers actions, you understand commands in Vayl.

---

## Where to go next

Recommended next pages:
- **Actions** – what Vayl can do
- **Tags** – dynamic values and placeholders
- **Events** – non-command triggers

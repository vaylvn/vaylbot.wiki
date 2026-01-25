Vayl supports **dynamic tags** that are resolved at runtime.  
Tags can be used anywhere text is accepted (messages, labels, filenames, etc).

This document lists **global / generic tags** — tags that are always available regardless of event context.

> Event-specific tags (for example: subscription data or redeems) are shown contextually in the dashboard editor and are intentionally not listed here to avoid duplication and stale documentation.

---

## Syntax

```
[tag]
[tag:argument]
[tag:argument:modifier]
```

If a tag cannot be resolved, it fails **gracefully** (empty string or `_none_`, depending on context).

---

## Date & Time

| Tag | Description |
|-----|-------------|
| `[system:dateuk]` | Current date (DD/MM/YY) |
| `[system:dateus]` | Current date (MM/DD/YY) |
| `[system:time]` | Current time (HH:MM:SS) |

---

## Channel State (Twitch)

| Tag | Description |
|-----|-------------|
| `[viewers]` | Current viewer count (0 if offline) |
| `[followers]` | Total followers (excluding the bot) |
| `[subscribers]` | Total subscribers (excluding the bot) |

### Randomised users

| Tag | Description |
|-----|-------------|
| `[rfollower]` | Random follower |
| `[rfollower:N]` | N random followers |
| `[rsubscriber]` | Random subscriber |
| `[rsubscriber:N]` | N random subscribers |
| `[ruser]` | Random active chatter |
| `[ruser:N]` | N random active chatters |

If no valid users exist, the tag resolves to an empty string.

---

## Stream Uptime

### Basic
```
[uptime] → 2h 14m 03s
```

### Unit-based
```
[uptime:seconds]
[uptime:minutes]
[uptime:hours]
[uptime:days]
```

### Presets
```
[uptime:full]
[uptime:clean]
```

### Custom formatting
```
[uptime:{HH}:{MM}:{SS}]
[uptime:{TOTAL_M}]
```

Supported tokens:
```
{D} {H} {M} {S}
{HH} {MM} {SS}
{TOTAL_S} {TOTAL_M} {TOTAL_H}
```

If the channel is offline, uptime resolves to `Offline`.

---

## Variables (File-Backed)

Variables are stored on disk and resolved dynamically.

### Types

| Tag | Description |
|-----|-------------|
| `[integer:path/to/file]` | Integer value (defaults to `0`) |
| `[text:path/to/file]` | Text value |
| `[boolean:path/to/file]` | Boolean value |
| `[list:name]` | List contents |

If a file does not exist, it is automatically created with a safe default.

---

### List helpers

| Tag | Description |
|-----|-------------|
| `[rlist:name]` | Random list entry |
| `[rlist:name:N]` | N random list entries |
| `[clist:name:text]` | Count of `text` in list |
| `[toplist:name]` | Most frequent list entry |

Lists are newline-delimited text files.

---

## Tables (Advanced)

Tables allow structured data access from YAML files.

### Syntax
```
[table:file:tree:query]
```

### Examples
```
[table:scores::1.key]
[table:scores::1.value]
[table:scores::username.index]
```

### Query types

- `N.key` / `N.value` — Nth entry after sorting by value (descending)
- `key.index` — Rank position of a key
- `key` — Direct key lookup

Notes:
- Sorting attempts numeric comparison first, then string
- Negative indices are supported
- Missing values resolve to `_none_`

---

## Random & Utility

| Tag | Description |
|-----|-------------|
| `[rnumber:A-B]` | Random integer between A and B |
| `[xstring:text:N]` | Repeat `text` N times |

Example:
```
[xstring:ha:3] → hahaha
```

---

## Media Resolution

Media tags resolve files from the `/resources` directory.

| Tag | Description |
|-----|-------------|
| `[image:name]` | Image file |
| `[sound:name]` | Audio file |
| `[video:name]` | Video file |

Notes:
- File extensions are auto-resolved
- Relative paths are supported
- Missing files resolve to an empty string

---

## OBS (If Connected)

| Tag | Description |
|-----|-------------|
| `[obs:scene]` | Current program scene |
| `[obs:muted:SourceName]` | `true` / `false` |

If OBS is not connected, tags resolve to safe defaults.

---

## Currency System

| Tag | Description |
|-----|-------------|
| `[currency:user]` | User balance |
| `[currency:user:balance]` | User balance |
| `[currency:user:rank]` | User rank |
| `[currency:@user]` | Balance by username |
| `[currency:top:N:name]` | Top N user name |
| `[currency:top:N:amount]` | Top N balance |

If a user cannot be resolved, the tag returns `_none_`.

---

## Nicknames

```
[nickname:username]
```

Resolves custom nicknames from `nicknames.yml`.  
If no nickname exists, the original name is used.

---

## Event-Specific Tags

Some events expose additional tags that are **only valid in that context**.

These tags are shown directly in the dashboard editor when configuring an action and are not listed here.

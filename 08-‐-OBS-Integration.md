Vayl integrates with OBS via the **OBS WebSocket** protocol.  
This allows actions to control scenes, sources, filters, media, and audio in real time.

This page covers **setup and configuration**, not individual OBS actions  
(those are documented on the Actions page).

---

## Requirements

- OBS Studio
- OBS WebSocket (built-in for OBS 28+)

---

## Enabling OBS WebSocket

In OBS:

1. Open **Tools → WebSocket Server Settings**
2. Enable **WebSocket Server**
3. Set a **Server Password** (recommended)
4. Note the **Port** (default: `4455`)

OBS must be running for Vayl to establish a connection.

---

## Configuration

OBS integration is configured in:

```
configuration/configuration.yml
```

### Example Configuration

```yml
obs:
    enabled: true
    index-frequency: 60
    hostname: localhost
    port: 4455
    password: password
```

### Fields

| Field | Description |
|------|-------------|
| `enabled` | Enables or disables OBS integration |
| `index-frequency` | Interval (seconds) between re-indexing OBS sources/scenes |
| `hostname` | OBS WebSocket host (usually `localhost`) |
| `port` | WebSocket port |
| `password` | WebSocket password |

---

## Connection Behaviour

- OBS connection is **lazy-loaded**
- The connection is established only when an OBS action is encountered
- If OBS is not running, OBS actions are skipped gracefully

You will see a notification if an OBS action is skipped due to no connection.

---

## Source & Scene Naming

OBS actions rely on **exact name matching**.

This applies to:
- Scenes
- Sources
- Filters
- Media sources

Names are **case-sensitive** and must match OBS exactly.

---

## Filters

Filter actions require:
- The source name
- The filter name
- The filter must already exist in OBS

Vayl does not create or delete filters, it only toggles or modifies them.

---

## Media Sources

Media actions operate on **Media Source** inputs.

Supported operations include:
- Play / pause / stop
- Restart
- Next / previous
- Cursor seek (numeric values)

Media files must be accessible to OBS on the local system.

---

## Audio Control

Audio actions modify source volume over time.

Features:
- Absolute or relative volume changes
- Step-based fades
- Duration-based interpolation

Volume values are clamped safely to prevent invalid states.

---

## Error Handling

If an OBS action fails:
- The action is skipped
- Execution continues
- An error is logged

OBS errors will **never crash** an action chain.

---

## Common Issues

### OBS actions do nothing
- OBS is not running
- WebSocket server is disabled
- Password or port is incorrect

### "Skipping Action: No active OBS connection"
- OBS was not available when the action executed

### Source or scene not found
- Name mismatch
- Source exists in a different scene collection

---

## Best Practices

- Start OBS before Vayl
- Keep source names simple and consistent
- Avoid renaming sources used by automation
- Test OBS actions manually before chaining them

---

## Summary

- OBS integration is optional but powerful
- Configuration lives in `configuration.yml`
- OBS actions fail safely
- Naming consistency is critical

OBS integration allows Vayl to bridge chat automation and live production reliably.

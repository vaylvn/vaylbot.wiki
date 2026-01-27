This page covers common questions, failure cases, and intentional design decisions in Vayl.

The questions here are not about *how to use* features — they explain *why things behave the way they do*.

---

## Why didn’t my action run?

Actions may be skipped if:

- The action name is invalid
- A required argument is missing
- A dependency is unavailable (e.g. OBS is not running)
- The action requires an event context that is not active

Skipped actions do **not** stop execution.  
Vayl is designed to fail safely and continue processing.

---

## Why is my tag resolving to `_none_` or empty?

This usually means one of the following:

- The variable or resource does not exist
- The variable type does not match the tag type
- The lookup failed safely (e.g. missing table key)
- An event-only tag is used outside its event context

Tags never throw fatal errors — unresolved tags are replaced with safe defaults.

---

## Why didn’t my conditional fire?

Common causes include:

- The condition evaluated to `false`
- A section name was misspelled or not found
- A tag inside the condition resolved unexpectedly
- The conditional file was not found

Conditionals fail safely.  
If evaluation fails, the conditional is skipped and execution continues.

---

## Why does Vayl say “Skipping Action”?

This message indicates **intentional non-fatal behaviour**.

Common reasons:
- OBS is not connected
- A source, file, or resource could not be found
- A conditional or actionpack does not exist
- The action is not valid in the current context

This prevents one failure from breaking an entire action chain.

---

## Where are variables stored?

Global variables are stored on disk:

```
data/variables/
```

Each variable type has its own folder:
- `text`
- `number`
- `boolean`
- `list`
- `table`

Local variables created with the `variable` action exist **only for the duration of the action chain** and are not saved.

---

## Why is Vayl mostly locally hosted?

Vayl is designed to run locally to ensure:

- Low latency
- Full control over OBS and system resources
- No dependency on external services
- No account sharing or hosted bot limits

This also avoids requiring users to trust a third-party server with credentials or stream control.

---

## Why aren’t there built-in alert widgets?

Vayl focuses on **logic and automation**, not presentation.

Alert widgets:
- Are highly subjective
- Vary per streamer
- Are better handled by OBS browser sources or third-party tools

Vayl is intended to *control* systems, not replace overlay tooling.

---

## Does Vayl stop if something errors?

No.

Vayl is designed around **graceful failure**:
- Errors are logged
- Invalid actions are skipped
- Execution continues whenever possible

This is intentional and critical for live environments.

---

## Why can’t I use the name “vaylbot” in chat actions?

This restriction exists primarily due to **Twitch API and OAuth limitations**, not an arbitrary design choice.

Vayl is designed to run **locally**, with each user operating their own instance. In this model:

- Bot credentials **cannot be safely embedded** inside the executable
- Twitch does **not allow** the same bot identity or application to run concurrently across multiple IPs
- Running multiple local instances under a shared `vaylbot` identity would violate Twitch’s API usage rules and risk enforcement

Hosted bot platforms avoid this problem because they:

- Run from a single server
- Use one controlled bot identity
- Operate within Twitch’s expected OAuth model

A local-first system cannot do this safely or compliantly.

For this reason, the `vaylbot` identity is reserved internally and excluded from user-facing chat logic.

---

### Using your own bot account

Instead of `vaylbot`, users are expected to:

- Create their **own Twitch bot account**
- Authenticate that account with Vayl
- Use it for all chat-based actions and automation

This ensures:

- Full API compliance
- No shared credentials
- No cross-instance conflicts
- Better long-term reliability

As a secondary benefit, this also prevents self-triggering loops and recursive automation, but the **core reason is Twitch API compliance and account safety**.

---

## Summary

Vayl prioritizes:
- Predictability over magic
- Safety over strictness
- Local control over hosted convenience

Most “limitations” are deliberate design decisions.

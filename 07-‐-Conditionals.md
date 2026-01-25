Conditionals allow Vayl to branch execution based on logic.  
They are the primary tool for **decision-making**, **game logic**, and **flow control**.

A conditional evaluates an expression and then runs one of two action lists:  
`true` or `false`.

---

## How Conditionals Work

When a `conditional` action is encountered in an action chain:

1. The conditional file is loaded
2. The specified conditional section is selected
3. The condition expression is evaluated
4. The matching branch (`true` or `false`) is executed immediately
5. Execution then resumes **after** the conditional in the original action chain

Conditionals do **not** stop the parent action chain unless explicitly designed to.

---

## Conditional Files

Conditionals are defined in YAML files located at:

```
configuration/conditionals/
```

Each file can contain **multiple named conditional sections**.

Example filename:
```
swajack.yml
```

---

## Conditional Structure

A conditional section has the following structure:

```yml
section_name:
  condition: '<expression>'
  true:
    - action
    - action
  false:
    - action
    - action
```

### Fields

| Field | Description |
|------|-------------|
| `condition` | Expression that evaluates to `true` or `false` |
| `true` | Actions to run if the condition evaluates to `true` |
| `false` | Actions to run if the condition evaluates to `false` |

The `false` block may be omitted or left empty.

---

## Calling a Conditional

Conditionals are invoked using the `conditional` action:

```
conditional | n:file;section
```

### Examples

Call the default section in a conditional file:
```
conditional | n:swajack
```

Call a specific section:
```
conditional | n:swajack;chat
```

---

## Expressions & Tags

- The `condition` field supports:
  - Tags
  - Variables
  - Standard Python logical operators

Before evaluation:
- All tags are resolved
- Lists resolve to Python lists
- Numbers resolve to numbers

Example:
```yml
condition: '[number:score] < 21 and [number:cards] < 10'
```

---

## Variable Scope

Conditionals share the **same variable scope** as the parent action chain.

This means:
- Global variables are accessible
- Local variables created earlier in the chain are accessible
- Variables modified inside a conditional persist after it completes

Conditionals do **not** create a new scope.

---

## Nested Conditionals

Conditionals can call other conditionals.

This allows:
- Multi-stage logic
- Game trees
- State machines

Example:
```yml
true:
  - conditional | n:swajack;wincheck
```

There is no limit on nesting depth beyond practical readability.

---

## Real Example (Simplified)

```yml
start:
  condition: '"[text:SJplayer]" != "swausage"'
  true:
    - conditional | n:swajack;chat
  false:
    - conditional | n:swajack;swa
```

This checks the active player and routes execution accordingly.

---

## Failure Behaviour

- If a conditional file cannot be found, the action is skipped
- If a section is missing, the file root is used as a fallback
- If evaluation fails, the conditional is skipped and execution continues

Errors are logged but do not crash the action chain.

---

## When to Use Conditionals

Use conditionals when you need:
- Branching logic
- Win / loss checks
- State validation
- Controlled recursion
- Complex minigame flow

Avoid conditionals for:
- Simple variable updates
- Linear action sequences

---

## Summary

- Conditionals evaluate logic and branch execution
- They run **inline** and return control to the parent chain
- They share full variable scope
- They are composable, nestable, and deterministic

Conditionals are the backbone of advanced Vayl automation.

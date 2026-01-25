Variables store values that can be reused later using tags.  
Depending on how they are created, variables can be **global (persistent)** or **local (temporary)**.

Once a variable is set, it can be referenced immediately using the tag system.

---

## Global Variables (Persistent)

Global variables are stored on disk and persist between bot restarts.  
They are available to all actions, commands, and events once created.

Each global variable is stored as a file inside its respective `variables/` folder.

### Global Variable Types

| Type | Description |
|------|-------------|
| **Text** | Stores a string value |
| **Number** | Stores an integer value |
| **Boolean** | Stores a `true` / `false` value |
| **List** | Stores a newline-delimited list of values |
| **Table** | Stores structured key/value data |

---

## Setting Global Variables

Global variables are set using their corresponding variable actions.

The following variable types support **eval expressions** when being set:
- Text
- Number
- Boolean
- Variable

Expressions are evaluated first, then the final value is stored.

Tables and lists are modified using their dedicated actions rather than direct eval assignment.

---

## Referencing Variables

Once set, global variables can be referenced using tags.

Tag syntax generally follows:
```
[type:path]
```

Examples:
```
[text:greeting]
[integer:counter]
[boolean:is_live]
[list:quotes]
```

See **Tags Reference** for the complete tag syntax, helpers, and advanced usage.

---

## Lists (Special Behaviour)

Lists are global variables stored as newline-delimited text files.

When referenced using tags:
- **Outside conditional checks** → resolves to a comma-separated string
- **Inside conditional checks** → resolves to a Python list

This allows lists to be used naturally in both display output and logical expressions without additional conversion.

---

## Local Variables (Temporary)

Local variables exist only for the duration of the current action chain.

They are not written to disk and are discarded once the chain completes.

Local variables are useful for:
- Temporary values
- Intermediate calculations
- Control flow
- One-off comparisons

Local variables support **eval expressions** and can be referenced immediately using tags within the same action chain.

---

## Local and Global Interoperability

A local variable can be used to set a global variable later in the same action chain.

This allows complex calculations or logic to be performed locally before committing a final value to disk.

---

## Global vs Local Variables

| Feature | Global Variable | Local Variable |
|--------|----------------|----------------|
| Persist after restart | Yes | No |
| Stored on disk | Yes | No |
| Available outside chain | Yes | No |
| Supports eval | Yes | Yes |
| Referencable via tags | Yes | Yes (within chain) |

---

## Tables (Advanced)

Tables store structured key/value data and are always global.

They are accessed and queried using table tags rather than simple value tags.

See **Tags Reference** for table query syntax and examples.

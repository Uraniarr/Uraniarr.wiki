# Welcome to the Uraniarr wiki!

## Templating Guide
### Template Syntax Guide

Templates use **double-wrapped blocks**:

```
{{ ... }}
```

Each block contains:

- an attribute reference inside `{ ... }`
- optional literal text that is included only if the attribute resolves

If the attribute exists → the whole block renders.
If it does not → the entire block is removed (including any literal text inside the block).

---

#### Attribute Access

You may reference attributes from the `book`, `author`, and `series` objects.

Attributes must be written as:

```
{{book.name}}
{{author.name}}
{{series.name}}
```

##### Attribute Table (with example values)

| Namespace | Attribute | Example Value |
|----------|-----------|-----------------------------|
| **book** | `book.key` | `B82F19DA35A` |
|          | `book.name` | `The Fellowship of the Ring` |
|          | `book.position` | `1`, `001` or `1.5` |
| **author** | `author.key` | `A2C31F9ADA1` |
|            | `author.name` | `J. R. R. Tolkien` |
| **series** | `series.key` | `S91AB342CD1` |
|            | `series.name` | `The Lord of the Rings` |

---

#### Coalescing (`??`)

Inside the inner `{ ... }`, you may specify fallback attributes:

```
{{series.name ?? author.name}}
```

Evaluation is left → right.
The first non-empty attribute is used.
If all are empty → the entire `{{ ... }}` block is removed.

Multiple fallbacks are valid:

```
{{book.name ?? series.name ?? author.name}}
```

---

#### Literal Content Inside Blocks

Literal text inside the outer `{{ ... }}` but **outside** the inner `{ ... }` is included only if the attribute resolves.

Example:

```
{{book.position} - }
```

- If `book.position` exists → `01 - `
- If it does not → the whole block disappears

This applies to any literal: spaces, punctuation, prefixes, suffixes, etc.

---

#### Literal Content Outside Blocks

Anything outside `{{ ... }}` is always literal and kept exactly as you write it.

Example:

```
{{author.name}}/v.1/{{book.name}}
```

The `v.1` will always remains.

---

#### Practical Examples

####### Author / Series / Number – Title

```
{{author.name}}/{{series.name}}/{{book.position} - }{{book.name}}
```

####### Series fallback to Author

```
{{series.name ?? author.name}}/{{book.position} - }{{book.name}}
```

####### Author / Title

```
{{author.name}}/{{book.name}}
```


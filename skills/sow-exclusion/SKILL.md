---
name: sow-exclusion
description: "Copies exclusions from the statement of work. Use when writing exclusions, a not-included list, or a scope boundary."
license: MIT
---

# SOW exclusion

Every exclusion is copied from the statement of work.

This is for People marking what a project will not do. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the statement of work. Copy the exclusions.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "sow": "Data migration is excluded. Weekend support is excluded.",
  "lines": [
    "Data migration is excluded",
    "Weekend support is excluded"
  ]
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the exclusions.

Ask: Ship it, or change it?

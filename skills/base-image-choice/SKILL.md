---
name: base-image-choice
description: "Checks that the base image is one of the approved tags. Use when writing a FROM line."
license: MIT
---

# Base image

The image is copied from the approved list.

This is for People choosing a base image from the approved list. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the spec, schema, or allow list first. The draft may use only names and numbers copied from it.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "options": [
    "python:3.12-slim",
    "python:3.11-slim"
  ],
  "chosen": "python:3.12-slim"
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the draft and the spec line it came from. Do not deploy, merge, or run it against production.

Ask: Ship it, or change it?

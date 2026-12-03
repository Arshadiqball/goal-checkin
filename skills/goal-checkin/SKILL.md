---
name: goal-checkin
description: "The check-in has an owner on the roster and a date on or after today. Use when writing a goal check-in, a target review, or a progress task."
license: MIT
---

# Goal check-in

The check-in names an owner on the roster and a date on or after today.

This is for People checking a goal with an owner and a date. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Name the check and who will do it.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "roster": [
    "Sam",
    "Nia"
  ],
  "today": "2026-04-01",
  "items": [
    {
      "task": "Compare the week against the invoice goal",
      "owner": "Sam",
      "due": "2026-04-03"
    }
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

Show the check.

Ask: Ship it, or change it?

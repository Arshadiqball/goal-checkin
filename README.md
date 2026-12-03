# goal-checkin

People checking a goal with an owner and a date.

The check-in names an owner on the roster and a date on or after today.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/goal-checkin
```

Manual:

```bash
cp -r skills/goal-checkin ~/.claude/skills/goal-checkin
```

## Command

```bash
python skills/goal-checkin/scripts/check.py check skills/goal-checkin/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?

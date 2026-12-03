# break-glass

People recording a short emergency access window.

The end date is after the start date, and both dates are in the note.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/break-glass
```

Manual:

```bash
cp -r skills/break-glass ~/.claude/skills/break-glass
```

## Command

```bash
python skills/break-glass/scripts/check.py check skills/break-glass/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?

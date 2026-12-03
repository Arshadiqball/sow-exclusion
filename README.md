# sow-exclusion

People marking what a project will not do.

Every exclusion is copied from the statement of work.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/sow-exclusion
```

Manual:

```bash
cp -r skills/sow-exclusion ~/.claude/skills/sow-exclusion
```

## Command

```bash
python skills/sow-exclusion/scripts/check.py check skills/sow-exclusion/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?

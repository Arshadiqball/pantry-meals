# pantry-meals

People planning meals from what is actually in the kitchen.

No ingredient appears in both lists. Shop items are used. Pantry items you name are the ones you have.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/pantry-meals
```

Manual:

```bash
cp -r skills/pantry-meals ~/.claude/skills/pantry-meals
```

## Command

```bash
python skills/pantry-meals/scripts/check.py check skills/pantry-meals/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?

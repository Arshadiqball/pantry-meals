---
name: pantry-meals
description: "Every ingredient is in the pantry or on the shop list, never both, and every shop item is used by a meal. Use when planning meals or a grocery list from a pantry."
license: MIT
---

# Pantry meals

No ingredient appears in both lists. Shop items are used. Pantry items you name are the ones you have.

This is for People planning meals from what is actually in the kitchen. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

List the pantry, the meals, and the shop list.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "pantry": [
    "rice",
    "egg"
  ],
  "shop": [
    "onion"
  ],
  "meals": [
    {
      "name": "rice bowl",
      "ingredients": [
        "rice",
        "egg",
        "onion"
      ]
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

Show the meals and the shop list.

Ask: Ship it, or change it?

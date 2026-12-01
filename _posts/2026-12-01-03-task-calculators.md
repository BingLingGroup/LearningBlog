---
title: Task Calculators learning diary
date: 2026-12-01 19:39:00 +02:00
categories: [programming, web]
tags: [html, javascript, float, diary]
author: Kang
---
# [Task Calculators](https://github.com/BingLingGroup/TaskCalculators)

Three calculators sharing the same logic: a dropdown for the operator, radio buttons for the operator, and ▲/▼ buttons that step each number up or down.

## Bullet points
- **DOM access:** `document.getElementById(id).value` reads an input, and `.textContent` writes the result.
- **Events:** `addEventListener("click", () => {...})` attaches behaviour to a button without inline attributes.
- **Reuse:** a single `calculator(value1, value2, operator)` function uses an `if / else if` chain on the operator. Helper functions take element IDs as parameters, so the same code serves all three tasks.
- **Type conversion:** input values are strings, so `Number()` converts them before arithmetic.
- **Decimal precision:** I counted decimal places by stripping the integer part with a regular expression (`/^\d+\./`) and measuring the remainder. Then `toFixed()` and a ternary (`dec1 > dec2 ? dec1 : dec2`) formatted the result. `parseFloat` removed trailing zeros, and for division I scaled both numbers by `10 ** decimals` to avoid floating-point drift.

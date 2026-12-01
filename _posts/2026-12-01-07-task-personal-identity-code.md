---
title: Task Personal Identity Code
date: 2026-12-01 20:34:00 +02:00
categories: [programming, web]
tags: [javascript, date, moment.js, diary]
author: Kang
---
# [Task Personal Identity Code](https://github.com/BingLingGroup/TaskPersonalIdentityCode) 

A tool for Finnish personal identity codes (such as 131052-308T). It validates a code and reports sex and age, creates the control character for a 10-character code, and builds a code from a birth date, sex and individual number.

## Bullet points
- **External library:** Moment.js loads from a CDN. The `integrity` hash verifies the file is unmodified, and `crossorigin="anonymous"` allows that check.
- **Dates:** `moment(text, "DD/MM/YYYY", true)` parses strictly, and `isValid()` tells me whether the date exists. `invalidAt()` returns which part failed (0 = year, 1 = month), which let me report specific errors. `format("DDMMYY")` produces the date part of the code.
- **Age:** `moment.duration(now.diff(birth))` gives years, months and days from a single difference.

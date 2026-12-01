---
title: Task String Handling
date: 2026-12-01 20:34:00 +02:00
categories: [programming, web]
tags: [javascript, string, diary]
author: Kang
---
# [Task String Handling](https://github.com/BingLingGroup/TaskStringHandling)

Three string tools: counting how many times the letter "L" appears, counting vowels (including å, ä and ö), and checking whether a word is a palindrome.

## Bullet points
- **Regular expressions:** `/[aeiouyåäö]/gi` matches any vowel. The `g` flag finds every match, and `i` ignores case. Including Finnish and Swedish letters showed me that regex character classes handle non-English text.
- **`match()` results:** it returns an array of matches, or `null` when nothing matches, so the code checks for `null` before using `.length`.

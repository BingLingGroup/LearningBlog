---
title: Task Google Map Search
date: 2026-12-01 19:40:00 +02:00
categories: [programming, web]
tags: [html, javascript, iframe, diary]
author: Kang
---
# [Task Google Map Search](https://github.com/BingLingGroup/TaskGoogleMapSearch)

An embedded Google Map that moves to a new address when I enter a street and city and press the Search button or the Enter key.

## Bullet points
- **Embedding:** `<iframe>` shows another page inside mine. The URL `maps.google.com/maps?q=...&output=embed` returns an embeddable map, and the query can be coordinates or an address. Attributes like `loading="lazy"` delay loading until needed, and `referrerpolicy` controls what referrer data is sent.
- **Updating the map:** assigning a new string to the iframe's `.src` reloads it.
- **Building the URL:** template literals (`${...}`) insert the input values, and `replaceAll(" ", "+")` makes the text suitable for a query string.
- **One handler, two inputs:** `if (event.key === "Enter" || event.type === "click")` lets the same function respond to both keyboard and mouse input, so I could register it on the two text boxes (`keydown`) and the button (`click`).

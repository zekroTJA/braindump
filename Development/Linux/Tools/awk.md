---
title: Examples
tags: []
created: 2026-12-27T09:39:13Z
updated: 2026-12-27T09:42:05Z
---

# Examples

## Print with padding

```bash
echo "foo bar" | awk '{ printf "|%-5s|%5s|\n", $1, $2 }'

# Outputs:
# |foo  |  bar|
```
> See [[awk]]

# Resources

- Cheat Sheet: https://quickref.me/awk.html#awk-loops
- Learn X in Y Minutes: https://learnxinyminutes.com/awk/

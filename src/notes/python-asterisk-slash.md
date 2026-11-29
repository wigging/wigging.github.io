---
date: November 29, 2026
description: Use an asterisk and a slash in Python function definitions to control argument usage.
tags: python
---

## Asterisk and Slash in Python Function Parameters

In a Python function definition, `*` and `/` separate parameters into groups. Neither symbol takes a value. The table below summarizes the effects of these symbols. Examples are given in the following sections.

<table style="border: var(--site-border); border-radius: 0.3rem; border-spacing: 0.75em 0.25em; text-align: left;">
  <thead>
    <tr><th>Definition</th><th>Parameter <code>a</code></th><th>Parameter <code>b</code></th></tr>
  </thead>
  <tbody>
    <tr><td><code>f(a, *, b)</code></td><td>By position or keyword</td><td>By keyword only</td></tr>
    <tr><td><code>f(a, /, b)</code></td><td>By position only</td><td>By position or keyword</td></tr>
  </tbody>
</table>

### Asterisk

A bare `*` makes the parameters after it keyword-only. Here, spelling out `uppercase=True` tells the reader what the flag does. The `name` parameter comes before `*`, so it can be passed by position or by keyword.

```python
def username(name, *, uppercase=False):
    return name.upper() if uppercase else name.lower()


username("Ada", uppercase=True)  # 'ADA'
username(name="Ada")             # 'ada'
# username("Ada", True)          # TypeError: uppercase must be named
```

### Slash

In Python 3.8 and later, `/` makes the parameters before it positional-only. With the slash at the end, the first argument supplies `first` and the second supplies `last`. Neither parameter name is part of the calling interface, so renaming one won't break callers.

```python
def username(first, last, /):
    return (first[0] + last).lower()


username("Ada", "Lovelace")           # 'alovelace'
# username("Ada", last="Lovelace")    # TypeError: last is positional-only
```

Move `/` between `first` and `last`, and only `first` remains positional-only. Now the caller can pass `last` either by position or by keyword.

```python
def username(first, /, last):
    return (first[0] + last).lower()


username("Ada", "Lovelace")            # 'alovelace'
username("Ada", last="Lovelace")       # 'alovelace'
# username(first="Ada", last="Lovelace")  # TypeError: first is positional-only
```

### Slash and asterisk

When both markers appear, `/` comes first. Read the signature from left to right: `name` must be passed by position, `suffix` can be passed either way, and `uppercase` must be named if supplied. The two calls below differ only in how they pass the suffix.

```python
def username(name, /, suffix, *, uppercase=False):
    handle = name + suffix
    return handle.upper() if uppercase else handle.lower()


username("Ada", "42", uppercase=True)         # 'ADA42'
username("Ada", suffix="42", uppercase=True)  # 'ADA42'
# username("Ada", "42", True)                # TypeError: uppercase must be named
```

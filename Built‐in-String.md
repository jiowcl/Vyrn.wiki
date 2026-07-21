# Built-in String  

Indices are **1-based**. Negative indices count from the end (Lua-style) where supported.

| Call | Returns | Notes |
|------|---------|--------|
| `string.len(s)` | number | Byte/character length |
| `string.upper(s)` / `string.lower(s)` | string | Case fold |
| `string.sub(s, i [, j])` | string | Substring |
| `string.find(s, pattern [, init])` | number\|nil | Plain substring find (not full Lua patterns) |
| `string.rep(s, n)` | string | Repeat |
| `string.reverse(s)` | string | Reverse |
| `string.trim(s)` | string | Strip leading/trailing whitespace |
| `string.char(...)` | string | Code points → string |
| `string.byte(s [, i [, j]])` | number | Byte at index |
| `string.format(fmt, ...)` | string | Limited `printf`-style format |
| `string.gsub(s, pattern, repl)` | string | Plain replace (subset of Lua `gsub`) |
| `string.startswith(s, prefix)` | bool | Prefix test |
| `string.endswith(s, suffix)` | bool | Suffix test |
| `string.split(s, delim [, limit])` | table | Array of segments |
# Built-in

## Globals  

| Call | Returns | Notes |
|------|---------|--------|
| `print(...)` | `nil` | Space-separated `tostring` of each arg; newline |
| `type(v)` | string | `"nil"` / `"boolean"` / `"number"` / `"string"` / `"table"` / `"function"` |
| `tostring(v)` | string | Coerce to string |
| `require(mod)` | module | Load/cache a module (see import/`require` behavior in VyrnSpec) |
| `readline([prompt])` | string | Read a line from stdin |
| `pcall(f, ...)` | `ok, ...` | Protect call; first result is boolean success |
| `error(msg)` | — | Abort with message |
| `assert(v [, msg])` | `v, ...` | Error if `v` is `nil`/`false` |
| `timer()` | number | High-resolution elapsed seconds (monotonic) |
| `select(index, ...)` / `select("#", ...)` | var | Lua-style select |
| `unpack(t [, i [, j]])` | var | Alias of `table.unpack` |
| `ipairs(t)` | iter, t, 0 | Array iterator factory |
| `pairs(t)` | iter, t, nil | Hash/array iterator factory |
| `next(t [, k])` | `k, v` or nil | Next key/value in table |

Internal iterators `ipairs_iter` / `pairs_iter` / `coroutine.wrap_call` are implementation details.

---

## String  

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

---

## Math  

Angles for `sin`/`cos`/`tan` are **radians**.

| Call | Returns | Notes |
|------|---------|--------|
| `math.floor(n)` | number | Toward −∞ |
| `math.ceil(n)` | number | Toward +∞ |
| `math.abs(n)` | number | Absolute value |
| `math.sqrt(n)` | number | Square root (`n >= 0`) |
| `math.max(a, b)` | number | Two-arg max |
| `math.min(a, b)` | number | Two-arg min |
| `math.sin(n)` / `math.cos(n)` / `math.tan(n)` | number | Trig |
| `math.deg(n)` / `math.rad(n)` | number | Radians ↔ degrees |
| `math.pow(a, b)` | number | `a ^ b` |
| `math.fmod(a, b)` | number | Floating modulo |
| `math.round(n)` | number | Nearest integer |
| `math.random([m [, n]])` | number | `[0,1)`, or integer in range (Lua-like) |
| `math.randomseed(n)` | nil | Seed PRNG |

---

## Table  

Array part is 1-based. Dense 2D helpers store row-major cells (see VyrnSpec “Flat 2D matrices”).

| Call | Returns | Notes |
|------|---------|--------|
| `table.insert(t, [pos,] v)` | nil | Insert into array part |
| `table.remove(t [, pos])` | value | Remove; default last |
| `table.concat(t [, sep [, i [, j]]])` | string | Join array segment |
| `table.sort(t [, cmp])` | nil | In-place stable sort; optional `cmp(a,b)` → bool |
| `table.foreach(t, f)` | nil | Call `f(k,v)`; stop if non-`nil` return |
| `table.map(t, f)` | table | New array of `f(v)` / mapped values |
| `table.filter(t, f)` | table | Keep entries where `f` is truthy |
| `table.reduce(t, init, f)` | value | Fold `f(acc, k, v)` |
| `table.find(t, f)` | `k, v` or nil | First match |
| `table.index_of(t, v)` / `table.find_index(t, v)` | number\|nil | 1-based array search |
| `table.pack(...)` | table | Values + `n` field |
| `table.unpack(t [, i [, j]])` | var | Spread array segment |
| `table.fields(t)` | table | Struct field names / string keys |
| `table.create2d(rows, cols [, fill])` | table | Dense `rows×cols` (default fill `0`) |
| `table.get2d(t, row, col, cols)` | value | Read cell (often fused to `OP_GET2D`) |
| `table.set2d(t, row, col, cols, val)` | nil | Write cell (often fused to `OP_SET2D`) |

---

## IO  

File handles are tables wrapping an internal slot. Modes follow common `"r"` / `"w"` / `"a"` (and `+` variants where implemented).

| Call | Returns | Notes |
|------|---------|--------|
| `io.open(path [, mode])` | file\|nil | Open file |
| `io.close([file])` | nil | Close handle / default output |
| `io.read(...)` | string\|nil | Read from default input |
| `io.read_chunk([n])` | string\|nil | Bounded cooperative read |
| `io.write(...)` | nil | Write to default output |
| `io.flush([file])` | nil | Flush |
| `io.type(obj)` | string\|nil | `"file"` / `"closed file"` / nil |
| `io.lines([path])` | iterator | Line iterator |
| `file:read` / `:write` / `:close` / `:flush` / `:lines` / `:read_chunk` | … | Methods on open file objects |

---

## OS  

| Call | Returns | Notes |
|------|---------|--------|
| `os.clock()` | number | CPU/process seconds since start |
| `os.time([t])` | number | Unix time (optional table) |
| `os.date([fmt [, time]])` | string | Format time |
| `os.difftime(t2, t1)` | number | `t2 - t1` seconds |
| `os.getenv(name)` | string\|nil | Environment variable |
| `os.remove(path)` | bool | Delete file |
| `os.rename(old, new)` | bool | Rename/move |
| `os.execute(cmd)` | bool | Run shell command |

---

## Path  

Windows-oriented helpers (normalize uses `\`).

| Call | Returns | Notes |
|------|---------|--------|
| `path.join(...)` | string | Join path segments |
| `path.dirname(p)` | string | Directory part (`"."` if empty) |
| `path.basename(p)` | string | File name |
| `path.exists(p)` | bool | File or directory exists |
| `path.normalize(p)` | string | Slash normalize |
| `path.listdir(p)` | table | Directory entries |
| `path.glob(pattern)` | table | Glob matches |

---

## Coroutine  

Lua 5.x–style subset. Coroutine objects are tables with internal `_co_*` fields.

| Call | Returns | Notes |
|------|---------|--------|
| `coroutine.create(f)` | thread | Suspended coroutine |
| `coroutine.resume(co, ...)` | `ok, ...` | Resume; first result is success |
| `coroutine.yield(...)` | … | Yield from inside coroutine |
| `coroutine.status(co)` | string | `"suspended"` / `"running"` / `"dead"` / … |
| `coroutine.wrap(f)` | function | Resume wrapper |
| `coroutine.running()` | thread\|nil | Active coroutine |
| `coroutine.isyieldable()` | bool | True when inside a coroutine |
| `coroutine.close(co)` | bool | Close / tear down |

---

## WebSocket  

Used by the CLI `serve` WebSocket host.

| Call | Returns | Notes |
|------|---------|--------|
| `ws.send(client, msg)` | bool | Send text to one client |
| `ws.broadcast(msg)` | number | Broadcast; returns send count |

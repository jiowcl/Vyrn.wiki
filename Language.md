# Language  

## Keywords (Vyrn vs legacy)  

| Vyrn | Legacy (warn in `.vyrn`) | Role |
|------|--------------------------|------|
| `def` | `function`, `func` | Function definition |
| `let` | `local` | Local binding |
| `elif` | `elseif` | Else-if branch |
| `end` | `end` | Closes `if` / loops / `def` / `struct` / `match` |

**Unchanged from Lua-like core:** `if`, `then`, `else`, `while`, `for`, `do`, `repeat`, `until`, `return`, `and`, `or`, `not`, `true`, `false`, `nil`, `break`, `in`, `require`, `import` (module syntax), `struct`, `enum`, `const`, `match`, `continue`, `yield`.  

**Rejected:** `goto`, `::label::` (compile errors). `function` / `local` / `elseif` work but warn in Vyrn scripts.  

## Value types  

| Type | Literals / notes |
|------|------------------|
| `nil` | `nil` |
| `boolean` | `true`, `false` |
| `number` | Integers and IEEE doubles; hex `0xff`, float `0x1.8p1`; `//` floor div, `%` floored mod |
| `string` | `"..."` / `'...'`; UTF-8 **bytes**; `{expr}` interpolation in `"..."`; no NUL inside |
| `table` | `{ 1, 2, k = v }`; keys: number, string, **table (identity)** |
| `function` | `def` / closures; `type(f)` → `"function"` |

Runtime annotation names: `nil`, `boolean` / `bool`, `number`, `string`, `table`, `function` / `func`, plus `struct` / `enum` types. Checks apply only with `--strict` or header `strict`.  

## Operators (low to high, abbreviated)  

`or` → `and` → comparisons (`<` `<=` `>` `>=` `~=` `==`) → `|` → `~` → `&` → `<<` `>>` → `..` → `+` `-` → `*` `/` `//` `%` → unary (`not` `#` `-` `~`) → `^` (right-associative).

Compound: `+=`, `-=`, `*=`, `/=`, `//=`, `%=`, `..=`, `&=`, `|=`, `<<=`, `>>=` (no `^=`, no xor-assign).

## Control flow  

| Construct | Syntax sketch |
|-----------|----------------|
| Conditional | `if cond then ... elif cond then ... else ... end` |
| While | `while cond do ... end` |
| Repeat | `repeat ... until cond` (`cond` sees body locals) |
| Numeric for | `for i = start, limit [, step] do ... end` (Lua rules; negative step) |
| Generic for | `for v1 [, v2 ...] in explist do ... end` |
| Loop exit | `break`, `continue` (innermost `while` / `for` / `repeat`) |
| Pattern | `match expr` / arm `literal =>` / `else =>` / `end` (dialect ≥ 4) |

## Functions  

```vyrn
def name(a: number, b: string = "x") -> number, string
    return 1, b
end

let helper = def (n) return n * 2 end   -- local function (dialect ≥ 7+)
let local_fn = def ... end               -- let + def
```

- Varargs: `def f(...)` / `f(a, ...)`.
- Methods: `def T:m(self, x)`; call `obj:m(x)` (receiver first).
- Dotted defs: `def M.sub.f(...)`.
- Multi-return: last call in arg/return/`let` lists expands; elsewhere one value (`nil` if zero).

## Closures and upvalues  

- Inner `def` captures outer `let` bindings (shared cells; Lua semantics).
- Each loop iteration gets fresh locals; closures in the body capture that iteration (numeric/generic/`while`/`repeat`).
- **Gap:** generic `for` loop variable shared across closure creations (not Lua 5.4 per-iteration bind).
- Up to **255** upvalues per function.

## Coroutines and `yield`  

| Item | Usage |
|------|--------|
| Statement | `yield` / `yield a, b` inside a coroutine body (dialect with `OP_YIELD`) |
| API | `coroutine.create`, `resume`, `yield`, `wrap`, `status`, `running`, `isyieldable`, `close` |
| `wrap` | Calling wrapper returns only yielded/returned values (Lua 5.4); errors propagate |
| Expr yield | `coroutine.yield(...)` allowed inside expressions |
| Rule | No yield across `pcall`/`xpcall` inside a coroutine (`C-call boundary`) |

## Tables, struct, enum, modules  

| Feature | Sketch |
|---------|--------|
| Table | `t.k`, `t[k]`, `#t` (array length), metatables (`setmetatable`) |
| Struct | `struct Name` / fields / `end`; `Name { x = 1 }`; methods with `self` |
| Enum | `enum Name` … `end` (dialect ≥ 10–12) |
| Import | `import "mod"` / named imports (dialect ≥ 9+) |
| Const | `const x: type = v` (immutable) |
| Require | `require("name")` → `.vyrn` then `.lua`; `lib/` via `package.path` |

## Standard library (modules)  

| Module | Purpose |
|--------|---------|
| *(globals)* | `print`, `type`, `require`, `pcall`, `xpcall`, `error`, `assert`, `select`, `pairs`, `ipairs`, `next`, `tostring`, `tonumber`, `rawget`, `rawset`, `rawequal`, `setmetatable`, `getmetatable`, `collectgarbage` |
| `math` | Lua-like math |
| `string` | Lua patterns (`%d`, not regex); `format`, `split`, … |
| `utf8` | Character-length UTF-8 helpers |
| `table` | Core + `create2d`, `get2d`, `set2d`, `keys`, `values`, `copy`, … |
| `io` | `open`, `read`, `write`, stdio |
| `os` | `getenv`, `exit`, `date`, `time`, … |
| `path` | Paths, `join`, `basename`, … |
| `coroutine` | Coroutines |
| `json` | `encode` / `decode` |
| `http` | Client + `http.serve` (`--allow-listen`) |
| `crypto` | Digests, HMAC, base64, random bytes |
| `zlib` | compress / decompress / gzip |
| `process` | `process.run` (`--allow-process`) |
| `ws` | WebSocket / CLI `serve` helpers |

## Comments and strings  

- Line comment: `--` only (`//` is floor division).
- Strings: Lua 5.4 escapes; `\{` `\}` in interpolated `"..."`.
- `@doc("...")` / attributes: no `{` `}` inside doc strings.
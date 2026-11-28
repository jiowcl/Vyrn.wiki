# Welcome to the Vyrn wiki!  

- [Language](https://github.com/jiowcl/Vyrn/wiki/Language)
- [Type Hinting](https://github.com/jiowcl/Vyrn/wiki/Type-Hinting)
- [Cli](https://github.com/jiowcl/Vyrn/wiki/Cli)  
- [Closure](https://github.com/jiowcl/Vyrn/wiki/Closure)  
- [Struct](https://github.com/jiowcl/Vyrn/wiki/Struct)  
- [Dialect](https://github.com/jiowcl/Vyrn/wiki/Dialect)  
- [Built-in](https://github.com/jiowcl/Vyrn/wiki/Built%E2%80%90in)  
- [IDE](https://github.com/jiowcl/Vyrn/wiki/IDE)  

## Vyrn v1.6.41  

| Feature | Syntax / API | Notes |
|---------|--------------|-------|
| path size/mtime/copy | `path.size` / `mtime` / `copy` | File metadata + copy |
| file:read byte count | `f:read(n)` / `io.read(n)` | Lua-like; legacy `io.read(handle, mode)` kept |
| WS handshake hygiene | serve accept path | Id assigned on upgrade; probes skip `on_ws_close` |
| Metatables (1.6.138) | `setmetatable` / `getmetatable` | `__index` / `__newindex` / `__tostring` / arithmetic family |
| Metamethods (1.6.139) | `__eq` / `__lt` / `__le` / `__len` / `__call` / `__concat` / `__unm` | Lua 5.4 rules; string type metatable; `--strict` does not type them |
| `rawlen` / `__pairs` / `ipairs` `__index` / `__name` (1.6.140) | `rawlen`; `pairs()` `__pairs`; `ipairs` uses `__index`; `__name` in type errors | Lua 5.4; no `__ipairs`; `--strict` does not type them |

## Vyrn v1.6.40  

| Feature | Syntax / API | Notes |
|---------|--------------|-------|
| PureBasic target | 6.41 | Docs / CI / project alignment |
| Upvalue mutate | `++` / `+=` / `x = x ± N` | Unified `EmitNameNumericDelta`; no `INC_GLOBAL` shadow |
| WS surface | `send` string id / `send_binary` / HTTP www | Opcode-2 + max-clients refuse |
| WS examples + CI | chat / json / arena / embed arena | DEMO.md; CLI smokes; `embed-ws-arena-cli` |
| Native header | `include/vyrn.h` | File banner: ABI, string lifetime |

## Vyrn v1.6.39  

| Feature | Syntax / API | Notes |
|---------|--------------|-------|
| path | `path.chdir` | Change cwd |
| io | `file:seek` / `io.seek` | Byte seek set/cur/end |

## Vyrn v1.6.38  

| Feature | Syntax / API | Notes |
|---------|--------------|-------|
| raw* | `rawget` / `rawset` / `rawequal` | Direct table access; identity eq for tables/funcs |
| os.setenv | `os.setenv(name, value\|nil)` | CLI only; DLL/IDE reject like `os.exit` |

## Vyrn v1.6.37  

| Feature | Syntax / API | Notes |
|---------|--------------|-------|
| string | `replace` / `padleft` / `padright` | Plain replace with optional count; pad helpers |
| table / path | `table.assign` / `path.abspath` | Shallow merge into dst; absolute path |

## Vyrn v1.6.36  

| Feature | Syntax / API | Notes |
|---------|--------------|-------|
| Cooperative cancel | `vyrn_request_cancel` | ABI 5; IDE Stop; `VYRN_ERR_CANCELLED` |

## Vyrn v1.6.35  

| Feature | Syntax / API | Notes |
|---------|--------------|-------|
| math | `sign` / `lerp` / `remap` / `atan2` | Game-tick helpers; `atan2` ≡ two-arg `atan` |
| path | `mkdirs` / `rmdir` | Recursive parents / recursive remove |
| xpcall / GC | `xpcall`, `collectgarbage` | msgh on failure; `count` = approximate heap KB (1.6.79; includes closures and upvalue cells since 1.6.93) |

## Vyrn v1.6.34  

| Feature | Syntax / API | Notes |
|---------|--------------|-------|
| cooperative_io host | `Define Dim outs` | Fixes PB “Illegal operator for Define” |

## Vyrn v1.6.33  

| Feature | Syntax / API | Notes |
|---------|--------------|-------|
| Minigame isolation | embed host | Continue after `on_tick` script error |

## Vyrn v1.6.32  

| Feature | Syntax / API | Notes |
|---------|--------------|-------|
| Native build timeout | `build_native.ps1 -TimeoutSec` | Default 120s; kills hung pbcompiler |

## Vyrn v1.6.31  

| Feature | Syntax / API | Notes |
|---------|--------------|-------|
| create rebind types | `co = coroutine.create(g)` | Infer-stash `coroutine.thread` + worker FuncId |
| Embed error table | `VYRN_ERR_*` | Documented in Embed.md |
| typed_tour coroutines | examples/vyrn | yield / wrap / resume / rebind |

## Vyrn v1.6.30  

| Feature | Syntax / API | Notes |
|---------|--------------|-------|
| Console flush | Runtime / CLI | Avoids missing `[timing]` under redirected stdout |
| create to resume types | `coroutine.create` + typed `resume` | Stashes worker FuncId for `--strict` |
| Stdlib boundary | Builtins.md | Explicit out-of-scope: `debug.*`, `string.pack`, … |

## Vyrn v1.6.29  

| Feature | Syntax / API | Notes |
|---------|--------------|-------|
| table.insert mid | `insert(t,pos,v)` | Shifts array tail |
| math.random fix | `random(m,n)` | Inclusive `m..n` |
| math | `asin` / `acos` / `clamp` | Domain-checked inverse trig |
| path.cwd | `path.cwd()` | GetCurrentDirectory |
| Typed yield | `yield` under `--strict` | Matches `->` / `return` checks |
| SET_TABLE_LL_K_ADD | peephole | Sieve clear stride |
| vyrn_version | native API | Product string; ABI stays 3 |

## Vyrn v1.6.28

| Feature | Syntax / API | Notes |
|---------|--------------|-------|
| string | `byte` range multi-ret | Cap `#Vyrn_MaxReturnTypes`; OOB to nil |
| table | `clear` | Keeps table alive |
| os | `exit([code])` | CLI process exit; unsafe in embeds |
| io.lines | eager table | Documented (not Lua iterator); strip `\r` |
| Strict wrap returns | `return w()` | Inner FuncId stashed on wrap binding |
| EQ peepholes | `EQ_JMP_FALSE` / `GET_TABLE_LL_EQ_K_JMP` | Sieve-style `t[k] == const` |

## Vyrn v1.6.27  

| Feature | Syntax / API | Notes |
|---------|--------------|-------|
| string | `contains` / `match` / `gmatch` / find+gsub multi-ret | Lua 5.4 patterns since 1.6.75 (`find` with `plain=true` stays literal); `gmatch` is a Lua iterator since 1.6.77 (was an eager array) |
| math | `modf` / `atan`[,`atan2`] | Multi-ret `modf` |
| table | `slice` / `move` | Lua-like array helpers |
| Strict typed tour | `examples/vyrn/typed_tour*.vyrn` | `-- vyrn: 12 strict` |

## Vyrn v1.6.26  

| Feature | Syntax / API | Notes |
|---------|--------------|-------|
| CLI `bin/` | `bin/LuaLiteVM_build.exe` | `run_tests` / `run_bench` output |
| `tonumber` | `tonumber(v [, base])` | Lua 5.4 numerals (decimal, exponent, hex, hex float; 1.6.113) or an integer in base 2..36 |
| math | `max`/`min` n-arg; `log`/`exp`/`log10`; `math.huge` | Complements existing `math.pi` |
| path | `isdir` / `isfile` / `ext` / `mkdir` | Windows helpers |
| table | `keys` / `values` / `copy` | Shallow copy for number/string keys |

## Vyrn v1.6.13  

| Feature | Syntax / API | Notes |
|---------|--------------|-------|
| StructMeta cache | table meta | `tid→smid` cache; refresh on `_typename` set / clear. Since 1.6.109 (PB VM + libvyrnrt): the first struct binding fixes the slot layout; a later `_typename` change keeps it, so `t["field"]` / `pairs` / `table.fields` still read the original fields; a plain name never locks a layout. Static typed access through another struct type stays slot-based. Since 1.6.110 a strict-mode type check (`CHECK_TYPE` on typed params, typed `let` and returns) for struct `B` rejects a table whose locked layout is another struct whose fields do not start with `B`'s fields in order: `expected B, got B with struct A layout` (PB VM + libvyrnrt). A layout that starts with `B`'s fields (prefix) passes. Non-strict annotations are not checked at runtime, so non-strict code keeps the slot-based limit |
| GC mark by metaIdx | GC | alive/marked arrays; no list scan per `MarkTable` |
| Faster call/return stack | VM | in-place RETURN/YIELD; move returns onto call slot; PlaceReturnsAt for builtins |
| Flat user CALL dispatch | VM | Ordinary script `OP_CALL*` continue in the same `RunFunc` loop (no nested host call); `pcall` / host invoke still nest |
| `OP_CALL_KNOWN` | VM / compiler | Known non-closure `def`/`let` callee: skip callee load; insn `b` = funcId |
| `OP_LE_LOCAL_K_JMP` | VM / peephole | `local[a&255] <= const[(a>>8)&255]`; else jump to `b` |
| `OP_LE_LOCAL_I_JMP` | VM / peephole | same with u8 immediate in `a` mid-byte |
| `OP_LOAD_LOCAL_SUB_K` | VM / peephole | push `local[a] - const[b]` |
| `OP_LOAD_LOCAL_SUB_I` | VM / peephole | push `local[a] - b` (u8 imm) |
| `OP_RETURN_LOCAL` | VM / peephole | return `local[a]` (fused load+return) |
| `OP_CALL_KNOWN_1` | VM / peephole | `CALL_KNOWN` with argc=1; `a`=funcId |
| `OP_CALL2_ADD_KNOWN` | VM / peephole | `f(local-imm1)+f(local-imm2)`; `a`=funcId, `b` packs lid/imm1/imm2 |
| `OP_CALL2_ADD_RET` | VM / peephole | same as `CALL2_ADD_KNOWN`, then return 1 from the current frame |
| `fastBaseImm` | Compiler / VM | Prologue `LE_LOCAL_I_JMP`+`RETURN_LOCAL` → call sites skip frame when arg ≤ imm |
| `OP_LE_JMP_FALSE` / `OP_LT_JMP_FALSE` | VM / peephole | pop2 + compare; jump to `a` if false (`b=1` swaps for GE/GT) |
| Stack Drop / PushNumber | VM | POP/jumps avoid CopyValue; LEN/PUSH_*/LOAD_* write stack directly |
| LOAD_LOCAL number fast-path | VM | number locals/globals/enclosing via `PushNumber` |
| get2d/set2d RB emit | Compiler | bare-ident + row-base → no POP/SWAP reshape. Since 1.6.110 the only row-base source is the guarded loop hoist (`ROWBASE` bit); a user-written `let rb = (r-1)*cols` is never reused as a row base, so `get2d(t, r, c, cols)` always checks `cols` |
| Power-of-2 table hash | `HashStringKey` / probe | `& (cap-1)` when capacity is 2ⁿ; number keys skip string `KeyEquals` |
| Dense / string GET_TABLE | VM | peek-stack dense number path; separate string-key branch |
| SET_TABLE / SET_STRUCT_FIELD peek | VM | leave table on stack; dense number → `TableSetDense` |
| GET2D_RB dense number | VM | peek + `TryGetDenseNumber` (no triple Pop) |
| Skip get2d/set2d method load | Compiler | inline path does not emit `table.get2d` GET_TABLE |
| `OP_GET2D_RB_LLL` / `SET2D_RB_LLLL` | peephole | locals-packed 2D get/set (no LOAD×3/4) |
| `OP_GET_TABLE_LL` / `SET_TABLE_LL_K` | peephole | `t[k]` / `t[k]=const` from local lids |
| `OP_ACCUM_MUL_GET2D_LLL` | peephole | `sum += get2d_lll * get2d_lll` |
| `OP_STORE_MUL_LOCAL_SUB_I` | peephole | `local[dst]=(local[sub]-imm)*local[mul]`. a bit 24 (`ROWBASE`, 1.6.109, compiler-only 2D row-base hoist): `dst = -1` when `local[mul] < 1`, so the `*_RB` op raises the get2d/set2d argument error; older runtimes ignore the bit (recompile `.vyrnc`) |
| `OP_LE_LOCAL_LOCAL_JMP` / `INC_LOCAL_JMP` | peephole | counted-loop compare / inc+back-edge |
| `OP_ADD_LOCAL_LOCAL_STORE` | peephole | `local[dst]+=local[src]` |
| Nil-stub call elision | Compiler | empty `return` funcs skip args; `PUSH_NIL`+`POP` deleted |
| CALL_KNOWN fallback insert | Compiler | if upvalues appear during args, insert callee LOAD before args |
| CALL_KNOWN nested defer | Compiler | `f(g())` stacks deferred callee loads so both sites can emit `CALL_KNOWN` |
| Dense number CopyValue skip | Value | `TableSetDense` / `TableTryGetDense` avoid string field assign |
| Open-address hash probe | Value | first empty slot ends probe (no tombstones) |
| GC clear marks | GC | scan `TableAlive[]` instead of `ForEach` tables list |
| In-place CONCAT | `OP_CONCAT` | `string..string` / `string..number` / `number..string` without generic BinaryOp |

## Vyrn v1.6.12  

| Feature | Syntax / API | Notes |
|---------|--------------|-------|
| Native DLL C ABI 3 | `include/vyrn.h` / `Vyrn.dll` | error codes, `vyrn_copy_string`, coroutine host APIs |
| C++ full demo | `examples/native/cpp/demo.cpp` | multi / table / logger / coroutine / error codes |

## Vyrn v1.6.11  

| Feature | Syntax / API | Notes |
|---------|--------------|-------|
| Native DLL C ABI 2 | `include/vyrn.h` / `Vyrn.dll` | multi-ret, globals, table get/set, limits, print logger |
| Embed host ID range | `-200..-263` | Excluded from `Builtin_IdToSlot` so host callbacks dispatch correctly |

## Vyrn v1.6.10  

| Feature | Syntax / API | Notes |
|---------|--------------|-------|
| `table.fields(t)` | `table.fields(p)` | Struct → ordered names; plain table → non-`_` string keys; ID `-270` |
| Table hash overflow band | bootstrap libs | Overflow starts past inline metas; no stale get from empty probe slots |
| Bench limits | `bench_limits.txt` | Caps for `bench_struct_field`, `bench_multret_wrap`, tighter `benchmark.vyrn` |
| `--dump` dense slots | `; dense N name` | 1-based dense index for `GET/SET_STRUCT_FIELD` |
| Strict dynamic bracket | `p[k]=v` under `--strict` | Non-literal / unknown key → hard error; literal known fields still type-check |
| `_typename` | StructMeta | Runtime identity for `pairs` / type checks; omitted from `table.fields` |

## Vyrn v1.6.9  

| Feature | Syntax / API | Notes |
|---------|--------------|-------|
| `ipairs` skips struct fields | `ipairs(p)` | Starts after field count; pure structs yield nothing; use `pairs` for names |
| Strict bracket field assign | `p["x"] = v` under `--strict` | Same field-type check as `p.x = v` when key is a string literal |
| Dense-only edge tests | `struct_dense_compat`, REPL chunks | Dynamic keys, pairs meta, ipairs extra slot |
| Struct field bench | `bench_struct_field.vyrn` | Hot `.field` / dense literal path |

## Vyrn v1.6.8  

| Feature | Syntax / API | Notes |
|---------|--------------|-------|
| Struct dense-only SET | `OP_SET_STRUCT_FIELD` | No string dual-write; `.field` still dense get |
| Struct `t["x"]` / `pairs` | StructMeta + TableGet/NextPair | Named keys via `_typename`; compile-known `t["field"]` → struct field ops |
| Dense-only follow-ups | method / REPL / wrap | `self` typed; methods after fields; REPL keeps struct meta; user `wrap` ≠ builtin |
| Leaf user-call setup | VM | Skip pack/param copy when non-vararg and args complete |
| Numeric opcode fast path | VM | In-place number arith; insn map base cache |

## Vyrn v1.6.7  

| Feature | Syntax / API | Notes |
|---------|--------------|-------|
| Varargs | `def f(a, ...)`, `...`, `select("#", ...)` | Extras packed into `__va`; `OP_UNPACK_LOCAL` expands |
| Strict no-meta upvalue | statement / `return w()` under strict | Hard error; call-arg sites still warn + conservative VAR |
| Runtime type checks | `OP_CHECK_TYPE` / `OP_CHECK_RET` | Emitted only under `--strict` / `vyrn: N strict` (non-strict annotations are unchecked at runtime) |
| `table.pack` / `next` | `table.pack(...)`, `next(t [, k])` | Pack sets `n`; `next` is VAR multi-ret |
| WS client timeouts | test runner TcpClient | 5s connect/read |

## Vyrn v1.6.6  

| Feature | Syntax / API | Notes |
|---------|--------------|-------|
| Call-before-bind wrap expand | `print(w())` before `w = coroutine.wrap(f)` | No-meta upvalue calls use conservative VAR (`_varret_unknown`) + `[warn]`; outer call gets `CALL_MULTRET` |
| Indirect no-meta hygiene | `(w)()`, `w{}` | Flag cleared on `.` / `[]`; paren/brace call sites warn like IDENT |
| File-start LineBound | first stmt `print(...)` | Regression for `TokPos=0` / `CurLine` |
| `select` / `unpack` | `select(n, a, b, ...)`, `select("#", ...)`, `table.unpack` / `unpack` | Explicit-arg `select` (no `...` varargs yet); VAR arity |
| Strict wrap/upvalue matrix | `strict_wrap_upvalue_matrix` | Early / late / before-bind / paren / late FuncId |

## Vyrn v1.6.5  

| Feature | Syntax / API | Notes |
|---------|--------------|-------|
| Non-callable call error | `x()` when `x` is not a function | Runtime `attempt to call a <type> value` (tables included) |
| Statement-bound postfix calls | `f(x)` or `(cb)(p)` then newline `(...)` | Expression statements (IDENT-led and paren-led) do not glue a next-line `(...)` / `{...}` onto the previous result |
| Upvalue call without meta warn | `w()` when upvalue lacks callable/FuncId meta | Compile-time `[warn]`; as of 1.6.6 call-arg sites also expand via conservative VAR |
| Non-tail return truncation | `return f(), g` / `yield f(), g` | Mid multi-return expressions keep only the first result |
| Late upvalue FuncId/struct | `cb = accept` then nested `cb(p)` under `--strict` | Store refreshes FuncId / file / struct metadata for later call sites |
| Strict multi-return bytecode | `CALL_MULTRET` / `TRUNC_LAST_CALL` | Nested builtin calls compile explicit stack behavior; `OP_CALL` no longer scans for a misplaced function |

## Vyrn v1.6.3  

| Feature | Syntax / API | Notes |
|---------|--------------|-------|
| Builtin multi-return args | `print(coroutine.resume(co))` | `returnArity` on builtins; variable builtins use `OP_CALL_MULTRET` |
| WS + coroutine | `on_ws_message` + `coroutine.resume` | Staged handler |

## Vyrn v1.6.2  

| Feature | Syntax / API | Notes |
|---------|--------------|-------|
| Multi-return as call arg | `print(f())`, `g(a(), b)` | Last arg expands all returns; earlier multi-return args keep first value only |
| Coroutine close | `coroutine.close(co)` | Suspended → dead; running → `false, err`; dead → `true` |

## Vyrn v1.6.1  

| Feature | Syntax | Notes |
|---------|--------|-------|
| Coroutine wrap | `coroutine.wrap(f)` | Returns a function that resumes the coroutine; same `true, ...` / `false, err` convention as `resume` |
| Running coroutine | `coroutine.running()` | Returns the active coroutine table, or `nil` on the main thread |
| Yieldable check | `coroutine.isyieldable()` | `true` while executing inside a coroutine |
| Error propagation | `coroutine.resume` / wrap call | On error: `false, message`, coroutine status `dead` |

## Vyrn v1.6.0  

| Feature | Syntax | Notes |
|---------|--------|-------|
| Coroutines | `coroutine.create(f)`, `coroutine.resume(co, ...)`, `coroutine.yield(...)`, `coroutine.status(co)` | Table-backed snapshots; main thread save/restore |
| Yield statement | `yield expr` | Opcode `OP_YIELD` (#56); `yield` outside coroutine is a runtime error |

## Vyrn v1.5.12  

| Feature | Syntax | Notes |
|---------|--------|-------|
| Global tuple call fast path | REPL `let a, b = f()` | `CALL_SET_MULTI_GLOBAL` |
| Augment peephole | `i += C`, `i = i + C` | constant `C` ≠ 1 |
| Build mtime skip | `ins = {...}` in target | skip when outs newer than ins + dep outs |

## Vyrn v1.5.11  

| Feature | Syntax | Notes |
|---------|--------|-------|
| Tuple call fast path | `let a, b = f()` | `CALL_SET_MULTI` when callee return arity matches binding count (single RHS expr) |
| Observed return arity | `return a, b` | Inferred arity for unannotated `def` used by the fast path |

## Vyrn v1.5.10  

| Feature | Syntax | Notes |
|---------|--------|-------|
| Opcode histogram | `--opcode-hist` / header `opcode-hist` | Top-20 opcode counts after run; diagnostic only |
| Increment peephole | `i = i + 1`, `i += 1`, `i -= 1`, `i -= 1` | `INC_LOCAL` / `DEC_LOCAL` (or global) instead of load/add/store |

## Vyrn v1.5.9  

| Feature | Syntax | Notes |
|---------|--------|-------|
| `vyrn build` | `build [target] [-f build.vyrn] [--force]` | Evaluates `global build` table; runs `cmd` per target; `[skip]` when `outs` are up to date |
| `vyrn bundle` | `bundle <entry.vyrn> [-o out.vyrn]` | Inlines `require` / `import` graph into one script |
| `--tree-shake` | bundle flag | Prunes unused `def` exports per named import graph |
| `--source-map` | bundle flag | Writes `<out>.map` JSON (version 1; stub mappings) |
| `vyrn serve` | `serve <script.vyrn> [--port N] [--duration SEC]` | WebSocket server on `127.0.0.1`; script defines optional handlers |
| `on_ws_connect` / `on_ws_message` / `on_ws_close` | global `def` | Message handler return value is sent as text reply; `on_ws_connect` returning `false` responds with HTTP 403 (no upgrade) |
| `on_tick(dt)` | global `def` | ~100ms poll callback; `dt` in seconds |
| `ws.send` / `ws.broadcast` | builtins | Push text to one or all connected clients |

## Vyrn v1.5.1  

| Project | Description |
|------|------|
| Strict struct returns | `return` under `--strict` checks `-> Vec2` at compile time; `return callee()` compares struct return metadata |

## Vyrn v1.5.0  

| Project | Description |
|------|------|
| `OP_CHECK_RET` struct names | Return type `-> Vec2` uses struct id encoding; errors show struct names |
| Plain table vs struct | Struct parameters/returns require `_typename`; anonymous tables fail at runtime |
| Struct field read strict | `v.x` updates compile-time infer from struct metadata (`let n: number = v.x`) |
| Eval `--strict` header | `RunEval` / `--eval-file` parses script header flags including `strict` |

## Vyrn v1.4.9  

| Project | Description |
|------|------|
| Runtime struct type names | `OP_CHECK_TYPE` reports struct names (e.g. `expected Vec2, got number`); struct instances store `_typename` |
| Runtime struct identity | When `_typename` is present, parameter checks compare struct names (e.g. `Vec2` vs `Point`) |

## Vyrn v1.4.8  

| Project | Description |
|------|------|
| Strict struct error names | Mismatches show struct names (e.g. `expected Vec2, got number`) for parameters and `let name: Struct` bindings |

## Vyrn v1.4.4 – v1.4.7  

| Project | Description |
|------|------|
| Struct infer in paren calls | `(cb)(p)` and `(cb)(Vec2{…})` pass strict checks; `CompileTable` pushes struct id when `ActiveStructLiteralFuncId` is set |
| Multiline call style | `cb` on one line and `(args)` on the next compile as one call (except `let` initializers; see `LineBoundPostfix`) |
| `LineBoundPostfix` | Only on `let` rhs: blocks postfix `()`/`{}` from attaching across lines (fixes `let cb = twice` + `(cb)(3)` misparsed as `twice(cb)`) |
| Ident call strict | Expression statements `foo(arg)` route through `CompileCall` for compile-time arg checks |
| Paren callee strict | Compile-time checks for dynamic/upvalue `(cb)(arg)` |
| Upvalue func metadata | `FuncIdForBinding`, `EnclosingFuncIds` chain; `ResolveCalleeFuncId` for non-ident callees |

## Vyrn 1.4.0

| Project | Description |
|------|------|
| `--strict` inference | Region variable type, arithmetic/comparison/concatenation operations compile-time inference |
| `file` type alias | `let f: file = io.open(...)` (equivalent to `table`) |
| `io.open` return value | File object table (`_handle` + `:read` etc. methods) |

## Vyrn 1.3.2

| Project | Description |
|------|------|
| GC Root Set | Marks active frame locals, open upvalue slots, and closed upvalue tables |
| `--strict` / Header `strict` | Compile-time type checking for literals `let`/`const`, parameter presets, and `return` |

## Vyrn 1.3.1

| Project | Description |

|------|------|
| Dynamic VM stack | Initial 4096 slots, ReDim (+1024) if insufficient |
| Dynamic globals | Compiler/VM global table initial 512, grows by +128 as needed |
| Dynamic locals | Per-function locale variable table initial 256, grows by +64 as needed |

## Vyrn 1.2.0

| Project | Description |
|------|------|
| `[doc: "..."]` | Pre-class attributes of `def` / `struct`; `--dump` display |
| `import * as M` | Namespace import (dialect ≥ 11) |
| `import { a as b }` | Import alias |
| Struct type alias | `def f(p: Vec2)` Runtime check table (dialect ≥ 11) |
| Eval | `repl_import_named`, `repl_import_star` |

## Vyrn 1.1.2

| Project | Description |
|------|------|
| Named import | `import { a, b } from "path"` (dialect ≥ 10) |

## Vyrn 1.1.1

| Project | Description |
|------|------|
| Struct Field Error | Message contains `field 'name'` |
| Optional Field | `y: number = 0` (dialect ≥ 10) |
| Struct Method | `def length(self)` + `v:length()` (dialect ≥ 10) |
| `enum` | Table constant with name → 0,1,2… (dialect ≥ 10) |

## Vyrn 1.1.0

| Project | Description |
|------|------|
| `--` Annotation | Correction: When the previous line ends with a variable, the `--` in the next line will no longer be misinterpreted as a minus sign. |
| Multidimensional Table | Multi-level index assignment such as `matrix[i][j] = v` |
| `global` | Supports errors like `global a, b`; `global C0global C9` will result in a compile error. |
| Metadata Annotations | v1.2 `[doc]`, v1.3 `@doc` / `[deprecated]` / field doc (see VyrnSpec) |

## Vyrn 1.0.1

| Project | Description |
|------|------|
| Eval Test | `repl_struct`, `repl_import`, `repl_tuple_let` |

## Vyrn 1.0.0  

| Features | Description |
|------|------|
| `struct` | Field type + constructor; `Vec2 { x = 1, y = 2 }` |
| `import` | `import m from "lib.mod"` sugar; script binding is local |
| `f { ... }` | Lua-style table literal calling |

## Vyrn 0.9.9  
| Function | Description |
|------|------|
| Tuple let | `let (a, b): (number, string) = pair()` |
| `parameter #N` | Parameter type error message |

## Vyrn 0.9.8  

| Functionality | Description |
|------|------|
| Tuple Return Type | `def f() -> (number, number)` — bracket sugar, equivalent to `-> number, number` |
| `binding #N` Error | Indicates the binding number when destructuring assignment type mismatch |
| `function()` of `.vyrn` | dialect < 8 still works. `function()` anonymous; `def()` anonymous still requires dialect ≥ 8 |

## Vyrn 0.9.7  

| Functionality | Description |
|------|------|
| Destructuring Assignment Type | `let a: number, b: number = pair()` — Runtime check of left-hand side item by item |
| `table.find_index` | Alias ​​of `table.index_of` |

## Vyrn 0.9.6  

| Functionality | Description |
|------|------|
| Multiple Return Types | `def f() -> number, number`; Runtime check on `return` item by item |
| `table.index_of(t, v)` | Linear search of array segments, returns a 1-based index or `nil` |
| `string.split(s, d, limit)` | Optional third parameter limits the number of segments (remaining segments are merged into the last segment) |

### Vyrn 0.9.5  

| Features | Description |
|------|------|
| Multi-level upvalue | Nested `def` can retrieve outer/outer `let` (`encFrame` resolves correctly) |
| `table.reduce(t, init, f)` | Accumulator folding: `f(acc, k, v)` |
| `table.find(t, f)` | Returns the first matching `k, v`, otherwise `nil` |
| Eval `while` | `--eval-file` supports `while … do … end` multi-line blocks |

### Vyrn 0.9.4  

| Features | Description |
|------|------|
| Shared Closure Upvalue | Multiple closures can share storage cells when retrieving the same outer `let` (`on_tick` / `on_report` can read and write the same state) |
| Column Assignment Upvalue | `t.x = …` can correctly update the outer table within the closure |
| `table.map` / `table.filter` | Higher-order iteration: `map` returns a new array, `filter` returns the filtered table |
| Eval `for` / `while` | Fixed `ReplSourceComplete`, `--eval-file` can now use `for … do … end` |

### Vyrn 0.9.3  

| Function | Description |
|------|------|
| `table.foreach(t, f)` | Calls `f(k, v)` for each key-value pair; if `f` returns a non-`nil`, it stops and returns the value. |
| `table.sort` Stability | Bubble sort implementation; equal elements maintain their original relative order. |

### Vyrn 0.9.2  

| Function | Description |
|------|------|
| `math.randomseed(n)` | Resets the PRNG (aligns with PureBasic `RandomSeed`) |
| `ipairs(t)` / `pairs(t)` | Can be used as a first-class function; returns `iter, state, var` (manual iteration) |

### Vyrn 0.9.1  

| Functionality | Description |
|------|------|
| `local function f()` recursion + upvalue | Self-referenced prologue and `OP_CLOSURE` integration |
| `assert(v [, msg])` | Throws an error on failure (can be caught by `pcall`); returns `v` on success |

### Vyrn 0.9 (Embedded / Error Handling)  

| Functionality | Description |
|------|------|
| `pcall(f, ...)` | Protected call; returns `true, result` on success, `false, message` on failure |
| `error(msg)` | Throws an error (can be caught by `pcall`) |

### Vyrn 0.8 Syntax  

| Syntax | Description |
|------|------|
| `def(x) ... end` | Anonymous function expression (requires `-- vyrn: 8`) |
| `function(x) ... end` | Anonymous function (`.lua` or `-- vyrn: 8`) |
| `table.sort(t, cmp)` | Custom comparison function (`def(a,b)` is available for dialects ≥ 8) |

### Vyrn 0.7 Syntax  

| Syntax | Explanation |
|------|------|
| Nested `def` / `local func` | Inner function is readable and writable, outer `let` / `local` (closure upvalue) |

### Vyrn 0.6 Syntax

| Syntax | Description |
|------|------|
| REPL `...>` Continuation | Multi-line `match` / `def` / Block input |
| `def f(x, y = outer + 1)` | Expression default parameters (evaluated on each call) |

### Vyrn 0.5 Syntax

| Syntax | Description |
|------|------|
| `def f(x, y = 10)` | Preset arguments (literal or expression; requires `-- vyrn: 5`) |

### Vyrn 0.4 Syntax  

| Syntax | Description |
|------|------|
| `"Hello, {name}!"` | Double-quoted string interpolation (requires `-- vyrn: 4`; `\{` `\}` escape) |
| `match x` / `pat => stmt` / `else =>` / `end` | Literal pattern matching (desugar is if/elif) |

### Vyrn 0.3 Syntax  

| Syntax | Description |
|------|------|
| `continue` | Jump to the next loop (`while` / `for` / `repeat`) |
| `const x: number = 1` | A region constant that cannot be reassigned (compile-time check) |

REPL / `-e` supports typed `let` (runtime type checking) and global `const` (cannot be reassigned). `--eval-file` executes a multi-line eval from a file.

### Vyrn 0.2 Syntax  

| Syntax | Explanation |
|------|------|
| `let x: number = 1` | Locale variable type annotation (runtime check during assignment) |
| `let a: number, b: string = 1, "x"` | Multivariable + type annotation |

### Vyrn 0.1.1 New Features  

| Features | Examples | Descriptions |
| ------ | ------ | ------ |
| `#` Length | `#"hi"`、`#{1,2,3}` | -- |
| `table.sort` | `table.sort(nums)` | In-place sorting; **stable** (equal elements are not transposed) |
| `table.foreach` | `table.foreach(t, f)` | Iterates through key-value pairs; `f` returns a non-`nil` value, ending early |
| `table.map` | `table.map(t, f)` | Returns a new array (each `f(k,v)` result) |
| `table.filter` | `table.filter(t, f)` | Returns a new table after filtering |
| `table.reduce` | `table.reduce(t, init, f)` | Folds `f(acc, k, v)` | | `table.find` | `table.find(t, f)` | Returns the first matching key-value pair |
| `table.index_of` | `table.index_of(t, v)` | Searches for values ​​in an array segment, returning the index |
| Multiple return values ​​| `return a, b`, `let x, y = f()` | -- |

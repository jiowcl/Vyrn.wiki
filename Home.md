# Welcome to the Vyrn wiki!  

- [Cli](https://github.com/jiowcl/Vyrn/wiki/Cli)  
- [String](https://github.com/jiowcl/Vyrn/wiki/String)  
- [Table](https://github.com/jiowcl/Vyrn/wiki/Table)  
- [Closure](https://github.com/jiowcl/Vyrn/wiki/Closure)  
- [Struct](https://github.com/jiowcl/Vyrn/wiki/Struct)  

## Language  

| Category | Support |
|------|------|
| Conditional | `if` / `elseif` / `else` / `end` |
| Logic | `and`, `or`, `not` |
| Comparison | `==`, `~=`, `<`, `<=`, `>`, `>=` |
| Operation | `+`, `-`, `*`, `/`, `..`, `++`, `--` |
| Loop | `while`, `for i = a, b do`, `for v in list do`, `for i, v in ipairs(t) do`, `repeat` … `until` |
| Type | `number`, `string`, `table`, `boolean`, `nil`, `func` |
| Variable | `local`, `global` |
| Function | `func|def` `name(args)`, `local func|def` |
Built-in | `print`, `math.*`, `string.*`, `require` |
OOP | `obj:method()` (with `self` as the first argument) |
GC | Mark-and-sweep (can be triggered from the VM) |
Execution | Reads and executes `*.vyrn` or `*.lua` scripts |
Testing | `scripts/run_tests.ps1` (core manifest + `-All`) |
Errors | `file:line number:message` format |
Standard Library | `print`, `readline`, `math.*`, `string.*`, `table.*`, `io.*`, `require` |
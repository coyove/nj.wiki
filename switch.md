```
switch expr {
  case expr1: ... // expr == expr1
  case expr2: ... // expr == expr2
  case else: ...  // default branch
}
```

1. `break` and `continue` shall not be used inside switch.
2. `expr` is evaluated only once: before entering the switch.
3. `expr1`, `expr2`, etc. will be evaluated sequentially, if `expr == expr1`, then `expr2` will not be touched. 
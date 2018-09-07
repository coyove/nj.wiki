### while
```
while expr {
  ...
}
```

Everything you would expect in other languages.

### for
```
for var = start, end { 
  ...
}
```

Evaluate `var` from `start` included to `end` excluded.

### for-step
```
for var = start, step, end {
  ...
}
```

Evaluate `var` from `start` to `end` with `step`, `end` is *included*.

### foreach
```
for k, v = { 1, 2, 3 } {
  ...
}
```

1. Iterate over a map, an array, or the combination of them.
2. `k` is the key for map, index for array.
3. `v` is the value
4. str can be treated as array.

### advanced-while
```
while expr, cexpr {
  ...
  continue
  ...
}
```

`cexpr` will be evaluated every time `continue` is called inside while.

### switch
```
switch expr {
  case expr1: ... // expr == expr1
  case expr2: ... // expr == expr2
  case else: ...  // default branch
}
```

1. Switch statement is transparent to `break` and `continue` because it's just a syntax sugar of if-else.
2. `expr` is evaluated only once before entering the switch, then its value will be compared with every case.
3. `expr1`, `expr2` ... will be evaluated sequentially. If `expr == expr1`, then `expr2` will not be touched.

### assert
```
assert 0
assert 0 "failed message"
```

### fun
```
fun foo(a, b) {
  ...
}
```
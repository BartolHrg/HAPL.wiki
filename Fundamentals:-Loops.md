# Loop

Endless loop (it can end by other means)  
```
loop {
    ...
}
```
You can add a name
```
loop .name {
    ...
}
```

# For

Iterates over iterable
```
for .el: .Type in .list {
    ...
}
```
the name is derived from variable  

## ranges
`start -> stop by step`  
`->`  for exclusive upper bound  
`->>` for inclusive upper bound (I remember it like this: this one has one more ">" and iterates one more number)  
optional `by` for increment (or decrement)  
```
for .i in 0 -> .n {
    ...
}
```

# General

This applies to both `loop` and `for`  

***

optional `before` block that is executed once  
```
before {
    ...
} loop {
    ...
}
```

***

you can control flow with these keywords  
* `skip;` to go to the next iteration (like `continue` in other languages)  
* `break;` to irregularly exit the loop  
* `stop;` to regularly exit the loop  

To use them on some named loop: `skip .name;`  
If you have multiple variables in `for` like `for (.x, .y) in .points` use `skip (.x, .y);`  

***

0 or more checkpoints  
* `while cond do` regularly exit the loop  
* `stop if cond else` same as `while`  
* `break if cond else` irregularly exit the loop  
* `skip if cond else` to go to the next iteration

used like  
```
loop {
    ...
} while cond do {
    ...
}
```
the block is optional if empty
```
loop while cond do {
    ...
}
```
put `;` and don't use `do` or `else` if the last block is not present
```
loop {
    ...
} while cond;
```

***

optional `didn't break` block  
YES, it _is_ written with an apostrophe  
Comes and is executed once before `after block`  
```
loop {
    ...
} didn't break {
    ...
}
```

***

optional `after` block  
executed once after the loop  
```
loop {
    ...
} after {
    ...
}
```

***

all these blocks share the same scope  
so the variable declared in `before` is still visible all the way to the `after`  
the exception is the `didn't break` block since variables declared in it may or may not exist (depending if the loop exited regularly or not)

# Expression
if some block is a "statement with value", the loop becomes a generator expression and is not looped immediately  
```
.inverses := [for .i in .numbres skip if .i == 0 else => 1/.i];
.inverses := [for .i in .numbres { if i == 0 { skip; } } => 1/.i];
```
though here it is executed immediately because it is used for creating the list

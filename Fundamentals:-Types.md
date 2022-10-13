# Normal

by default, types are pointers/references  
so `.Int` is a pointer to an integer value  

# Pointers

pointer to `.T` is `.{.T}`  
`.T` is pointing to `.[.T]`  

```
var .n: .Int = 4;
var .p: .{.Int} := .{.n};
.[.p] := 5; \\ reassign .n
```

# Arrays

## Constant Size

Can be created on stack  
`.T * 10`  

## Resizable

`.T[]`  

# Tuple

`(.1stT, .2ndT)`  

# Map

`{.K: .V}`

# Function

`(.1stArg, .2ndArg) -> .R`

# Union

`.A | .B`

# structures

`{ .a:=.A, .b:=.B }`

# Constants

`.T const`

# Nullable

`.T?`

# Generics

`.A<.T>`

# Aliasing

```
type .A := .B;
type .IntP := .{.Int};
\\ generic
type .StrMap<.T> := .Map<.String, .T>; \\ or {.String: .T}
```
# If Else

Start with `if`  
You can have `else if`s  
You can have `else`
```
if        cond1 then {
    statements;
} else if cond2 then {
    statements;
} else if cond3 then {
    statements;
} else {
    statements;
}
```

## Expression
if can be an expression  
```
.result := 
    if      .x < 10  then "small"
    else if .x < 100 then "medium"
    else                  "large"
;
```
You can also use "statements with values" discussed in earlier chapter
```
.result := 
    if      .x < 10  then { computation; } => "small"
    else if .x < 100 then { computation; } => "medium"
    else                  { computation; } => "large"
;
```
Though, try to avoid it  
because it makes code more complicated.  
One case where you could be tempted to use it is nesting conditionals  
In that case, I recommend this:
```
.result :=
    if cond then ( \\ parens are optional
        if cond1 then a
        else          b
    )
    else ( \\ parens are optional
        if cond2 then c
        else          d
    )
;
```

# Switch

```
switch .x {
    case .a \\ will fallthrough
    case .b {
        statements;
        \\ doesn't fallthrough
    }
    case .c {
        statements;
        fallthrough; \\ can explicitly fallthrough
    }
    default {
        ...
    }
}
```
If `default` is not present, do nothing.

## Expressions
you can use `case .a => expression` or "statement with value" `case .a { ... } => value`  
If `default` is not present, throws an exception.  

# Goto
Use with caution  
especially be careful about (un)initialized variables  
```
label .lab1;
goto .lab1;
```


***


Additional functionality (like pattern matching) could be added later
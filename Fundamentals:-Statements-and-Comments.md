# Statements

```
{
    A;
    B;
}
```

## Statements with values

```
var .y: .Int := {
    A;
    var .x: .Int := 4;
    B;
} => .x;
```
result has access to the statement scope

# Comments
same as in C language, but **backslash** (\\) is used instead of slash (/)
## Single-Line Comments
```
\\ comment
```
## Multi.Line Comments
```
\*
    comment
\* they cannot be nested
*\
```
Since they cannot be nested, this is syntax error
```
\*
  \*
  *\ this one is paired with the 1st one
*\ <- ERROR: this one doesn't have a pair
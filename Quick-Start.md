# Comments
```
\* until first (not nestable) *\ 
\\ single line
\\
  multiline
  spaning while indented
  ([NmTx](https://github.com/BartolHrg/XNmTx/wiki/NmTx))
\! documentation !\
\? documentation
\?
  documentation
  multiline
```
# Variables
```
def .name: type := value;
def .a, .b: type := val1, val2;
def (.a, .b): (type1, type2) := (val1, val2);
def .age: .Int {
  get() => .super;
  set(.value) {
    if .value < 0 then { throw .ValueError; }
    .super = .value;
  }
} := 17;
```
# Types
```
.{.T} \\ pointer
.[.T] \\ value at pointer (inverse of pointer)
.T * 10 \\ (stack) array of 10
.T[] \\ resizable array
(.1stT, .2ndT) \\ tuple
{.K: .V} \\ HashMap
(.1stArg, .2ndArg) -> .R \\ function
.A + .B \\ union
{ .a:=.A, .b:=.B } \\ struct
.T? \\ nullable
.A<.T> \\ generic
```
mutable? (R - you can reassign `.a := new value`, M - you can mutate `.a.b := new value`)
```
def .a:       .T; \\ RM
def .a: final .T; \\  M
def .a: immut .T; \\ R
def .a: const .T; \\ -
```
# Initialization
```
def .a := { .x := 1, .y := 2, }; \\ creates an object with members .a.x and .a.y
def .l := [1, 4, 7]; \\ mutable array
def .t := (1, 4, 7); \\ immutable array/tuple
def .s := {1, 4, 7}; \\ HashSet
def .m := {1: 'a', 2: 'b', 3: 'c'}; \\ HashMap
def .ll := LinkedList().[1, 4, 7];
```
# Statements
```
{
  A;
  B;
}
def .x := {
  A;
  B;
} => value;
```
# Operators
* `+`, `-`, `*`
* `/` decimal div
* `//` floor div, `%` mod, `/%` divmod
* `^` exp
* `.{.a}` address of `.a`, `.[.p]` value at `p`
* `=`, `==`, `!=`, `<`, `<=`, `>`, `>=` (can be chained `.a < .x <= .b`)
* `.a is .b`, (`is not`) the same object
* `in`, `not in`, `contains`, `contains not`
* `.a[index \* or key *\]`
* `!`, `&`, `|`, `not`, `and`, `or`, `xor`, `nand`, `nor`, `nxor`, `xnor`

override
```
operator (.a: .A) + (.b: .B) -> .C {
  ...
}
```
# Numbers
```
147 824
14.567 89
1.4e7
1.4E7
bin 1001 1010
hex FF 2a
oct 1756
4i = -4j \\ imag
(1 + i 5^0.5) / 2 \\ complex
```
# Strings
similar to comments ([NmTx](https://github.com/BartolHrg/XNmTx/wiki/NmTx))
```
"1st line\n2ndline";
"
 1st line
 2nd line
;
(
  `1st and only line
);
`
 1st line
 2nd line
;
*`1st and only line`;
*;`1st and only line
(*);`1st and only line

var .l = "line";
"
 1st $.l
 2nd ${.l}
 dollar: \$
;
```
# If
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
.a :=
  if cond then val1
  else         val2
;
```
# Switch
```
switch grade {
  case 1 {
    return false;
  }
  case 2 \\ fallthrough implicitly
  case 3 { fallthrough 5; } \\ or goto case 5;
  case 4 { fallthrough; }
  case 5 { return true; }
  default { throw ValueError; }
}
```
# Goto
```
label .name;
goto .name;
```
# Loops
```
before {} loop .name { ... } didn't break {} after {}
from .points get (.x, .y) { ... }
for (.x, .y) in .points { ... }
for .i in 0 -> .n by 2 { ... }
loop { \\ A, check cond, B, A, check cond, B, ...
  A;
} while cond do {
  B;
}
\\ break, exit, next, skip
\\ use `break;` or `break .name;` or `break (.x, .y);`
var .even := [from .numbers get .n skip if .n % 2 = 1 => .n];
```
# Exceptions
```
try {
} catch .E1 {
} catch .e: .E2 {
} no exception {
} finally {
}
```
# Functions
```
fun .name(.arg1: .T1, .arg2: .T2) -> .ReturnType { ... }
fun .name(.arg1: .T1, .arg2: .T2) -> .ReturnType { ... } => value
fun .name(.arg1: .T1, .arg2: .T2) -> .ReturnType => value
\\ in 1st case use `return value`
\\ you can use `yield` to make an generator like in Python
\\ λ
(args) => value
```
# Classes
```
class .Name : .Base {
  var .member: .Type := initial;
  constructor(.member+) {} \\ `member` will be auto-assigned because of `+`
  var .property {
    get() => .super.property;
  }
  fun .method() {
    .this.member += 1;
  }
  \\ `static` keyword
}
```
# Enum and Flag
```
enum .Suite { .HEART, .DIAMOND, .SPADE, .CLUB }
flag .X {
  .A,   \\ 0001
  .B,   \\ 0010
  .C {  \\ 1100
    .D, \\ 0100
    .E, \\ 1000
  },
}
\\ use + to combine flags e.g. `.X.A + .X.D` (translated to binary or)
\\ use `in` to check e.g. `.X.C in .my_flags`
```
# Namespace
```
namespace .Name {
  ...
}
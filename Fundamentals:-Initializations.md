# Objects
```
var .a := { .x := 1, .y := 2, };
```
Creates an object with members `.a.x` and `.a.y`  

# Collections
```
\\ mutable array
var .l := [1, 4, 7];
\\ immutable array/tuple
var .t := (1, 4, 7);
\\ HashSet
var .s := {1, 4, 7};
\\ HashMap
var .m := {1: 'a', 2: 'b', 3: 'c'};
```

# Changing type
For each of these 5 initializations, you can change the type
```
\\ LinkedList
var .ll := LinkedList().[1, 4, 7];
\\ TreeMap
var .tm := TreeMap().{1: 'a', 2: 'b', 3: 'c'};
```
In the first case, `.A().{.x:=1, .y:=2}` would create anonymous type if `.A` did not have members `.x` and `.y`  
In other cases, objects must support the following conditions  
* `[]` - method `.add(item)`
* `()` - parameter `.size` in constructor (that is automatically filled) and `obj[n] := item`
* set `{}` - method `.add(item)`
* map `{}` - `obj[key] := item`
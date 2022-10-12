# Basics
```
var .name: .Type := expresion;
```

instead of `var` you can use  
`const` - not reassignable  
`immutable` - not reassignable and cannot change members  

name can be any alphanumeric and "_" combination  
(even something like `var .1st`)  

# Getters/Setters

Regular (non class member) variables can have getters and setters too  
```
var .age: .Int {
    get() => .super;
    set(.value) => {
        if age < 0 { throw .ValueError; }
        .super = .value;
    }
} := .value; \\ this is optional; setter is called
```
Those functions are just like lambdas;

As a class member, it's a little different: you would use `.super.age` instead  
more about that later  

If you want just getter
```
var .c: .Int => 78;
```


# Redeclaring

You can redeclare a variable with a different type (and mutability)
```
var .a: Int := 5;
var .a: String := .a.toString();
```

# Multiple

You can declare multiple variables of the same type
```
var .a, .b, .c: .Int := 1, 2, 3;
```

## Destructuring

You can desctructure an object 
```
var (.a, .b, .c): .Tuple<.Int, .Int, .String> := (1, 2, "c");
(.a, .b, .c) := (4, 5, "d");
{ .a, .b, .c:=.str } := { .a:=7, .b:=8, .str:="abc" };
```
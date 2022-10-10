```
var .name: .Type := expresion;
```

instead of `var` you can use  
`const` - not reassignable  
`immutable` - not reassignable and cannot change members  

`var`s can be redeclared with a different type and mutability  
```
var .a: Int := 4;
const .a: String := .a.toString();
```

name can be any alphanumeric and "_" combination  
(even something like `var .1st`)
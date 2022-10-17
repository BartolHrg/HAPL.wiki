Quick sidetrack:  
Some stuff doesn't need braces ({})  

Either encompass a collection of stuff with braces  
or annotate each thing  
(or combination)  
```
class .C {
    static var .a: .Int := 0;
    static var .b: .Int := 1;
\\ or 
    static {
        var .a: .Int := 0;
        var .b: .Int := 1;
    }
}
```
It will be stated for each occasion where it applies.
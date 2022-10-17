# fun

```
fun .name(.arg1: .T1, .arg2: .T2) -> .ReturnType {
    \\ code
    return /* return value */;
}
fun .name(.arg1: .T1, .arg2: .T2) -> .ReturnType {
    \\ code
} => /* return value */;
fun .name(.arg1: .T1, .arg2: .T2) -> .ReturnType => /* return value */;
```
# lambdas
similar to the above but without `fun .name` and with `=>`  
```
(.arg1: .T1, .arg2: .T2) -> .ReturnType => {
    \\ code
    return /* return value */;
}
(.arg1: .T1, .arg2: .T2) -> .ReturnType => {
    \\ code
} => /* return value */;
(.arg1: .T1, .arg2: .T2) -> .ReturnType => /* return value */;
```
# generators
```
fun .filter<.T>(.iterable: .Iterable<.T>, .cond: .T -> .Bool) {
    for .el in .iterable {
        if .cond(.el) {
            yield .el;
        }
    }
}
fun .filter<.T>(.iterable: .Iterable<.T>, .cond: .T -> .Bool) {
    yield from (for .el in .iterable skip if !.cond(.el) else => .el);
}
```
# static
To declare members of the function  
and to execute code once at the beginning, use `static`  
Also, variable `.fun` is automatically referencing the function  
and `.fun.fun` references outer function (and so on)  
```
fun .howManyTimesHaveIBeenCalled() -> .Int {
    static private var .count := 0;
    static fun .reset() {
        .fun.fun.count := 0;
    }
    .fun.count += 1;
    return .fun.count;
}
.howManyTimesHaveIBeenCalled(); \\ 1
.howManyTimesHaveIBeenCalled(); \\ 2
.howManyTimesHaveIBeenCalled(); \\ 3
.howManyTimesHaveIBeenCalled.reset();
.howManyTimesHaveIBeenCalled(); \\ 1
.howManyTimesHaveIBeenCalled(); \\ 2
```
"namespace rule" applies to `static`, so you can do  
```
fun .howManyTimesHaveIBeenCalled() -> .Int {
    static {
        private var .count := 0;
        fun .reset() {
            .fun.fun.count := 0;
        }
    }
    .fun.count += 1;
    return .fun.count;
}
```
# delayed return
```
fun .howManyTimesHaveIBeenCalledBeforeThis() -> .Int {
    static {
        private var .count := 0;
        fun .reset() {
            .fun.fun.count := 0;
        }
    }
    delay return .fun.count; \\ is evaluated and temporarily saved
    .fun.count += 1;
    \\ optionally `return;` here to return the delayed value
}
.howManyTimesHaveIBeenCalledBeforeThis(); \\ 0
.howManyTimesHaveIBeenCalledBeforeThis(); \\ 1
.howManyTimesHaveIBeenCalledBeforeThis(); \\ 2
```
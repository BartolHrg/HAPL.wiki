# Literals
```
var .normal1 := "2\n\tlines with tab";
var .normal2 := 
    "2\n"
    "\tlines with tab"
;
var .normal3 :=
    "
    2
    \tlines with tab
;

\\ equivalent to "1\\n\\tline without tab"
var .raw1 := `1\n\tline without tab
; \\ must put ; here, if it were on the same line, it would be part of the string
var .raw2 :=
    `
    2
    \tlines without tab
;

\\ equivalent to "\n\\t" (newline, backslash, t)
var .mix := "\n" `\t
;
```
Starting characters for string literal are " (normal) and \` (raw)  
If there is nothing after the starting character on the same line (`.normal3` and `.raw2`),  
indentation of that level is removed and the string goes on while there is an indentation of the same (or more) level  

# Interpolation
When using double quotes ("), precede with $ to interpolate the string  
```
"Point(${.p.x}, ${.p.y})"
```
$$ to not interpolate
```
"$${ abc }" \\ equivalent to `${ abc }
```
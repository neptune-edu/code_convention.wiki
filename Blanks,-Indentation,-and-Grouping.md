# Blanks
## 🌕 Be as spacey as you like in math mode

The blanks and line breaks in math mode will be disregarded by the compiler. Therefore, you are recommended to add them to your equations to make them more readable.

### Example

Bad: 
```tex
\[
    f(a,b,c)=\sum_{i=0}^\infty\frac{i^2}{12}.
\]
```

Better:
```tex
\[
    f(a, b, c) = \sum_{i = 0}^\infty \frac{i^2}{12}.
\]
```

***

Bad: 
```tex
\[
    \ce{Pb(NO3)2_{(aq)}+2KI_{(aq)}->PbI2_{(s)}\downarrow+2KNO3_{(aq)}}
\]
```

Better:
```tex
\[
    \ce{Pb(NO3)2_{(aq)} + 2KI_{(aq)} -> PbI2_{(s)} \downarrow + 2KNO3_{(aq)}}
\]
```
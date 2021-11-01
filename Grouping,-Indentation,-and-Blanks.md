# Indentation
## 🌑 Use `tab` to indent, instead of 4 spaces

Using spaces is more error-prone.

## 🌗 Use indentation in all forms of grouping

Such cases include environments (`begin{...}\end{...}`), math mode (`\[...\]`), and brackets (`{...}, [...]`). Use **Egyptian brackets** for indentation style.

_Exception: when the content in the brackets is purely functional (won't be rendered to the pdf file) or has smaller than 5 characters, e.g., `{0.5\linewidth}`, `[5]` (difficulty), `{$0.25mg$}` (answer)_

### Example

Bad: 
```tex
The equation \[a^2 = b^2 + c^2\] is correct.
```

Better:
```tex
The equation
\[
    a^2 = b^2 + c^2
\]
is correct.
```

***

Bad:
```tex
\xanswer{$0.25$}{3}{Here is the explanation.}{Here are some additional comments.}
```

Better:
```tex
\xanswer{$0.25$}{3}{
    Here is the explanation.
}{
    Here are some additional comments.
}
```

# Blanks

## 🌑 Except in table or math mode, avoid using `\\`

Using `\\` incorrectly will cause underfill hboxes. If you want to make a new paragraph, insert a blank line to achieve that.

If you are interested, here's a link: [Why blank line and not `\\`?](https://tex.stackexchange.com/questions/66495/best-choice-between-using-or-leaving-space-after-each-paragraph-to-end-the-pa)

### Example

Bad:
```tex
Paragraph 1 ... \\
Paragraph 2 ...
```

Better:
```tex
Paragraph 1 ...

Paragraph 2 ...
```

## 🌗 Give line breaks to start of a question (for PYPs)

All `\question` and `\part[...]` must have their own line.

### Example

Bad:
```tex
\question Something something...
```

Better:
```tex
\question
Something something...
```

## 🌗 Give line breaks before/after titles

Title of sections, subsections and subsubsections must have a blank line before and after them.

### Example

Bad:
```tex
\section{...}
\subsection{...}
```

Better:
```tex
\section{...}

\subsection{...}
```

## 🌕 Give some room to your text in math mode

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
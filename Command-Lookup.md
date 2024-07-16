# Images

using the custom command `\insertimage{}{}{}`:

```latex
\insertimage{path}{caption}{reference_label}
% example:
\insertimage{c3.png}{Example Image}{normal_image} % in my template, the c3.png image is in the photos folder.
```

this custom command is shorthand for this default syntax, you may prefer if this `photos/` prefix is removed if you want a file from another location on your computer.
```latex
\begin{figure}[h]
    \centering
    \includegraphics[width=\linewidth]{photos/path} % Image filename, prefixed with 'photos/'
    \caption{caption} % Caption
    \label{reference_label} % Label
\end{figure}

```

# Math

To incorporate math expressions in your document, you should encase all math in either an `align` or an `equation` environment. The `&` symbol denotes a point in your equation where you want alignment between lines. Usually, it looks cleaner if your equations are neatly aligned by their = sign.

For single-line equations, use the `equation` environment:
```latex
\begin{equation}
    LHS = RHS \label{equation_name}
\end{equation}
```
For multiple lines of equations without labels, use the `align*` environment:
```latex
\begin{align*}
    LHS &= RHS \\
    LHS &= RHS \\
    LHS &= RHS
\end{align*}
```

If you want a multi-line environment where you label some of the lines, you can use the `align` environment and selectively suppress numbering with `\notag`:

```latex
\begin{align}
    LHS &= RHS \label{first_line} \\
    LHS &= RHS \notag \\
    LHS &= RHS \notag \\
    LHS &= RHS \label{last_line}
\end{align}
```

# Tables


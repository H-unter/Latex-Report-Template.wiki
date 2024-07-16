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

To use math, you should encase all math in either an align or an equation environment. The `&` denotes a point in your equation where you want above and below to align. Usually it looks cleaner if your equations are neatly aligned by their `=` sign.
```latex
\begin{equation}
    LHS = RHS
\end{equation}

% or, for multiple lines 
\begin{align}
    LHS &= RHS \\
    LHS &= RHS \\
    LHS &= RHS
\end{align}


```

# Tables


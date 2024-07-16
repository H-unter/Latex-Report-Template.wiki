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

# Tables


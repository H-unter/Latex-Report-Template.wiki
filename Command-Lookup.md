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

## Simple table

To create a simple table, use the `table` and `tabular` environments as shown below:
```latex
\begin{table}[h!]
    \centering
    \begin{tabular}{ll}
        \toprule
        \textbf{Column 1} & \textbf{Column 2} \\
        \midrule
        Data 1 & Data 2 \\
        More Data 1 & More Data 2 \\
        Even More Data 1 & Even More Data 2 \\
        Dummy Data 1 & Dummy Data 2 \\
        Another Data 1 & Another Data 2 \\
        \bottomrule
    \end{tabular}
    \caption{This is the Caption}
    \label{my_table}
\end{table}
```

- `\toprule`, `\midrule`, and `\bottomrule` are used for formatting the table lines.
- `\textbf{}` is used to bold the text in the headers.

## CSV tables

### Standard 

If you want a table from a file on your pc, this is how you would go about doing that:
```latex
\begin{table}[h]
    \centering
    \begin{tabular}{cccc} % Adjust the number of 'c's based on the number of columns
        \toprule
        \textbf{Column 1} & 
        \textbf{Column 2} & 
        \textbf{Column 3} & 
        \textbf{Column 4} \\
        \midrule
        \csvreader[head to column names, late after line=\\]{data.csv}{} % change the file path
        {\csvcoli & \csvcolii & \csvcoliii & \csvcoliv} % extend this roman numeral pattern to suit the amount of columns in your file
        \bottomrule
    \end{tabular}
    \caption{This is my caption}
    \label{table_from_file}
\end{table}
```
- The `csvreader` package is used to read data from the CSV file. 
- The columns are formatted to include mathematical notation and units using `$\Delta P_{\text{avg}}$`, `$\Delta P_{\text{fin}}$`, and `$\Delta P_{\text{max}}$`. 
- `\begin{tabular}[c]{@{}c@{}}` is used to allow for multi-line headers in the columns. 
**Adjustments Based on Your CSV File: **

- Column Count and Headers: Adjust the number of `c`s in the `\begin{tabular}{cccc}` line to match the number of columns in your CSV file. 
- Column Names: Modify the `\textbf{}` and `\begin{tabular}[c]{@{}c@{}}` lines to match the headers in your CSV file. 

### Multi-line headers 

Use this code if your column names are really large and you want them to overflow to the next line.

```latex
\begin{table}[h]
    \centering
    \begin{tabular}{ccc} % Adjust the widths as needed
        \toprule
        \begin{tabular}[c]{@{}c@{}}SNR \\ (dB)\end{tabular} & 
        \begin{tabular}[c]{@{}c@{}}Error Count \\ Per $10^8$ Trials\end{tabular} &
        \begin{tabular}[c]{@{}c@{}}Error Rate\end{tabular} \\
        \midrule
        \csvreader[head to column names, late after line=\\]{../code/snr_vs_error_rate.csv}{}
        {\csvcoli & \csvcolii & \csvcoliii}
        \bottomrule
    \end{tabular}
    \caption{Table of results - SNR}
    \label{table_from_file}
\end{table}
```

# Code

## inline code
`code{}`
eg `we used the \code{print()} function`

## code blocks
`\codeblock{language}{caption}{label}{filepath}`




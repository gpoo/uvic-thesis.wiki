Here, a set of customizations to make the template look more like other Computer Science thesis or dissertations, and to control the space between floats. These are not compulsories.

```latex
\renewcommand{\defaultspacing}{\onehalfspacing}
\renewcommand{\floatpagefraction}{0.01} % Float Customization
\renewcommand{\cftfignumwidth}{0.80in}  % Figure's separation space in the ToC
```

You can add them in the preamble, or in my case in a specific file `macros.tex` which later I include in the LaTeX preamble as `\include{macros}`
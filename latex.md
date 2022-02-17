### Upgrading texlive on ubuntu 

https://fahim-sikder.github.io/post/installing-texlive-latest-ubuntu/
New ACM packages needs newer tex builds 

### Hyperlink boxes 
https://tex.stackexchange.com/questions/823/remove-ugly-borders-around-clickable-cross-references-and-hyperlinks

### font style 
```
\renewcommand{\familydefault}{\sfdefault}
```
### Table compression 
```latex
\begin{table}[!t]
\setlength{\tabcolsep}{1pt}
\centering
\footnotesize %\small 
\begin{tabular}{ll}
\toprule
\bottomrule
\end{tabular}
\caption{\label{tab:???} ???}
\end{table}
```

### Enum compression 
```latex 
\usepackage{enumitem}

\begin{itemize}[leftmargin=10pt,itemindent=0em,nolistsep]
\item 
\end{itemize}
```
### Bib optimization 
```latex
\let\OLDthebibliography\thebibliography
\renewcommand\thebibliography[1]{
  \OLDthebibliography{#1}
  \setlength{\parskip}{1.0pt}
  \setlength{\itemsep}{1.0pt plus 0.5ex}
  }

\bibliographystyle{abbrv}
{\footnotesize
\bibliography{main}}
```
### Section sign 
```latex
\usepackage{cleveref}
\crefformat{section}{\S#2#1#3} % see manual of cleveref, section 8.2.1
\crefformat{subsection}{\S#2#1#3}
\crefformat{subsubsection}{\S#2#1#3}
```
### TODO
```latex

%\usepackage[inline,draft,nomargin,index]{fixme}

\documentclass{article}
\usepackage{xcolor}% provides \colorlet
\usepackage{fixme}
\fxsetup{
    status=draft,
    author=,
    layout=inline,
    theme=color
}

\definecolor{fxnote}{rgb}{0.8000,0.0000,0.0000}
% define the background colour:
\colorlet{fxnotebg}{yellow}

% refedine the layout macro:
\makeatletter
\renewcommand*\FXLayoutInline[3]{%
  \@fxdocolon {#3}{%
    \@fxuseface {inline}%
    \colorbox{fx#1bg}{\color {fx#1}\ignorespaces #3\@fxcolon #2}}}
\makeatother

\begin{document}

Some text \fxnote{other text} \fxnote*{blub}{blah}

\end{document}
```

### Environment box 
```latex 
\newenvironment{boxed1}
    {\vspace{-1.4pt}
    \begin{center}
    \renewcommand{\arraystretch}{1}    
    \begin{tabular}{|p{0.45\textwidth}|}
    \hline
    }
    {
    \\\hline
    \end{tabular} 
    \end{center}    
    \vspace{-1.4pt}
    }
```
### Hightlight 
```latex 
\hl{TODO}

### Packages 
```latex 
\usepackage{usenix2019_v3}
\usepackage{times,url,color,soul,xspace,enumitem}
\usepackage{graphicx}
\usepackage{caption}
\usepackage{subcaption}
\usepackage{comment}
\usepackage{xspace}
\usepackage{tikz}
\usepackage{amsmath}
\usepackage[inline,draft,nomargin,index]{fixme}
```


### Checking embedded fonts
https://tex.stackexchange.com/questions/320000/check-which-fonts-are-embedded-in-the-final-pdf

https://tex.stackexchange.com/questions/10391/how-to-embed-fonts-at-compile-time-with-pdflatex

### PDF compression 
https://askubuntu.com/questions/113544/how-can-i-reduce-the-file-size-of-a-scanned-pdf-file
```bash
gs -sDEVICE=pdfwrite -dCompatibilityLevel=1.4 -dPDFSETTINGS=/screen -dNOPAUSE -dQUIET -dBATCH -sOutputFile=output.pdf input.pdf
```
  * -dPDFSETTINGS=/screen lower quality, smaller size. (72 dpi)
  * -dPDFSETTINGS=/ebook for better quality, but slightly larger pdfs. (150 dpi)
  * -dPDFSETTINGS=/prepress output similar to Acrobat Distiller "Prepress Optimized" setting (300 dpi)
  * -dPDFSETTINGS=/printer selects output similar to the Acrobat Distiller "Print Optimized" setting (300 dpi)
  * -dPDFSETTINGS=/default selects output intended to be useful across a wide variety of uses, possibly at the expense of a larger output file





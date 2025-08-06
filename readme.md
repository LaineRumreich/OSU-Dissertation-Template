# Digital Accessibility Instructions

This readme outlines how to modify the existing overleaf template to meet the Digital Accessibility requirements for the graduate school at OSU.

Requirements: [https://gradsch.osu.edu/current-students/dissertations-and-theses/format-review-and-submission](https://gradsch.osu.edu/current-students/dissertations-and-theses/format-review-and-submission)


# Main File (Thesis.tex)
The following block in the main file adds the title and author to the PDF metadata.
```
% Accessibility and metadata requirements for title and author
\makeatletter % to use @title and @author
\hypersetup{
  pdftitle={\@title}, % accessibility requirements for title
  pdfauthor={\@author}, 
}
\makeatother
```

# Imports (preamble.tex)
The following import for the hyperref LaTeX package should go at the beginning of the file or in a preamble file. The additional `\hypersetup` sets the language and title of the PDF metadata.

```
% import hyperref last for correct accessibility setup
\usepackage{hyperref}

% section numbers up to 4 decimal points
\setcounter{secnumdepth}{4}

\hypersetup{
  colorlinks=true, % set true if you want colored links
  linkcolor=black, % choose your desired link colors
  urlcolor=black, % choose your desired url colors
  citecolor=black, % choose your desired citation colors
  linktoc=all,     % set to all if you want both sections and subsections linked
  pdflang=en-US, % accessiblity requirement for document langauge
  pdfdisplaydoctitle=true % required for accessiblity check to pass
}
```

The following block of code (also located in the preamble of this document, but can be placed anywhere)  creates an artifact for each figure and configures the alt tags.
```
% ------------------------------- [ Minimal Accessibility Setup ]
% creates an 'artifact' for each figure, using the alt key in includegraphics for alternative text
% this should automatically resolve the alternative text when using autotag from adobe

\makeatletter
\define@key{Gin}{alt}[]{%
  \def\alttext{#1}%
}
% fix includegraphics
\let\oldincludegraphics\includegraphics

\renewcommand{\includegraphics}[2][]{%
  \setkeys{Gin}{#1}%
  \ifdefined\alttext
    \pdfliteral page {/Artifact <</Type /Figure /Alt (\alttext)>> BDC}%
  \else
    \pdfliteral page {/Artifact <</Type /Figure >> BDC}%
  \fi
  \oldincludegraphics[#1]{#2}%
  \pdfliteral page {EMC}%
  \let\alttext\undefined
}
```

# Images
The next block of code is to add the alternative text to Figures that use `\includegraphics` (technically the grad school requirement is to have an alt tag OR descriptive caption, but I was asked to add alt tags in addition to my captions).
```
\begin{figure*}
    \centering
    \includegraphics[width=\linewidth,alt={Alt text.}]{texfile.tex}
    \caption{Figure Caption}
    \label{fig:label}
\end{figure*}
```

# Tikz Figures
Unfortunately, LaTeX does not currently support accessibility features for Tikz figures.  See this paper on [LaTeX Accessibility](https://www.latex-project.org/publications/2023-UFi-FMi-TUG-tb137fischer-tagging23.pdf) for more info. This means that all other types of figures and tables require a hacky solution or manual modification to meet accessibility requirements for alt tags.

If you have any tikz figures in your document, when performing the autotagging step under [Final Steps for Requirements Check](#final-steps-for-requirement-check), I recommend selecting the option in Adobe Acrobat Pro to "Enable Cloud-Based Auto-Tagging." There should be a popup the first time asking if you want to use it (otherwise just search for it). This feature helped each tikz figure be tagged as a singular figure. Otherwise, each individual component of figure was tagged as its own figure. You can also use the tool _Prepare for Accessibility > Fix Reading Order_ to draw your own box around figures.

## Option 1 - Dummy Includegraphics
The simplest way I found to automatically add alt tags to tikz figures is to use the modified include graphics command within a figure that has a tikz picture. The dummy image I used was a tiny white square (which you will have to add yourself as a png). It is not visible on the pdf. The Adobe Autotagger is able to identify the entire figure as one image with the correct alt text this way. See the example code below for how to add the dummy image and alt text. I put this code right after `\centering` in the figure block. This solution worked okay when the autotagger actually worked.

```
\includegraphics[width=.01\textwidth,alt={Alt text here.}]
{Figures/white_box_for_accessibility.png}
```

## Option 2 - Manual Alt Text
To add manual alt tags, click on _Set Alternate Text_ within the Adobe Accessibility tool. (i.e., _All tools > Prepare for accessibility > Set Alternate Text_) You can then review the existing alt text and edit it. Do this only after the step to automatically tag the PDF (below under [Final Steps for Requirement Check](#final-steps-for-requirement-check)). It will not work otherwise.

Obviously, you should wait until your PDF is completely done to do this step. Otherwise, you will have to manually add in all of the alt tags again for each new PDF. In my document, I added `\alt{}` tags (and `\usepackage{accessibility}`) to store the text with the figures, but it does not actually work as intended, so it does not do anything to the actual document. Alternatively, just make every figure an image instead of a tikz figure.

# Tables
I could not figure out a way to automatically add alt text to tables, and the grad school lists it as a requirement. Follow the steps above for manual tagging for any tables, or just leave off alt tags since normally you do not have to add them to tables. Once again, I added `\alt{}` tags (and `\usepackage{accessibility}`) to all of my tables to store the text there, but it does not do anything to the actual document. 

# Final Steps for Requirement Check
Open the PDF file generated by LaTeX in **Adobe Acrobat Pro**. If you do not have it on your computer, the poster printing lab in Knowlton has it on the computers for students to use.

Select _All tools > Prepare for accessibility > Automatically tag PDF_

After you are finished, you can use the _Check for Accessibility_ tool to verify that your PDF meets accessibility requirements. This is the tool the grad school will use as well.

# Final PDF Submission
After making the required corrections, the grad school requires that you convert the document into an embedded-font PDF. To do this in Adobe Acrobat Pro:

Select  _Apply PDF standards > Preflight > Single fixups > embed fonts_


<br> <br>

> Thank you to Pranav Maneriker in 2024 for doing the bulk of the work to figure out how to meet the OSU grad school accessibility requirements using LaTeX. Laine Rumreich in 2025 compiled the information into this document and added additional content, including adding alt tags to Tikz figures.
# Introduction
LaTeX is a high-quality typesetting system; it includes features designed for the production of technical and scientific documentation. LaTeX is the de facto standard for the communication and publication of scientific documents. LaTeX is available as free software.

# Download and install
1. Download and install MikTeX (Windows users) from http://miktex.org/. Make sure you download for the correct Windoes version and architecture (32 or 64 bit). Also make sure you run the installation as a system administrator.
2. When installing, you will be asked if you want to install missing packages on-the-fly. This is quite convenient.

# Start documenting
The documentation is stored in this repository's top-level folder _doc-latex_. The .tex file is the one where new information is entered, and is best edited with a LaTeX editor such as _TeXWorks_ (included in MikTex package). The output .pdf is then built with `pdflatex`, which can be performed from TeXWorks or from the Windows command line. 

Tip: Sometimes when compiling the .tex file for the first time, it may not work with TeXWorks. If so, compiling it through the command line `pdflatex` command will force MikTeX to first download updates, which then enables use of TeXWorks.
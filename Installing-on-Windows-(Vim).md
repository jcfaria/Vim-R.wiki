To install Vim-R on Windows you first need to install Rtools, which is what
allows Vim-R to build and install its R package *vimcom* automatically.

Each Rtools serves a specific range of R versions, so install the one that
matches the R you have. CRAN's page says which:

  https://cran.r-project.org/bin/windows/Rtools/

Rtools installed in its default directory is found by R itself and nothing
else has to be done. If you installed it elsewhere, see |Rtools-path| in the
manual, that is, `:help Rtools-path`.

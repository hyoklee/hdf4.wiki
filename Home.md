# Welcome to the hdf4 wiki!

# FAQ

## Can I build both Java and Fortran libraries using Autotools?

No. Java requires `--enable-shared`. Fortran requires `--disable-shared`.

## Why does `Error loading shared library libz.so.1: No such file or directory` occur?

Build compression libraries static because HDF4 uses them internally and do not expose any APIs.
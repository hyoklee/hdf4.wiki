# Welcome to the hdf4 wiki!

# FAQ

## Why does mingw32 build fail while others work?

Add `LDFLAGS="-lws2_32"` for mingw32. Other 64 systems require only 3 options - ` --disable-netcdf --disable-netcdf-tools --enable-static-exec`.

## Why does mac14 (arm64) fail to build with `gfortran`?

You must explicitly disable shared `-D BUILD_SHARED_LIBS:BOOL=OFF`. 

## Can I build both Java and Fortran libraries using Autotools?

No. Java requires `--enable-shared`. Fortran requires `--disable-shared`.

## Why does `Error loading shared library libz.so.1: No such file or directory` occur?

Build compression libraries static because HDF4 uses them internally and do not expose any APIs.
# Prerequisites

To work with iPic3D please be sure to have a clean Linux account to start with. The following is a list of recommendations that will make any software easy to install and manage:

* **Check your environment variables:** in your home directory check the results from the command `env`. Verify that your environment is clean, in particular the variables `$PATH` and `$LD_LIBRARY_PATH` should not point directories different than the standard Linux paths (`/usr/local`, `/usr/lib`, etc).

* **Use `modules` to manage all your libraries:** for all the libraries like PETSc, HDF5, H5hut, and for tools like CMake, valgrind, etc., you should make use of the [Linux Modules](http://modules.sourceforge.net). This is the best way to maintain multiple software in your system, including multiple versions. Consider also installing all the libraries and software in a path like `/usr/local/` or `/opt/` owned by root, but accessible to all users.

* **Do not install libraries in the system directory:** many Linux distributions, like Debian, CentOS and Ubuntu, allow you to install libraries, e.g. HDF5, from the command line using a simple package manager. For example, in Ubuntu you can type `apt install hdf5` to install HDF5. We strongly encourage you to use these method only for your system packages, and not for the software and libraries that you're going to use for programming. The libraries installed with such method will be pre-compiled with a different set of options than the ones that you need, and they will be place in the system path `/usr/lib` (or similar), which will interfere with the automatic configuration of the code using CMake.

To work with the current version of iPic3D you need to install the following libraries and tools:
* **HDF5:** This library is used for the I/O in iPic3D. It needs to be compiled using the `--enable-parallel` flag for parallel I/O. A detailed walk through is be [presented bellow](#compiling-the-libraries).
* **H5hut:** This library is an interface between iPic3D and parallel HDF5, mainly for the handling of particle input and output. The source code is included in the sources. A walk through its installation is given bellow.
* **CMake:** version 3 or higher. This is used by iPic3D for the automatic detection of the library paths, and generation of the Makefiles.

# Downloading iPic3D

# Compiling the libraries

# Creating the Linux modules for the compiled libraries

# Compiling iPic3D

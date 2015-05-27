There are a few "boilerplate" steps required when adding a new example.

1. Choose a category which fits your example (adaptivity, adjoints, etc), create a new directory, and add the necessary source and header files.
1. Copy a Makefile.am from one of the other examples (e.g. examples/adjoints/adjoints_ex1/Makefile.am) to your new example.  Fill in the `install_dir`, `data`, and `CLEANFILES` variables with values relevant to your example. 
1. Copy over a `run.sh` from one of the other examples (e.g. examples/adjoints/adjoints_ex1/run.sh) and update the `example_name` and `example_dir` variables appropriately.
1. Add a line to the `SUBDIRS` variable in `examples/Makefile.am` for your new example.
1. Add a line to the `AC_CONFIG_FILES` section of top-level `configure.ac` for your new example.
1. Run `./bootstrap` at the top level (it is best to use the bundled `autotools` when bootstrapping):
```
PATH=`pwd`/contrib/autotools/bin:$PATH ./bootstrap
```
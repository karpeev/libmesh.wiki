When adding or removing .h or .C files in libMesh, you should run the following commands to update Makefiles:

    cd $LIBMESH_SRC
    cd include && ./rebuild_include_HEADERS.sh
    cd ..
    cd src && ./rebuild_libmesh_SOURCES.sh
    cd .. 
    cd include/libmesh && ./rebuild_makefile.sh
    cd -
    git commit -am"Updating Makefile.am's"
    ./bootstrap 
    git commit -am"Ran boostrap."


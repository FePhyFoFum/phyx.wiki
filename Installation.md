Installation instructions should be relatively straightforward. You will need autotools installed (if you are running a mac, that means the developer tools, if you are linux it means you need to have them from the package manager). 

# Dependencies

# Compilation and installation
In order to compile this, you will need to make the configure script. To do this, you run `autoconf`. Then you run `./configure`. This should go through and make sure that it can find nlopt_cxx (from the dependencies above) and armadillo (from the dependencies above). Assuming that goes well (if it doesn't, you will get an error), you will have made a file called `Makefile`. 

In order to make all the programs you simply run `make`. To have them installed in `/usr/bin` you can then run `sudo make install`. 
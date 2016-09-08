phyx requires a few dependencies. Since installation of these dependencies differs on Linux vs. mac, we've separated the instructions below.

## Linux install

1. Install general dependencies:

        sudo apt-get install git
        sudo apt-get install autotools-dev
        sudo apt-get install autoconf
        sudo apt-get install automake
        sudo apt-get install cmake
        sudo apt-get install libtool
        sudo apt-get install liblapack-dev
        sudo apt-get install libatlas-cpp-0.6-dev

2. Clone the phyx repo (if you haven't already):

        git clone git@github.com:FePhyFoFum/phyx.git

3. Install nlopt dependency (default is C, we need C++; not available from apt-get):

        cd phyx/deps
        tar -xvzf nlopt-2.4.2.tar.gz
        cd nlopt-2.4.2
        ./configure --with-cxx --without-octave --without-matlab
        make
        sudo make install

4. Install armadillo dependency
Note: it is possible to get from apt-get, but need version >= 5.2
# sudo apt-get install libarmadillo6
# sudo apt-get install libarmadillo-dev
# on debian it was necessary to use backports: sudo apt-get -t jessie-backports install libarmadillo-dev
# if that is not possible, compile the provided code:

        cd phyx/deps
        tar -xvzf armadillo-7.400.2.tgz
        cd armadillo-7.400.2
        ./configure
        make
        sudo make install

5. Finally, install phyx:

        cd phyx/src
        autoreconf -fi
        ./configure
        make

If you want to install it so it is available anywhere in your system, do:

        sudo make install



## Mac OS X notes
Mac has become increasingly difficult to support at the command line with changes every version on location and standards for compilation tools. For 10.9, we have found that it is good to install gcc from [here] (http://hpc.sourceforge.net/) or [homebrew] (http://brew.sh/). With homebrew, you will probably need to install autoconf and cmake. Since Mac now defaults to clang, and clang does not support OpenMP (used by phyx), it may be necessary to explicitly set the compiler to gcc (see below).

# Dependencies
## NLopt
Some of the programs in phyx use [NLopt] (http://ab-initio.mit.edu/wiki/index.php/NLopt). The code for this is included in the deps directory. To install this you can run ` ./configure --with-cxx --without-octave --without-matlab` and then `make` and `sudo make install`. These are the options that were used in the development of the programs. 

## Armadillo
Many of the likelihood calculations and linear algebra uses the [Armadillo] (http://arma.sourceforge.net/) library. Before installation, if possible, you should install [LAPACK] (http://www.netlib.org/lapack/) and [ATLAS] (http://sourceforge.net/projects/math-atlas/) as Armadillo will take advantage of those. These are available in all linux repositories (use the dev versions if they are there). Armadillo will still run without these, but they may make it faster. To install Armadillo you can run ` ./configure` and then `make` and `sudo make install`. These are the options that were used in the development of the programs. 

# Compilation and installation
In order to compile this, you will need to make the configure script. To do this, you run `autoconfreconf -fi`. Then you run `./configure`. This should go through and make sure that it can find nlopt_cxx (from the dependencies above) and armadillo (from the dependencies above). By default the ```g++``` compiler is used; to override this behaviour (say, to use icc instead), supply an argument to `configure`, e.g.:
```bash
./configure CXX=icc
```
Or, for Mac (because it links gcc to clang):
```bash
./configure CXX=/usr/local/bin/g++-6
```
The default install location is `/usr/local/bin`. If you wish to use a different location, specify the (existing) directory (using an absolute rather than relative path) with the `prefix` argument to `configure`, e.g.:
```bash
./configure prefix=/some/directory/where/you/want/to/install/things
```
Note that the shortcut `$HOME` can be used to simplify things if the install location is in your home directory:
```bash
./configure prefix=$HOME/phylogenetics
```

Assuming that goes well (if it doesn't, you will get an error), you will have made a file called `Makefile`. 

In order to make all the programs you simply run `make`. To have them installed on your system you can then run `sudo make install`. 
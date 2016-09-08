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
**Note**: it is possible to get from apt-get, but need version >= 5.2:

        sudo apt-get install libarmadillo-dev
On debian it was necessary to use backports:

        sudo apt-get -t jessie-backports install libarmadillo-dev
If that is not possible, compile the provided code:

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

## Mac install
Mac has become increasingly difficult to support at the command line with changes every version on location and standards for compilation tools. in particular, Mac now defaults to clang, and clang does not support OpenMP and doesn't link to gfortran (both used by phyx).  For 10.9, we have found that it is good to install gcc from [here] (http://hpc.sourceforge.net/) or [homebrew] (http://brew.sh/). The instructions below assume homebrew, which is convenient for dealing with dependencies. (Otherwise, the dependencies can be install manually using the Linux instructions above).

1. Install the homebrew package manager (http://brew.sh/)

        /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
Get access to science packages with:

        brew tap homebrew/science
2. Install gcc (can take a while, but enables use of openmp and fortran):

        brew install --without-multilib gcc
3. Install dependencies from homebrew:

        brew install git
        brew install --use-gcc automake
        brew install --use-gcc autoconf
        brew install --use-gcc libtool
        brew install --use-gcc cmake
        brew install --use-gcc --c++11 nlopt
        brew install --use-gcc --c++11 armadillo
4. On to phyx. first, clone the repository (if you haven't already):

        git clone git@github.com:FePhyFoFum/phyx.git
        cd phyx/src
        autoreconf -fi
        ./configure CXX=/usr/local/bin/g++-6
        make
If you want to install it so it is available anywhere in your system, do:

        sudo make install
**kima**'s core is written in C++ and needs to be compiled.  
You will need to install a fairly recent version of the gcc compiler 
(at least GCC 4.8.1, see [here](https://gcc.gnu.org/projects/cxx-status.html#cxx11)).
You can check the gcc version by typing `gcc --version`.

To analyse the results, **kima** also ships with a helper Python package, `pykima`, which depends on a number of other (fairly standard) packages - numpy, scipy, matplotlib, and [corner](http://corner.readthedocs.io).

_Note:_ you may choose to analyse the results without `pykima` and so these are not strict dependencies.
The inputs and outputs of **kima** itself are text files.


### download

To get the latest version of the code run

    git clone --recursive https://github.com/j-faria/kima.git

which will also download the required submodules `DNest4` and `Eigen`.

### install
  
Change to the _kima_ directory just created and type

    make

This will compile the C++ code together with the examples.  
Now, the `pykima` package can be installed with 

    python setup.py install

If everything went as planned, move on to the 
[getting started](https://github.com/j-faria/kima/wiki/3.-Getting-started) guide.   
If not, take a look at [troubleshooting](https://github.com/j-faria/kima/wiki/Troubleshooting).
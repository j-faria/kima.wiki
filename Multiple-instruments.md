
One of the most requested features to be included in **kima**
is the possibility to analyse RV data from multiple instruments.
We have been developing this for some time
and a working version (albeit still alpha) is now ready.


**Notes**  

- This feature should still be considered experimental
  and is only expected to be stable once **kima** v2.0 is released.

- Considering RVs from multiple instruments means 
  adding new offset parameters to the model. 
  As of now, all these parameters share the same prior.

- The same applies to the additional white noise
  (sometimes called *jitter* ).
  One jitter parameter is added per instrument,
  all sharing the same prior.



### Detecting the planet aroung HD106252

First announced by [Fischer et al. 2002](https://ui.adsabs.harvard.edu/#abs/2002PASP..114..529F),
the giant planet orbiting HD106252
has been detected with a number of different instruments
([Perrier et al. 2003](https://www.aanda.org/articles/aa/abs/2003/42/aa2924/aa2924.html),
 [Butler et al. 2006](http://iopscience.iop.org/article/10.1086/504701),
 [Wittenmyer et al.2009](http://iopscience.iop.org/article/10.1088/0067-0049/182/1/97)).
In this small tutorial, we will analyse the combined data.


First, checkout the `multi_instrument` branch (after changing to the kima directory)

```
[cd kima]
git fetch 
git checkout multi_instrument
```

after which `git` should tell you it switched to a new branch.  

To make sure everything is compiled correctly, 
clean up everything before recompiling

```sh
make clean
make # -j 2 for speed
```

This should compile the `multi_instrument` example,
which we will go through below.
Please see the [Troubleshooting](https://github.com/j-faria/kima/wiki/Troubleshooting) page
or open an [issue](https://github.com/j-faria/kima/issues) 
if something does not go as expected. 

Go to the *examples/multi_instrument* directory.

You will find four files containing the data of HD106252,
each of them from a different instrument:
`HD106252_ELODIE.txt`, `HD106252_HET.txt`, `HD106252_HJS.txt`, and `HD106252_Lick.txt`.
You will note that each file has a different number of observations,
but the header occupies the same two lines in each.
It is important to guarantee that the structure and header
of the data files is the same when reading the data into **kima**.

For each file, the first column is time in (Julian) days, 
second column is RV in m/s, and third column is RV uncertainty also in m/s.

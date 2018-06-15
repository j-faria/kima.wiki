**kima** fits Keplerian curves to a set of RV measurements.  
It does it very well (in our unbiased opinion :blush:), but that's all it does.

As such, the inputs to **kima** should be timeseries of RV measurements.  
A typical RV data file will have three columns

    time   RV   RVerror
    ...    ...  ...


These columns can be space (`␣`), TAB (`⇥`), or comma (`,`) separated.  
(you can even mix separators in the same file! but why would you?)  
The file can actually have more columns; **kima** will read the first 3.

Regarding units, the times should be in days.
The RVs and RV errors can either be given in m/s or in km/s,
but both should be in the same units.
In the `kima_setup.cpp` file, you'll need to set the units
as an option to the `load` function:

```c++
// either
Data::get_instance().load(datafile, "ms", 0);
// or
Data::get_instance().load(datafile, "kms", 0);
```


The third (optional) argument to the `load` function tell **kima**
how many lines to skip in the header of the file.
The default is 2.


---

In the future, **kima** might be able to use other kinds of data.
For example, we might want to model stellar activity indices,
or consider linear trends with some CCF profile indicators, for example.
These features are not currently implemented, 
but feel free to [contribute](https://github.com/j-faria/kima/wiki/Contribute)
to their development. Any help is greatly appreciated.

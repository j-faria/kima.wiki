**kima** sets a number of default priors 
in the `kima/src/default_priors.h` file.  
To use these priors, all you need to do is 

```c++
#include "default_priors.h"
```

in the `kima_setup.cpp` file.  
But sometimes (most times?) you will want to consider different priors
for some parameters.

_Note_: we don't recommend editing the `default_priors.h` file directly.


To change specific priors, we just need to re-define some variables 
in the `kima_setup.cpp` file.  
**The rule is:** priors that don't depend on the data can be set outside of the `RVmodel()` constructor and those that do depend on the data should be set inside the constructor.  
<!-- The syntax is slightly different in both cases. -->

For example, we can define

```c++

// define new prior for the extra white noise parameter, s
// the default one is ModifiedLogUniform(1, 99)
ModifiedLogUniform *Jprior = new ModifiedLogUniform(1, 2000);

RVmodel::RVmodel():fix(false),npmax(1)
{
    auto data = Data::get_instance();
    double ymin = data.get_y_min();
    double ymax = data.get_y_max();
    // can now use ymin and ymax in setting prior for vsys
    Cprior = new Uniform(ymin, ymax);
}
```

Note the differences in syntax between the assignments 
outside and inside the constructor.
This is a slightly annoying way to set up the priors, 
but it allows for the model to be completely specified 
within the `kima_setup.cpp` file. 



### Checking if the priors are correct

For any **kima** model, it's very easy to check
if the priors are set up correctly.  
In the `OPTIONS` file, set the maximum number of levels to 1,
and run the model as usual.
With this setting, DNest4 will sample directly from the priors.

The `kima-checkpriors` script is provided with the *pykima* package
to make histograms of the samples of each parameter.
Simply call it with the column of the parameter you want to check
(look inside `sample.txt` to see which one is which)

For example

    kima-checkpriors 1

might print

    Histogram of column 1: extra_sigma
    number of samples: 10000
    max value: 1999.744937
    min value: 0.000128

and display the histogram of the prior samples

<img src=https://image.ibb.co/bKtfEd/priorJ.png width="400">
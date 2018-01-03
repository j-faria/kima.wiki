**kima** sets a number of default priors in the `kima/src/default_priors.h` file.
To use these priors, all you need to do is 

```c++
#include "default_priors.h"
```

in the `kima_setup.cpp` file.  
But sometimes (most times?) you will want to consider different priors for some parameters

_Note_: we don't recommend you edit the `default_priors.h` file directly  

To change specific priors, you just need to re-define some variables in the `kima_setup.cpp` file.  
**The rule is:** priors that don't depend on the data can be set outside of the `RVmodel()` constructor and those that do depend on the data should be set inside the constructor.  

So, for example, we can define

```c++

// define new prior for the extra white noise parameter, s
ModifiedJeffreys *Jprior = new ModifiedJeffreys(1.0, 2000.);

RVmodel::RVmodel()
    :planets(5, 1, false, RVConditionalPrior())
    ,mu(Data::get_instance().N())
    ,C(Data::get_instance().N(), Data::get_instance().N())
{
    double ymin = Data::get_instance().get_y_min();
    double ymax = Data::get_instance().get_y_max();
    // can now use ymin and ymax in setting prior for vsys
    Cprior = new Uniform(ymin, ymax);
}
```

Note the differences in syntax between the assignments outside and inside the constructor.
This is a slightly annoying way to setup the priors, but it allows for the model to be completely specified within the `kima_setup.cpp` file. 

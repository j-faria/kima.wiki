
The rule is: priors that don't depend on the data can be set outside of the `RVmodel()` constructor and those that do depend on the data should be set inside the constructor.  




   The first one allows you to define new priors in case you don't want to use the ones defined in the _default_priors.h_ file, we don't recommend you to edit this file, and in case you need to redefine a given prior you can do it by just insert it in the first function on the _main.cpp_ file, e.g inserting something like `Cprior = new Uniform(-100, 100);`. In the _default_priors.h_ file you will find all the priors that you can redefine.

. By default, we include the file `default_priors.h` which contains the default forms for each of the priors. We recommend you don't edit `default_priors.h`, but instead change _main.cpp_ to reset some (or all) priors. 
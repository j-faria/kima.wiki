[![Build Status](https://travis-ci.org/j-faria/kima.svg?branch=master)](https://travis-ci.org/j-faria/kima)

![](https://github.com/j-faria/kima/raw/master/logo/kima.jpg)

## What is `kima`?

Kima is the name of a (really good!) 
[drink produced in Azores](http://www.edenazores.com/blogs/kima-a-drink-everyone-needs-to-try.html).  
And now, `kima` is also a package for the analysis of radial velocity (RV) data.


### Basics

`kima` fits Keplerian curves to a set of RV measurements.
We use the Diffusive Nested Sampling algorithm [(Brewer et al. 2011)](http://rdcu.be/ydnu)
to sample the posterior distribution of the model parameters.
Additionally, `kima` can calculate the fully marginalized likelihood (or evidence) of a model with `Np` Keplerians 
and also infer the _number_ of Keplerian signals detected in a given dataset.
For this latter task we use the methods proposed by 
[Brewer (2014)](https://arxiv.org/abs/1411.3921) and 
[Brewer & Donovan (2015)](https://doi.org/10.1093/mnras/stv199).



### Credit 


If you make use of this code, please cite the following paper:



    @article{kima,
        author = {{Faria}, J. F. and others,
        title = {Title},
        year = {2017},
        journal = {TBD},
        url = {TBD}
    }

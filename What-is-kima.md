<img src="https://github.com/j-faria/kima/raw/master/logo/logo.jpg" width="100"
     alt="Logo created by Solène Ulmer-Moll" align="left">

Kima is the name of a (really good!) 
[drink produced in Azores](http://www.edenazores.com/blogs/kima-a-drink-everyone-needs-to-try.html).  
And now, **kima** is also a package for the analysis of radial velocity (RV) data.
***

**kima** fits Keplerian curves to a set of RV measurements,
using the Diffusive Nested Sampling algorithm ([Brewer et al. 2011](http://rdcu.be/ydnu))
to sample the posterior distribution for the model parameters.
Additionally, **kima** can calculate the fully marginalized likelihood (or evidence) 
of a model with a given number of Keplerians 
and also _infer_ the number (Np) of Keplerian signals detected in a given dataset.
For this latter task, Np is a free parameter in the fit and is inferred using the methods proposed by 
[Brewer (2014)](https://arxiv.org/abs/1411.3921) and 
[Brewer & Donovan (2015)](https://doi.org/10.1093/mnras/stv199).


Cool, I want to [try it](https://github.com/j-faria/kima/wiki/Installation)!


### Credit 


If you make use of this code, please cite the following paper:

Faria et al., (2018).  
kima: Exoplanet detection in radial velocities.
Journal of Open Source Software, 3(26), 487  
https://doi.org/10.21105/joss.00487

    @article{kima,
       author = {Faria, J. P. and Santos, N. C. and Figueira, P. and Brewer, B. J.},
       title = {{kima}: Exoplanet detection in radial velocities},
       journal = {Journal of Open Source Software},
       year = 2018,
       volume = 3,
       number = 26,
       pages = 487,
       doi = {10.21105/joss.00487},
       url = {https://doi.org/10.21105/joss.00487}
    }

### Doesn't [insert code] do this already?

One can very easily find a large number of other packages 
(e.g. 
[radvel](https://github.com/California-Planet-Search/radvel), 
[exonailer](https://github.com/nespinoza/exonailer), 
[EXOFAST](https://github.com/jdeast/EXOFASTv2), 
[pyaneti](https://github.com/oscaribv/pyaneti), 
[ktransit](https://github.com/mrtommyb/ktransit),
[PyOrbit](https://github.com/LucaMalavolta/PyORBIT))
aimed at the analysis of RV data,
and which implement a subset of **kima**'s features or vice versa.
So, take the following into consideration:


**advantages**
- **kima** allows for the _number_ of Keplerian signals to be inferred _together_ with the other parameters
(to our knowledge no other open-source package except [Exoplanet](https://github.com/eggplantbren/Exoplanet), on which kima is based, allows for this)
- **kima** uses Diffusive Nested Sampling to sample the parameter posteriors, which means
  - it's less prone to "getting stuck" in local likelihood maxima
  - the sampling is still efficient in multimodal posteriors
  - the evidence is obtained from a single run
  - *no need for initial guesses* for the parameters (!)
- **kima** can easily use a correlated noise model (based on Gaussian processes) for stellar-induced signals
- **kima** is written in efficient and multi-threaded C++


**disadvantages**
- **kima** does **not** consider photometric (transit) lightcurves
- there are probably bugs :bug: lurking around, be careful and [contribute](https://github.com/j-faria/kima/issues) if you catch one!





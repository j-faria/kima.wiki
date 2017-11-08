![](https://github.com/j-faria/kima/raw/master/logo/kima.jpg)

## What is kima?

kima is a (really good!) [drink produced in Azores](http://www.edenazores.com/blogs/kima-a-drink-everyone-needs-to-try.html).  
And now, it's also a package for the analysis of radial velocity (RV) data.


### Basics

kima fits Keplerian curves to a set of RV measurements.
We use the Diffusive Nested Sampling algorithm proposed by Brewer et al. (2009) 
to sample the posterior distribution of the model parameters.
Additionally, kima can calculate the fully marginalized likelihood (or evidence) 
of a model with `Np` Keplerians and
also infer the _number_ of Keplerian signals detected in a given dataset.
For this latter task we use the method proposed by Brewer & Donovan (2016).

using the trans-dimensional 

from the MESA website:
The MESA Manifesto discusses the motivation for the MESA project, outlines a MESA code of conduct, and describes the establishment of a MESA Council. Before using MESA, you should read the manifesto document. Here’s a brief extract of some of the key points

Stellar evolution calculations remain a basic tool of broad impact for astrophysics. New observations constantly test the models, even in 1D. The continued demand requires the construction of a general, modern stellar evolution code that combines the following advantages:

Openness: anyone can download sources from the website.

Modularity: independent modules for physics and for numerical algorithms; the parts can be used stand-alone.

Wide Applicability: capable of calculating the evolution of stars in a wide range of environments.

Modern Techniques: advanced AMR, fully coupled solution for composition and abundances, mass loss and gain, etc.

Comprehensive Microphysics: up-to-date, wide-ranging, flexible, and independently useable microphysics modules.

Performance: runs well on a personal computer and makes effective use of parallelism with multi-core architectures.

Users are encouraged to add to the capabilities of MESA, which will remain a community resource. However, use of MESA requires adherence to the MESA code of conduct:

That all publications and presentations (research, educational, or outreach) deriving from the use of MESA acknowledge the MESA Instrument papers.

That user modifications and additions are given back to the community.

That users alert the MESA Council about their publications, either pre-release or at the time of publication.

That users make available in a timely fashion (e.g., online at the MESA website) all information needed for others to recreate their MESA results – “open know how” to match “open source.”

That users agree to help others learn MESA, giving back as the project progresses.
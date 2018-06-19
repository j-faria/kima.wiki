The outputs from a **kima** run are basic text files.

During a run, three files are continuously updated
- _levels.txt_
- _sample.txt_
- _sample_info.txt_

and the analysis of the results with the *pykima* package
creates another two
- _posterior_sample.txt_
- _weights.txt_



**important note**  
The complete output of a run is contained in the 
*levels.txt*, *sample.txt*, and *sample_info.txt* files.
If you delete or change one of these files,
it is impossible to recover the results.


Going into some details:

* _levels.txt_  
 contains information about the Diffusive Nested Sampling
 levels created during the run. 
 The first column is the enclosed prior mass 
 (usually denoted X), 
 in units of [nats](http://mathworld.wolfram.com/Nat.html).
 The second column contains the log likelihood of each level,
 and the third column gives a tiebreaker value for the levels.
 The forth column has the number of accepted proposals 
 in the MCMC, and the fifth column contains the total 
 number of proposals in each level.

* _sample.txt_  
 contains samples from the mixture of constrained distributions. 
It does not contain posterior samples! To get those, we need to assign weights to the samples
and this is done in a postprocessing step (see [Brewer, 2015](https://arxiv.org/abs/1411.3921)). 

* _sample_info.txt_ contains extra information about the samples from _sample.txt_. 
The first column is the level corresponding to that sample, 
the second column is the value of the log-likelihood for each sample, 
the third a likelihood tiebreaker, 
and the fourth column informs you o the thread the particle was in.

And now we're ready to [analyze the results](https://github.com/j-faria/kima/wiki/Analysis-of-results).

This file is the most important text file in the kima directory. From it you are able to determine several keys aspects of your MCMC, for a more careful explaination of DNest4 we recommend reading a article by [Brewer & Foreman-Mackey (2016)](https://arxiv.org/abs/1606.03757).

If you open the `OPTIONS` file by, for example, typing `gedit OPTIONS` in terminal while you're in the kima directory, you will find several parameters already predefined

```
1	# Number of particles
5000	# new level interval
1000	# save interval
500	# threadSteps - how many steps each thread should do independently before communication
0	# maximum number of levels
45	# Backtracking scale length (lambda in the paper)
70	# Strength of effect to force histogram to equal push. 0-10 is best. (beta in the paper)
10	# Maximum number of saves (0 = infinite)
```

The *number of particles* define, as given by the name, the number of particles that will explore the mixture of nested probability distributions. [Brewer & Foreman-Mackey (2016)](https://arxiv.org/abs/1606.03757) recommend that, for most of the problems, five is a reasonable value.

*new level interval* sets the interval on which DNest4 creates a new level. In our given example 5000 will mean that a new level will be created as soon as the 5000 MCMC steps have given 5000 likelihood that are above the current top level. The higher the value given, better is the expected result.

*save interval* sets the interval on which DNest4 saves a model on the output file `sample.txt`. [Brewer & Foreman-Mackey (2016)](https://arxiv.org/abs/1606.03757) says that a good default value to be the same value given to the *new level interval*.

*threadSteps* defines how many steps are required for a thread pool its information about the levels. [Brewer & Foreman-Mackey (2016)](https://arxiv.org/abs/1606.03757) recommend it should be a moderate value, with 100 being the suggested default value.

*maximum number of levels* as the name says, sets the maximum number of levels DNest4 will create, if set to 0 DNest4 will try to determine the maximum number of levels by itself.

*Backtracking scale length* is a scale length used in the mixture weights (see [Brewer et al. (2011)](https://doi.org/10.1007/s11222-010-9198-8) for a more detailed explanation on the weighting schemes). This controls how much the particles will retreat to a lower level when the levels are being built. Accordingly to [Brewer & Foreman-Mackey (2016)](https://arxiv.org/abs/1606.03757) higher values will be safer but increases the time on which new levels are made.

*Strength of effect to force histogram to equal push* controls the strength of enforcing the target weighting (see [Brewer et al. (2011)](https://doi.org/10.1007/s11222-010-9198-8)).

*Maximum number of saves* will set the length of a DNest4 run. It will set the number of saved particles in the `sample.txt` file, and if set to 0 it will run until it is manually terminated pressing `crtl + c` in the terminal.
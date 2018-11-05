
One of the most requested features to be included in **kima**
is the possibility to analyse RV data from multiple instruments.
We have been working on this for some time
and a working (albeit still alpha) version is now ready.


**Notes**  

- This feature should still be considered experimental
  and is only expected to be stable once **kima** v2.0 is released.

- Considering RVs from multiple instruments means 
  adding new offset parameters to the model. 
  As of now, all these parameters share the same prior.

- The additional white noise parameter (sometimes called *jitter* )
  is **shared between instruments**. 
  This is often (but not always) *not* what you want,
  so it will be corrected in the very near future.
  

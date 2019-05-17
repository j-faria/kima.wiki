# class `Data` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public int `[`index_fibers`](#classData_1ad98cc7b939137e1795f7bcbb89faf915) | 
`public bool `[`indicator_correlations`](#classData_1aafcbd74dc821d0ffd091ea508dd31bca) | 
`public int `[`number_indicators`](#classData_1a05606d838e6b12601fccc23b862493f1) | 
`public std::vector< char * > `[`indicator_names`](#classData_1a7ccf01b27bdb23925a56f8bbde821f49) | 
`public const char * `[`datafile`](#classData_1a520980a30e20884fa6844c0b2468bc6c) | 
`public std::vector< char * > `[`datafiles`](#classData_1ac746ccd3ee66616a5765e027689c201b) | 
`public const char * `[`dataunits`](#classData_1a611e2e56aa297f28fb13328b6ca941a0) | 
`public int `[`dataskip`](#classData_1aba08329b702025bfe01eea9092fcd2b9) | 
`public bool `[`datamulti`](#classData_1afb048bb14b68d6408cb54baa803fcf0b) | 
`public int `[`number_instruments`](#classData_1a1a4594854146e2b1a722714acbedc920) | 
`public  `[`Data`](#classData_1a51d806137473e32bc8e082f8beb3133a)`()` | 
`public void `[`load`](#classData_1af06b4053de5cc576f69ca63a750e387c)`(const char * filename,const char * units,int skip,const std::vector< char * > & indicators)` | Load RV data from a file.
`public void `[`load_multi`](#classData_1a20c66870259d099f24c72da41afaabe4)`(const char * filename,const char * units,int skip)` | Load RV data from a multi-instrument file.
`public void `[`load_multi`](#classData_1a144374e674c2bd8e33be71c6fc103cee)`(std::vector< char * > filenames,const char * units,int skip,const std::vector< char * > & indicators)` | 
`public inline int `[`N`](#classData_1a3d57e7972ccf310e19d3b73cac1c2a8c)`() const` | Get the number of RV points.
`public inline const std::vector< double > & `[`get_t`](#classData_1a1af0aef8fb43b7621e1786c796115dbf)`() const` | Get the array of times.
`public inline const std::vector< double > & `[`get_y`](#classData_1a471f388a61e83d75562144eef939f271)`() const` | Get the array of RVs.
`public inline const std::vector< double > & `[`get_sig`](#classData_1a1411121f21454afd60638512a0e710ae)`() const` | Get the array of errors.
`public inline double `[`get_t_min`](#classData_1a03b4b02cefe1da07a7b41a43dec8ffc9)`() const` | Get the mininum (starting) time.
`public inline double `[`get_t_max`](#classData_1a8a224199ec282fe8bf103e048ebd70b8)`() const` | Get the maximum (ending) time.
`public inline double `[`get_t_middle`](#classData_1a1bc70a060f952349caaf6bb8ae192dab)`() const` | Get the middle (average) time.
`public inline double `[`get_timespan`](#classData_1a0de5e92c9a3f69c88504b8bddca6f863)`() const` | Get the timespan.
`public inline double `[`get_y_min`](#classData_1a1bdc3c45d7e9ab4f5c9a00b2269ce9c6)`() const` | Get the mininum RV.
`public inline double `[`get_y_max`](#classData_1a0dc45f75fd723e17a9c750a970b4ab88)`() const` | Get the maximum RV.
`public inline double `[`get_RV_span`](#classData_1abf70b56a44966fc48b499e8d4d366a9a)`() const` | Get the RV span.
`public double `[`get_RV_var`](#classData_1a68d741cd0404274a16e75d4853829b4a)`() const` | Get the variance of the RVs.
`public inline double `[`get_RV_std`](#classData_1aa6ac7d942614402d076cb52243d974d3)`() const` | Get the standard deviation of the RVs.
`public double `[`get_adjusted_RV_span`](#classData_1aa51c76cf10d180ab15c7a1e9655df6f7)`() const` | Get the RV span, adjusted for multiple instruments.
`public double `[`get_adjusted_RV_var`](#classData_1a6dea6afffeb76777010f39f64de1f658)`() const` | Get the RV variance, adjusted for multiple instruments.
`public inline double `[`get_adjusted_RV_std`](#classData_1ad4facba47ee80f387f8dba1b08c21af8)`() const` | Get the RV standard deviation, adjusted for multiple instruments.
`public inline double `[`topslope`](#classData_1a7b26525a8b8ebbcdf89f7287bcdafd80)`() const` | Get the maximum slope allowed by the data.
`public inline const std::vector< std::vector< double > > & `[`get_actind`](#classData_1a31fe8720dd12397babca5ee9db33606e)`() const` | Get the array of activity indictators.
`public inline const std::vector< int > & `[`get_obsi`](#classData_1a8b7e1081ff43936e72d0521c5f917772)`() const` | Get the array of instrument identifiers.
`public inline int `[`Ninstruments`](#classData_1a84f42e58ba88797c0944b5620fd28e38)`() const` | Get the number of instruments.

## Members

#### `public int `[`index_fibers`](#classData_1ad98cc7b939137e1795f7bcbb89faf915) 

#### `public bool `[`indicator_correlations`](#classData_1aafcbd74dc821d0ffd091ea508dd31bca) 

#### `public int `[`number_indicators`](#classData_1a05606d838e6b12601fccc23b862493f1) 

#### `public std::vector< char * > `[`indicator_names`](#classData_1a7ccf01b27bdb23925a56f8bbde821f49) 

#### `public const char * `[`datafile`](#classData_1a520980a30e20884fa6844c0b2468bc6c) 

#### `public std::vector< char * > `[`datafiles`](#classData_1ac746ccd3ee66616a5765e027689c201b) 

#### `public const char * `[`dataunits`](#classData_1a611e2e56aa297f28fb13328b6ca941a0) 

#### `public int `[`dataskip`](#classData_1aba08329b702025bfe01eea9092fcd2b9) 

#### `public bool `[`datamulti`](#classData_1afb048bb14b68d6408cb54baa803fcf0b) 

#### `public int `[`number_instruments`](#classData_1a1a4594854146e2b1a722714acbedc920) 

#### `public  `[`Data`](#classData_1a51d806137473e32bc8e082f8beb3133a)`()` 

#### `public void `[`load`](#classData_1af06b4053de5cc576f69ca63a750e387c)`(const char * filename,const char * units,int skip,const std::vector< char * > & indicators)` 

Load RV data from a file.

Read a tab/space separated file with columns 
```cpp
time  vrad  error  
...   ...   ...
```

#### Parameters
* `filename` the name of the file 

* `units` units of the RVs and errors, either "kms" or "ms" 

* `skip` number of lines to skip in the beginning of the file (default = 2) 

* `indicators`

#### `public void `[`load_multi`](#classData_1a20c66870259d099f24c72da41afaabe4)`(const char * filename,const char * units,int skip)` 

Load RV data from a multi-instrument file.

Read a tab/space separated file with columns 
```cpp
time  vrad  error  obs
...   ...   ...    ...
```
 The `obs` column should be an integer identifying the instrument.

#### Parameters
* `filename` the name of the file 

* `units` units of the RVs and errors, either "kms" or "ms" 

* `skip` number of lines to skip in the beginning of the file (default = 2)

#### `public void `[`load_multi`](#classData_1a144374e674c2bd8e33be71c6fc103cee)`(std::vector< char * > filenames,const char * units,int skip,const std::vector< char * > & indicators)` 

#### `public inline int `[`N`](#classData_1a3d57e7972ccf310e19d3b73cac1c2a8c)`() const` 

Get the number of RV points.

#### Returns
int

#### `public inline const std::vector< double > & `[`get_t`](#classData_1a1af0aef8fb43b7621e1786c796115dbf)`() const` 

Get the array of times.

#### Returns
const std::vector<double>&

#### `public inline const std::vector< double > & `[`get_y`](#classData_1a471f388a61e83d75562144eef939f271)`() const` 

Get the array of RVs.

#### Returns
const std::vector<double>&

#### `public inline const std::vector< double > & `[`get_sig`](#classData_1a1411121f21454afd60638512a0e710ae)`() const` 

Get the array of errors.

#### Returns
const std::vector<double>&

#### `public inline double `[`get_t_min`](#classData_1a03b4b02cefe1da07a7b41a43dec8ffc9)`() const` 

Get the mininum (starting) time.

#### Returns
double

#### `public inline double `[`get_t_max`](#classData_1a8a224199ec282fe8bf103e048ebd70b8)`() const` 

Get the maximum (ending) time.

#### Returns
double

#### `public inline double `[`get_t_middle`](#classData_1a1bc70a060f952349caaf6bb8ae192dab)`() const` 

Get the middle (average) time.

#### Returns
double

#### `public inline double `[`get_timespan`](#classData_1a0de5e92c9a3f69c88504b8bddca6f863)`() const` 

Get the timespan.

#### Returns
double

#### `public inline double `[`get_y_min`](#classData_1a1bdc3c45d7e9ab4f5c9a00b2269ce9c6)`() const` 

Get the mininum RV.

#### Returns
double

#### `public inline double `[`get_y_max`](#classData_1a0dc45f75fd723e17a9c750a970b4ab88)`() const` 

Get the maximum RV.

#### Returns
double

#### `public inline double `[`get_RV_span`](#classData_1abf70b56a44966fc48b499e8d4d366a9a)`() const` 

Get the RV span.

#### Returns
double

#### `public double `[`get_RV_var`](#classData_1a68d741cd0404274a16e75d4853829b4a)`() const` 

Get the variance of the RVs.

#### Returns
double

#### `public inline double `[`get_RV_std`](#classData_1aa6ac7d942614402d076cb52243d974d3)`() const` 

Get the standard deviation of the RVs.

#### Returns
double

#### `public double `[`get_adjusted_RV_span`](#classData_1aa51c76cf10d180ab15c7a1e9655df6f7)`() const` 

Get the RV span, adjusted for multiple instruments.

#### Returns
double

#### `public double `[`get_adjusted_RV_var`](#classData_1a6dea6afffeb76777010f39f64de1f658)`() const` 

Get the RV variance, adjusted for multiple instruments.

#### Returns
double

#### `public inline double `[`get_adjusted_RV_std`](#classData_1ad4facba47ee80f387f8dba1b08c21af8)`() const` 

Get the RV standard deviation, adjusted for multiple instruments.

#### Returns
double

#### `public inline double `[`topslope`](#classData_1a7b26525a8b8ebbcdf89f7287bcdafd80)`() const` 

Get the maximum slope allowed by the data.

#### Returns
double

#### `public inline const std::vector< std::vector< double > > & `[`get_actind`](#classData_1a31fe8720dd12397babca5ee9db33606e)`() const` 

Get the array of activity indictators.

#### Returns
std::vector<std::vector<double>>&

#### `public inline const std::vector< int > & `[`get_obsi`](#classData_1a8b7e1081ff43936e72d0521c5f917772)`() const` 

Get the array of instrument identifiers.

#### Returns
std::vector<int>&

#### `public inline int `[`Ninstruments`](#classData_1a84f42e58ba88797c0944b5620fd28e38)`() const` 

Get the number of instruments.

#### Returns
int
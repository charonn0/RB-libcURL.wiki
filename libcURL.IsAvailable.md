#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).IsAvailable

##Method Signature
```vbnet
 Protected Function IsAvailable() As Boolean
```

##Return value
Returns `True` if libcURL is available at runtime. If libcURL (or a library it depends upon) is not available or does not meet the minimum version then this method returns `False`.

##Remarks
The minimum supported version of libcURL is [7.15.2](http://curl.haxx.se/mail/archive-2006-02/0081.html); the recommended minimum version is [7.21.7](http://curl.haxx.se/mail/lib-2011-06/0155.html). Versions prior to 7.21.7 will function with degraded features, but versions prior to 7.15.2 will not function properly at all. 

Features known to have been introduced after 7.15.2 are protected by calls to [libcURL.Version.IsAtLeast](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Version.IsAtLeast); a failed version check will raise an [exception](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLException) with error number `libcURL.Errors.FEATURE_UNAVAILABLE` when the feature is first accessed.

####Why 7.15.2?
Versions prior to 7.15.2 require that the global initialization and cleanup functions are called exactly once each. Later versions allow multiple calls, provided that for every initialization there is a matching cleanup.

This project aims to minimize the number of calls to these functions as much as possible, but it does not guarantee that they are called only once each. 

##See also
* [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[Version](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Version).[IsAtLeast](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Version.IsAtLeast)
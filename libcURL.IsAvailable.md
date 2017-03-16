# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).IsAvailable

## Method Signature
```vbnet
 Protected Function IsAvailable() As Boolean
```

## Return value
Returns `True` if libcURL is available at runtime. If libcURL (or a library it depends upon) is not available or does not meet the minimum version then this method returns `False`.

## Remarks
Versions before [7.21.7](http://curl.haxx.se/mail/lib-2011-06/0155.html) will function with degraded features. The **recommended minimum version** is [7.33.0](https://curl.haxx.se/changes.html#7_33_0).

Versions of libcURL before [7.15.2](http://curl.haxx.se/mail/archive-2006-02/0081.html) are not supported, and will raise a **PlatformNotSupportedException** when used just as though libcURL were not installed at all. Prior to this version, libcURL required that the global initialization and cleanup functions be called exactly once each. This project aims to minimize the number of calls to these functions, but it does not guarantee that they are called only once each.  

Features known to have been introduced after 7.15.2 are protected by calls to [libcURL.Version.IsAtLeast](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Version.IsAtLeast); a failed version check will raise a [**cURLException**](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLException) with error number `libcURL.Errors.FEATURE_UNAVAILABLE` when the feature is first accessed.

## See also
* [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[Version](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Version).[IsAtLeast](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Version.IsAtLeast)
# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).Constructor

## Method Signatures
```vbnet
 Sub Constructor()
 Sub Constructor(CopyOpts As libcURL.EasyHandle)
 'Sub Constructor(GlobalInitFlags As Integer = libcURL.CURL_GLOBAL_DEFAULT)
```

## Parameters
#### `Constructor(libcURL.EasyHandle)`

|Name|Type|Comment|
|----|----|-------|
|CopyOpts|EasyHandle|An existing EasyHandle that should be cloned.|

#### `Constructor(Integer)` Deprecated

|Name|Type|Comment|
|----|----|-------|
|GlobalInitFlags|Integer|Optional. A `CURL_GLOBAL_*` constant with which to initialize libcURL.|



## Remarks
Creates a new instance of an EasyHandle. Passing an EasyHandle to the constructor will [clone the passed instance](http://curl.haxx.se/libcurl/c/curl_easy_duphandle.html).

If libcURL is not available at runtime, a `PlatformNotSupportedException` will be raised.

## See also
* [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[InitCallbacks](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.InitCallbacks)
* [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[Instances](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.Instances)
* [cURLHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLHandle).[Constructor](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLHandle.Constructor)
* [curl_easy_init](http://curl.haxx.se/libcurl/c/curl_easy_init.html) in the libcURL documentation.
* [curl_easy_duphandle](http://curl.haxx.se/libcurl/c/curl_easy_duphandle.html) in the libcURL documentation.
# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).curlException

##Class Declaration
```vbnet
 Protected Class libcURL.curlException
 Inherits RuntimeException
```

##Remarks
This exception type will be raised if a required libcURL function call returns an error code. The `ErrorNumber` and `Message` properties will contain the error code and a message for that code, respectively. In addition to libcURL's error numbers, several additional error numbers might be encountered which originate from the wrapper. These are:

|Name|Number|Comment|
|----|------|-------|
|INIT_FAILED|`-3`|Unknown failure while constructing a libcURL handle. This error means that libcURL was unable to create the requested handle, and indicates a deep, dark problem.|
|FEATURE_UNAVAILABLE|`-4`|The requested feature is not available in the installed version of libcURL.|
|NOT_INITIALIZED|`-5`|libcURL has not yet been initialized.|
|CALL_LOOP_DETECTED|`-6`|[MultiHandle.PerformOnce](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle.PerformOnce) was called from an EasyHandle or MultiHandle event.|

##Methods
* [Constructor](https://github.com/charonn0/RB-libcURL/wiki/libcURL.curlException.Constructor)

##See also
* [libcURL.FormatError](https://github.com/charonn0/RB-libcURL/wiki/libcURL.FormatError)
* [libcURL.FormatMultiError](https://github.com/charonn0/RB-libcURL/wiki/libcURL.FormatMultiError)
* [libcURL.FormatShareError](https://github.com/charonn0/RB-libcURL/wiki/libcURL.FormatShareError)
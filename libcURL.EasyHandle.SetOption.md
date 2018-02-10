# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).SetOption

## Method Signature
```vbnet 
 Function SetOption(OptionNumber As Integer, NewValue As Variant) As Boolean
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|OptionNumber|Integer|A [cURL option number](https://curl.haxx.se/libcurl/c/curl_easy_setopt.html)|
|NewValue|Variant (see remarks)|The new value for the option|

## Return value
If the option was set this method returns `True`. If it returns `False` the option was not set and the curl error number is stored in [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[LastError](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLHandle.LastError).

## Remarks
Call this method with a curl option number and a value that is acceptable for that option. `SetOption` does not check that a value is valid for a particular option (except Nil,) however it does enforce type safety of the value and will raise an exception if an unsupported type is passed.

`NewValue` may be of one of the following datatypes: 
* `Nil` (if explicitly permitted for the `OptionNumber`)
* `Boolean`
* `Integer`
* `Ptr`
* `String`
* `MemoryBlock`
* `FolderItem`
* [`MultipartForm`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultipartForm)
* [`MIMEMessage`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MIMEMessage)
* [`ListPtr`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ListPtr)
* [`ShareHandle`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ShareHandle)
* A Delegate matching [`cURLIOCallback`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.cURLIOCallback), [`cURLCloseCallback`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.cURLCloseCallback), [`cURLDebugCallback`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.cURLDebugCallback), [`cURLOpenCallback`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.cURLOpenCallback), [`cURLProgressCallback`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.cURLProgressCallback), or [`cURLSSLInitCallback`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.cURLSSLInitCallback). 

These datatypes will be automatically marshaled into a `Ptr` before being passed to libcURL.

Setting an option value to an unsupported type will raise a **TypeMismatchException**.

Setting an option that does not allow `NULL` to `Nil` will raise a **NilObjectException**.

Use [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[SetOptionPtr](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.SetOptionPtr) to bypass automatic marshaling.

## See also
* [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[SetOptionPtr](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.SetOptionPtr)
* [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[Perform](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.Perform)
* [libcURL.Opts](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Opts)
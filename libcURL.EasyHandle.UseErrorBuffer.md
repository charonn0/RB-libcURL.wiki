# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).UseErrorBuffer

## Property Declaration
```vbnet
 Dim UseErrorBuffer As Boolean
```

## Remarks
Gets and [sets](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.SetOption) whether libcURL will write additional debug info to an application-provided buffer. By default this option is set to `False`.

If this option is enabled then the additional data will also be included in the error message of cURLExceptions when applicable.

Setting this option to `True` will clear any previous data from the error buffer.

## See also
* [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[ErrorBuffer](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.ErrorBuffer).
* [CURLOPT_ERRORBUFFER](http://curl.haxx.se/libcurl/c/CURLOPT_ERRORBUFFER.html) in the libcURL documentation.

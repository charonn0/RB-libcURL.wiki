# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).HeaderReceived

## Event Signature
```realbasic
 Event Sub HeaderReceived(HeaderLine As String)
```

## Remarks
This event handles the [CURLOPT_HEADERFUNCTION](http://curl.haxx.se/libcurl/c/CURLOPT_HEADERFUNCTION) callback. It is raised in response to libcURL invoking [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[HeaderCallback](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.HeaderCallback). _HeaderLine_ is the most recently processed header.
Not all supported protocols use headers.

## See also
* [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[curlHeader](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.curlHeader)
* [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[HeaderCallback](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.HeaderCallback)
* [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[curlHeaderCallback](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.curlHeaderCallback)
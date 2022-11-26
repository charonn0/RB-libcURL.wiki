# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).ErrorBuffer

## Method Signature
```realbasic
 Function ErrorBuffer() As String
```

## Remarks
Returns a copy of contents of the error buffer, or an empty string. The contents of this buffer will persist between transfers; it is NOT automatically cleared. To clear the buffer set [UseErrorBuffer](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.UseErrorBuffer) to `True` (even if it's already `True`)

## See also
* [CURLOPT_ERRORBUFFER](http://curl.haxx.se/libcurl/c/CURLOPT_ERRORBUFFER.html) in the libcurl documentation
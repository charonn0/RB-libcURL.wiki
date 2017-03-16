# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).SeekStream

## Event Signature
```vbnet
 Event Function SeekStream(Offset As Integer, Origin As Integer) As Boolean
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Offset|Integer|The distance, in bytes, from the `Origin`.|
|Origin|Integer|The point in the stream that `Offset` is relative to (See remarks.)|

## Return value
Return `True` to indicate that the seek operation succeeded. If you return `False`, libcURL is free to work around the problem if possible.

## Remarks
This event handles the [SEEKFUNCTION](http://curl.haxx.se/libcurl/c/CURLOPT_SEEKFUNCTION.html) callback. It is raised if libcURL wants to rewind or fast-forward the upload stream. 

The `Origin` parameter is the same as would be passed to the `fseek` or `lseek` functions of the C standard library. However, libcURL will only send `SEEK_SET`, indicating that the `origin` is the beginning of the stream. 

## See also
* [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[curlSeek](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.curlSeek)
* [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[SeekCallback](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.SeekCallback)
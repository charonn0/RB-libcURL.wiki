#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLItem](https://github.com/charonn0/RB-libcURL/wiki/cURLItem).SeekStream

##Event Signature
```vbnet
 Event Function SeekStream(Offset As Integer) As Boolean
```

##Parameters
|Name|Type|Comment|
|----|----|-------|
|Offset|Integer|The distance, in bytes, from the beginning of the stream.|

##Return value
Return `True` to indicate that the seek operation succeeded. If you return `False`, libcURL is free to work around the problem if possible.

##Notes
This event is raised if libcURL wants to rewind or fast-forward the upload stream. 

##See also
* [cURLItem._curlSeek](https://github.com/charonn0/RB-libcURL/wiki/cURLItem._curlSeek)
* [cURLItem.SeekCallback](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.SeekCallback)
* [SEEKFUNCTION](http://curl.haxx.se/libcurl/c/CURLOPT_SEEKFUNCTION.html) in the libcURL documentation.
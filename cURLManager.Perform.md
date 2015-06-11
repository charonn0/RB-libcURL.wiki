#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLManager](https://github.com/charonn0/RB-libcURL/wiki/cURLManager).Perform

##Method Signatures
```vbnet
 Sub Perform(URL As String, ReadFrom As Readable, WriteTo As Writeable)
 Function Perform(URL As String, ReadFrom As Readable, WriteTo As Writeable) As Boolean
```

##Parameters
|Name|Type|Comment|
|----|----|-------|
|URL|`String`|The [RFC 3986](http://tools.ietf.org/html/rfc3986) URI to operate upon.|
|ReadFrom|[`Readable`](http://docs.xojo.com/index.php/Readable)| Uploaded data (if any) will be read from this object.|
|WriteTo|[`Writeable`](http://docs.xojo.com/index.php/Writeable)|Optional. Downloaded data (if any) will be written to this object. If this parameter is `Nil` then use [GetDownloadedData](https://github.com/charonn0/RB-libcURL/wiki/cURLManager.GetDownloadedData).|

##Return value
The synchronous version of this method returns a Boolean indicating success.

##Notes
Adds the `EasyItem` to the `MultiItem` and then calls `MultiItem.Perform`. Synchronous transfers are performed on the calling thread; asynchronous transfers run on the event loop/main thread. 

`ReadFrom` and/or `WriteTo` may be Nil.

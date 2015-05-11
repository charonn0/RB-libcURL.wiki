#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLClient](https://github.com/charonn0/RB-libcURL/wiki/cURLClient).Get

##Method Signature
```vbnet
 Sub Get(URL As String, WriteTo As Writeable)
```

##Parameters
|Name|Type|Comment|
|----|----|-------|
|URL|`String`|The URL to get.|
|Timeout|`Integer`|The connection timeout, in seconds.|
|WriteTo|`Writeable`|An object which implements the `Writeable` interface.|

##Notes
_Asynchronously_ performs a retrieval using protocol-appropriate semantics (http `GET`, ftp `RETR`, etc.) 

The protocol is inferred from the `URL`; explicitly specify the protocol in the URL to avoid bad guesses. 

Downloaded data will be written to `WriteTo`, and then it will be passed to the `DownloadComplete` event.

#See also
* [cURLClient.DownloadComplete](https://github.com/charonn0/RB-libcURL/wiki/cURLClient.DownloadComplete)
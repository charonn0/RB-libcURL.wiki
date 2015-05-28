#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLClient](https://github.com/charonn0/RB-libcURL/wiki/cURLClient).Get

##Method Signatures
```vbnet
 Function Get(URL As String, WriteTo As Writeable = Nil) As Boolean
 Sub Get(URL As String, WriteTo As Writeable = Nil)
```
##Parameters
####`Get(URL, Writeable)`
|Name|Type|Comment|
|----|----|-------|
|URL|`String`|The URL to get.|
|WriteTo|`Writeable`|Optional. An object which implements the `Writeable` interface.|

##Return value
The synchronous version of this method returns a Boolean indicating success.

##Notes
Performs a retrieval using protocol-appropriate semantics (http `GET`, ftp `RETR`, etc.) 

The protocol is inferred from the `URL`; explicitly specify the protocol in the URL to avoid bad guesses. 

In asynchronous mode, you may optionally pass a `Writeable` object to receive downloaded data. In all modes, downloaded data can be retrieved with [GetDownloadedData](https://github.com/charonn0/RB-libcURL/wiki/cURLManager.GetDownloadedData). If no `Writeable` object is passed then the data is downloaded into memory.

#See also
* [cURLClient.Head](https://github.com/charonn0/RB-libcURL/wiki/cURLClient.Head)
* [cURLClient.Post](https://github.com/charonn0/RB-libcURL/wiki/cURLClient.Post)
* [cURLClient.Put](https://github.com/charonn0/RB-libcURL/wiki/cURLClient.Put)
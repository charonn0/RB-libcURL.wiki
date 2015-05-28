#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLClient](https://github.com/charonn0/RB-libcURL/wiki/cURLClient).Head

##Method Signatures
```vbnet
 Function Head(URL As String) As Boolean
 Sub Head(URL As String)
```
##Parameters
####`Get(URL, Writeable)`
|Name|Type|Comment|
|----|----|-------|
|URL|`String`|The URL to get headers for.|

##Return value
The synchronous version of this method returns a Boolean indicating success.

##Notes
Performs a header-only retrieval using protocol-appropriate semantics (http `GET`, ftp `RETR`, etc.) Once the transfer completes, you may access the headers by calling [cURLClient.GetResponseHeaders](https://github.com/charonn0/RB-libcURL/wiki/cURLManager.GetResponseHeaders).

#See also
* [cURLClient.Get](https://github.com/charonn0/RB-libcURL/wiki/cURLClient.Get)
* [cURLClient.Post](https://github.com/charonn0/RB-libcURL/wiki/cURLClient.Post)
* [cURLClient.Put](https://github.com/charonn0/RB-libcURL/wiki/cURLClient.Put)
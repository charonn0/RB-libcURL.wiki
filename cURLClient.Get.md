#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLClient](https://github.com/charonn0/RB-libcURL/wiki/cURLClient).Get

##Method Signatures
```vbnet
 Function Get(URL As String) As Boolean
 Sub Get(URL As String, WriteTo As Writeable)
```
##Parameters
####`Get(String) As Boolean`

|Name|Type|Comment|
|----|----|-------|
|URL|String|The URL to GET|

####`Get(URL, Writeable)`
|Name|Type|Comment|
|----|----|-------|
|URL|`String`|The URL to get.|
|WriteTo|`Writeable`|An object which implements the `Writeable` interface.|

##Return value
The synchronous version of this method returns a Boolean indicating success.

##Notes
Performs a retrieval using protocol-appropriate semantics (http `GET`, ftp `RETR`, etc.) 

The protocol is inferred from the `URL`; explicitly specify the protocol in the URL to avoid bad guesses. 

In asynchronous mode, Downloaded data will be written to `WriteTo`, and then it will be passed to the `DownloadComplete` event. In all modes, downloaded data can be retrieved with [GetDownloadedData](https://github.com/charonn0/RB-libcURL/wiki/cURLClient.GetDownloadedData).

#See also
* [cURLClient.DownloadComplete](https://github.com/charonn0/RB-libcURL/wiki/cURLClient.DownloadComplete)
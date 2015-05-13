#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/cURLClient).[cURLClient](https://github.com/charonn0/RB-libcURL/wiki/cURLClient).Put

##Method Signature
```vbnet
 Function Put(URL As String, ReadFrom As Readable) As Boolean
 Sub Put(URL As String, ReadFrom As Readable)
```

##Parameters
|Name|Type|Comment|
|----|----|-------|
|URL|`String`|The URL to get.|
|ReadFrom|`Readable`|An object which implements the `Readable` interface.|

##Return value
The synchronous version of this method returns a Boolean indicating success.

##Notes
Upload the stream represented by `ReadFrom` using protocol-appropriate semantics (http `PUT`, ftp `STOR`, etc.) 

The protocol is inferred from the `URL`; explicitly specify the protocol in the URL to avoid bad guesses. 

Uploaded data will be read from `ReadFrom` until `ReadFrom.EOF=True`, and then `ReadFrom` will be passed to the `UploadComplete` event.

#See also
* [cURLClient.UploadComplete](https://github.com/charonn0/RB-libcURL/wiki/cURLClient.UploadComplete)
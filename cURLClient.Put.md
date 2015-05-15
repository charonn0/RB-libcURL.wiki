#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/cURLClient).[cURLClient](https://github.com/charonn0/RB-libcURL/wiki/cURLClient).Put

##Method Signatures
```vbnet
 Sub Put(URL As String, Data As MemoryBlock)
 Function Put(URL As String, Data As MemoryBlock) As Boolean 
 Sub Put(URL As String, ReadFrom As Readable)
 Function Put(URL As String, ReadFrom As Readable) As Boolean

```

##Parameters
###`Put(String, MemoryBlock)`
|Name|Type|Comment|
|----|----|-------|
|URL|`String`|The URL to get.|
|Data|`MemoryBlock`|A MemoryBlock containing the entire upload.|


###`Put(String, Readable)`
|Name|Type|Comment|
|----|----|-------|
|URL|`String`|The URL to get.|
|ReadFrom|`Readable`|An object which implements the `Readable` interface.|


##Return value
The synchronous versions of this method return a Boolean indicating success.

##Notes
Upload the stream represented by `ReadFrom` or the data represented by `Data` using protocol-appropriate semantics (http `PUT`, ftp `STOR`, etc.) 

The protocol is inferred from the `URL`; explicitly specify the protocol in the URL to avoid bad guesses. 

#See also
* [cURLClient.UploadComplete](https://github.com/charonn0/RB-libcURL/wiki/cURLClient.UploadComplete)
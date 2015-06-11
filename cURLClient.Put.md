#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/cURLClient).[cURLClient](https://github.com/charonn0/RB-libcURL/wiki/cURLClient).Put

##Method Signatures
```vbnet
 Sub Put(URL As String, Data As MemoryBlock, WriteTo As Writeable = Nil)
 Function Put(URL As String, Data As MemoryBlock, WriteTo As Writeable = Nil) As Boolean 
 Sub Put(URL As String, ReadFrom As Readable, WriteTo As Writeable = Nil)
 Function Put(URL As String, ReadFrom As Readable, WriteTo As Writeable = Nil) As Boolean
```

##Parameters
###`Put(String, MemoryBlock, Writeable)`
|Name|Type|Comment|
|----|----|-------|
|URL|`String`|The [RFC 3986](http://tools.ietf.org/html/rfc3986) URI to get.|
|Data|`MemoryBlock`|A MemoryBlock containing the entire upload.|
|WriteTo|`Writeable`|Optional. An object which implements the `Writeable` interface. Downloaded data (if any) will be written to this object.|


###`Put(String, Readable, Writeable)`
|Name|Type|Comment|
|----|----|-------|
|URL|`String`|The [RFC 3986](http://tools.ietf.org/html/rfc3986) URI to get.|
|ReadFrom|`Readable`|An object which implements the `Readable` interface. Uploaded data (if any) will be read from this object.|
|WriteTo|`Writeable`|Optional. An object which implements the `Writeable` interface. Downloaded data (if any) will be written to this object.|


##Return value
The synchronous versions of this method return a Boolean indicating success.

##Notes
Upload the stream represented by `ReadFrom` or the data represented by `Data` using protocol-appropriate semantics (http `PUT`, ftp `STOR`, etc.) 

The protocol is inferred by libcURL; explicitly specify the protocol in the `URL` to avoid bad guesses. 

#See also
* [cURLClient.Get](https://github.com/charonn0/RB-libcURL/wiki/cURLClient.Get)
* [cURLClient.Head](https://github.com/charonn0/RB-libcURL/wiki/cURLClient.Head)
* [cURLClient.Post](https://github.com/charonn0/RB-libcURL/wiki/cURLClient.Post)
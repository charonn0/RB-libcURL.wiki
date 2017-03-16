# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).Put ([Deprecated](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLClient.Put))

## Method Signature
```vbnet
 Protected Function Put(File As FolderItem, URL As String, TimeOut As Integer, ByRef Headers As InternetHeaders, ByRef StatusCode As Integer, Username As String = "", Password As String = "") As MemoryBlock
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|File|`FolderItem`|The file to upload.|
|URL|`String`|The [RFC 3986](http://tools.ietf.org/html/rfc3986) URI to upload the file to.|
|Timeout|`Integer`|The connection timeout, in seconds.|
|Headers|`InternetHeaders`|Passed by reference, the headers (if any) that are received.|
|StatusCode|`Integer`|Passed by reference, the final status code of the transfer.|
|Username|`String`|Optional. If specified, the username to be used to complete the transfer.|
|Password|`String`|Optional. If specified, the password to be used to complete the transfer.|

## Return value
Returns a `MemoryBlock` containing any downloaded data.

## Remarks
This method has been deprecated in favor of [cURLClient.Put](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLClient.Put).

[_Synchronously_](https://github.com/charonn0/RB-libcURL/wiki/Synchronous-vs.-Asynchronous-methods) uploads the passed FolderItem using protocol-appropriate semantics (http `PUT`, ftp `STOR`, etc.) The protocol is inferred from the URL; explicitly specify the protocol in the URL to avoid bad guesses. The path part of the URL specifies the remote directory and file name to store the file under. 

Pass a connection `TimeOut` interval (in seconds), or 0 to wait forever.

Pass an `InternetHeaders` instance and an `Integer` by reference to contain the response headers (if any) and final result code (if any). `Headers` and `StatusCode` are mandatory and MUST NOT be Nil. Pass a `username` or `password` if a username and/or password will be required to complete the transfer. 

#See also
* [libcURL.Get](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Get)
* [libcURL.Post](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Post)
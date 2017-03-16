# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).Post ([Deprecated](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLClient.Post))


## Method Signature
```vbnet
 Protected Function Post(FormData As Dictionary, URL As String, TimeOut As Integer, ByRef Headers As InternetHeaders, ByRef StatusCode As Integer, Username As String = "", Password As String = "") As MemoryBlock
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|FormData|[`Dictionary`](http://docs.xojo.com/index.php/Dictionary)|An HTML form.|
|URL|`String`|The [RFC 3986](http://tools.ietf.org/html/rfc3986) URI to post.|
|Timeout|`Integer`|The connection timeout, in seconds.|
|Headers|`InternetHeaders`|Passed by reference, the headers (if any) that are received.|
|StatusCode|`Integer`|Passed by reference, the final status code of the transfer.|
|Username|`String`|Optional. If specified, the username to be used to complete the transfer.|
|Password|`String`|Optional. If specified, the password to be used to complete the transfer.|

## Return value
Returns a `MemoryBlock` containing any downloaded data.

## Remarks
This method has been deprecated in favor of [cURLClient.Post](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLClient.Post).

[_Synchronously_](https://github.com/charonn0/RB-libcURL/wiki/Synchronous-vs.-Asynchronous-methods) `POST` the passed `FormData` via HTTP(S) using multipart/form-data encoding. The `FormData` dictionary contains `NAME`:`VALUE` pairs comprising HTML form elements. `NAME` is a string containing the form-element name; `VALUE` may be a string or a FolderItem.

Pass a connection `TimeOut` interval (in seconds), or 0 to wait forever.

Pass an `InternetHeaders` instance and an `Integer` by reference to contain the response headers (if any) and final result code (if any). `Headers` and `StatusCode` are mandatory and MUST NOT be Nil. Pass a `username` or `password` if a username and/or password will be required to complete the transfer. 

#See also
* [libcURL.Get](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Get)
* [libcURL.Put](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Put)
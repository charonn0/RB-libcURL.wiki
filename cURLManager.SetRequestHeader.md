#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/cURLClient).[cURLManager](https://github.com/charonn0/RB-libcURL/wiki/cURLManager).SetRequestHeader

##Method Signature
```vbnet
 Function SetRequestHeader(Name As String, Value As String) As Boolean
```

##Parameters
|Name|Type|Comment|
|----|----|-------|
|Name|String|The header name. Pass an empty string to clear all previously set headers|
|Value|String|The header value. Pass an empty string to clear the named header|

##Return value
Returns `True` on success when adding, editing, or removing individual headers. When deleting all headers by passing an empty `Name`, this method returns `False` on success. 

##Remarks
Subsequent calls to this method will append the header to the previously set headers. Headers will persist from transfer to transfer.

##Syntax example
```vbnet
 Dim curl As New cURLClient
 Call curl.SetRequestHeader("X-Example-Header", "Example Value") ' sets a header
 Call curl.SetRequestHeader("Accept", "text/html") ' overrides the default Accept header
 Call curl.SetRequestHeader("X-Example-Header", "") ' clears a header by name
 Call curl.SetRequestHeader("", "") ' clears all headers and resets defaults
```

##See also
* [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[SetRequestHeader](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.SetRequestHeader)
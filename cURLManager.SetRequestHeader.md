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
Returns `True` if the operation succeeded.

##Notes
Subsequent calls to this method will append the header to the previously set headers. Headers will persist from transfer to transfer.

##Syntax example
```vbnet
 Dim curl As New cURLClient
 Call curl.SetRequestHeader("First", "Header") ' set header
 Call curl.SetRequestHeader("Second", "Header") ' append header
 Call curl.SetRequestHeader("First", "") ' clear header by name
 Call curl.SetRequestHeader("", "") ' clear all headers
```

##See also
* [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[SetRequestHeader](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.SetRequestHeader)
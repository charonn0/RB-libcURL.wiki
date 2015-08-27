#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLManager](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).SetRequestHeader

##Method Signature
```vbnet
 Function SetRequestHeader(Optional List As libcURL.ListPtr, Name As String, Value As String) As Boolean
```

##Parameters
|Name|Type|Comment|
|----|----|-------|
|List|[ListPtr](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ListPtr)|Optional. The return value from a previous call to this method|
|Name|String|The header name|
|Value|String|The header value. Pass an empty string to clear the header|

##Notes
Subsequent calls to this method will append the headers to the `List` parameter. You must maintain a reference to the `List` until it is no longer in use by libcURL. Pass the `List` reference back to this function when adding subsequent headers.

To clear all headers and free the `List`, pass an empty string as both the `Name` and `Value`.

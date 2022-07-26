# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[ResponseHeaderEngine](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ResponseHeaderEngine).GetHeaders

## Method Signature
```xojo
 Function GetHeaders(Name As String = "", Origin As libcURL.HeaderOriginType = libcURL.HeaderOriginType.Any, RequestIndex As Integer = -1) As libcURL.ResponseHeader()
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Name|String|Optional. The name of the headers to get.|
|Origin|[HeaderOriginType](https://github.com/charonn0/RB-libcURL/wiki/libcURL.HeaderOriginType)|Optional. The origin type of the headers to get.|
|RequestIndex|Integer|Optional. The request index of the headers to get.|

## Return value
An array of zero or more [ResponseHeader](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ResponseHeader) objects, representing the matching response headers.

## Remarks
Retrieves the response headers that matches all of the parameters. If a parameter is unspecified then all headers match it.
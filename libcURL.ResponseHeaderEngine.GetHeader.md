# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[ResponseHeaderEngine](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ResponseHeaderEngine).GetHeader

## Method Signature
```xojo
 Function GetHeader(Name As String, Index As Integer = 0, Origin As libcURL.HeaderOriginType = libcURL.HeaderOriginType.Any, RequestIndex As Integer = -1) As libcURL.ResponseHeader
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Name|String|The name of the header to get.|
|Index|Integer|Optional. There may be more than one header of the same name for a given transfer. This parameter specifies the index of the named header, 0 or higher.|
|Origin|[HeaderOriginType](https://github.com/charonn0/RB-libcURL/wiki/libcURL.HeaderOriginType)|Optional. The origin type of the header to get.|
|RequestIndex|Integer|Optional. The request index of the header to get.|

## Return value
An instance of the [ResponseHeader](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ResponseHeader) class representing the matching header, or `Nil` if no headers match.

## Remarks
Retrieves the response header that matches all of the parameters. If a parameter is unspecified then all headers match it. If there is more than one header that matches all the parameters, then specify the Index parameter to indicate which of these you want.
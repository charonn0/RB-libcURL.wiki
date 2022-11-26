# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[URLParser](https://github.com/charonn0/RB-libcURL/wiki/libcURL.URLParser).StringValue

## Method Signatures
```realbasic
 Function StringValue() As String
 Sub StringValue(Assigns FromString As String)
```

## Parameters
### `StringValue(Assigns String)`
|Name|Type|Comment|
|----|----|-------|
|FromString|`String`|The URL string to parse.|


## Return value
### `StringValue() As String`
The URL string.


## Remarks
Gets and sets the entire URL as a string. If the URL doesn't specify a scheme (`http:`, `ftp:`, etc.) then `http:` will be assumed if [AnyScheme](https://github.com/charonn0/RB-libcURL/wiki/libcURL.URLParser.AnyScheme) is `True`; otherwise an exception will be raised.

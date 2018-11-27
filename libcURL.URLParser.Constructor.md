# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[URLParser](https://github.com/charonn0/RB-libcURL/wiki/libcURL.URLParser).Constructor

## Method Signatures
```vbnet
 Sub Constructor(InitialURL As String = "", GlobalInitFlags As Integer = libcURL.CURL_GLOBAL_DEFAULT)
 Sub Constructor(CopyURL As libcURL.URLParser)
```

## Parameters
### `Constructor(String, Integer)`
|Name|Type|Comment|
|----|----|-------|
|InitialURL|`String`|Optional. If specified, the initial value of the URL.|
|GlobalInitFlags|Integer|Optional. A `CURL_GLOBAL*` constant with which to initialize libcURL.|

### `Constructor(URLParser)`
|Name|Type|Comment|
|----|----|-------|
|CopyURL|`URLParser`|An existing URLParser to duplicate.|

## Remarks
Constructs a new URLParser from the specified InitialURL, or by duplicating the specified URLParser instance.
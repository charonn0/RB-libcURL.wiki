# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[URLParser](https://github.com/charonn0/RB-libcURL/wiki/libcURL.URLParser).GetPartContent

## Method Signature
```vbnet
 Function GetPartContent(Part As libcURL.URLPart, Flags As Integer) As String
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Part|[URLPart](https://github.com/charonn0/RB-libcURL/wiki/libcURL.URLPart)|The part of the URL to read.|
|Flags|`Integer`|Feature flags (see remarks).|


## Return value
The contents of the requested URL part.


## Remarks
This method allows you specify custom options when reading a URL part (as opposed to using the class properties.)

`Flags` may be zero or more of the following class constants: `CURLU_DEFAULT_PORT`, `CURLU_DEFAULT_SCHEME`, `CURLU_NO_DEFAULT_PORT`, `CURLU_URLDECODE`, or `CURLU_NO_AUTHORITY`(libcurl 7.67.0 and newer). Refer to the [libcurl documentation](https://curl.haxx.se/libcurl/c/curl_url_get.html#FLAGS) for a description of these flags.

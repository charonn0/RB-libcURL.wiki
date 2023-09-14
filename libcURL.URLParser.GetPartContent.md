# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[URLParser](https://github.com/charonn0/RB-libcURL/wiki/libcURL.URLParser).GetPartContent

## Method Signature
```realbasic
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

The `Flags` parameter can be a bitmask of one or more parser flags. Refer to the [libcurl documentation](https://curl.se/libcurl/c/curl_url_get.html#FLAGS) for information about what flags are available and what they do.
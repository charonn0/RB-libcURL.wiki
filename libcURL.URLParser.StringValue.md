# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[URLParser](https://github.com/charonn0/RB-libcURL/wiki/libcURL.URLParser).StringValue

## Method Signatures
```realbasic
 Function StringValue(Optional Flags As Integer) As String
 Sub StringValue(Optional Flags As Integer, Assigns FromString As String)
```

## Parameters
### `StringValue(Integer, Assigns String)`
|Name|Type|Comment|
|----|----|-------|
|Flags|`Integer`|Optional. If specified, a bitmask of one or more parsing flags.|
|FromString|`String`|The URL string to parse.|

### `StringValue(Integer) As String`
|Name|Type|Comment|
|----|----|-------|
|Flags|`Integer`|Optional. If specified, a bitmask of one or more parsing flags.|

## Return value
### `StringValue(Integer) As String`
The URL string.


## Remarks
Gets and sets the entire URL as a string. If the URL doesn't specify a scheme (`http:`, `ftp:`, etc.) then `http:` will be assumed if [AnyScheme](https://github.com/charonn0/RB-libcURL/wiki/libcURL.URLParser.AnyScheme) is `True`; otherwise an exception will be raised.

The `Flags` parameter can be a bitmask of one or more parser flags. Refer to the libcurl documentation for information about what flags are available and what they do:

* [curl_url_get#FLAGS](https://curl.se/libcurl/c/curl_url_get.html#FLAGS) for retrieving a value
* [curl_url_set#FLAGS](https://curl.se/libcurl/c/curl_url_set.html#FLAGS) for assigning a value
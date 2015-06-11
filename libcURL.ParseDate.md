#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).ParseDate

##Method Signature
```vbnet
 Protected Function ParseDate(RawDate As String, ByRef Parsed As Date) As Boolean
```

##Parameters
|Name|Type|Comment|
|----|----|-------|
|RawDate|String|The [date string](http://curl.haxx.se/libcurl/c/curl_getdate.html#EXAMPLES) to parse|
|Parsed|[`Date`](http://docs.xojo.com/index.php/Date)|Passed by reference, the `Date` object to parse the `RawDate` into|

##Return value
Returns `True` if the date was parsed, otherwise returns False.

##Notes
Parses the passed date string into the referenced Date object. If parsing was successful, returns True and instantiates the passed date reference; else, returns false. Valid for dates on or before December 31, 2036 23:59:59 GMT

##See also
* [`curl_getdate` in the libcURL documentation](http://curl.haxx.se/libcurl/c/curl_getdate.html)
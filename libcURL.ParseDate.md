#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).ParseDate

##Method Signature
```vbnet
 Protected Function ParseDate(RawDate As String, ByRef Parsed As Date) As Boolean
```

##Parameters
|Name|Type|Comment|
|----|----|-------|
|RawDate|String|The date string to parse|
|Parsed|Date|Passed by reference, the Date object to parse the `RawDate` into|

##Return value
Parses the passed date string into the referenced Date object. If parsing was successful, returns True and instantiates the passed date reference; else, returns false. Valid for dates on or before December 31, 2036 23:59:59 GMT

##Notes
Calls [curl_easy_perform](http://curl.haxx.se/libcurl/c/curl_easy_perform.html). Pass an optional URL to automatically set the URL options, and/or an optional timeout period.

This method will block your application until it returns regardless of the thread context. REALbasic/Xojo threads are not pre-emptive and, for the purposes of libcURL, aren't considered threads at all. For this reason it is recommended that you specify a timeout period even if you don't specify a URL.

If you specify a timeout period, libcURL will abort the attempt if no connection is established before time expires. If a connection is aborted due to the timeout elapsing [cURLItem](https://github.com/charonn0/RB-libcURL/wiki/cURLItem).[LastError](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.LastError) will be `libcURL.Errors.TIMEOUT` (28). A timeout of zero means no timeout (wait forever) and is the default.

##See also
* [`curl_getdate` in the libcURL documentation](http://curl.haxx.se/libcurl/c/curl_getdate.html)
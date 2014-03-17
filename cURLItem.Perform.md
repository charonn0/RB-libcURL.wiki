#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLItem](https://github.com/charonn0/RB-libcURL/wiki/cURLItem).Perform

##Method Signature
    Function Perform(URL As String = "") As Boolean

##Parameters
|Name|Type|Comment|
|----|----|-------|
|URL|String|Optional. If specified, the [RFC 3986](http://tools.ietf.org/html/rfc3986) URI to operate on.|

##Return value
Returns `True` if the operation succeeded. Check [cURLItem](https://github.com/charonn0/RB-libcURL/wiki/cURLItem).[LastError](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.LastError) for the error number if this method returns `False`.

##Notes
Calls [curl_easy_perform](http://curl.haxx.se/libcurl/c/curl_easy_perform.html). Pass an optional URL to automatically set the URL options.

##See also
* [cURLItem.SetOption](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.SetOption)
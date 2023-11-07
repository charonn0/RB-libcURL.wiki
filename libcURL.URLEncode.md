# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).URLEncode

## Method Signature
```realbasic
 Protected Function URLEncode(Data As String, Optional EasyItem As libcURL.EasyHandle) As String
```
## Parameters
|Name|Type|Comment|
|----|----|-------|
|Data|String|The string to encode|
|EasyItem|[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle)|Optional. An easy handle to use|

## Return value
The encoded string.

## Remarks
This method provides access to the [curl_easy_escape](http://curl.haxx.se/libcurl/c/curl_easy_escape.html) function of libcURL; modern versions of REALbasic and Xojo provide the [EncodeURLComponent](https://documentation.xojo.com/api/text/encoding_text/encodeurlcomponent.html) method which should be preferred over this method.

`curl_easy_escape` needs a `curl_easy` handle to encode data. If EasyItem is not Nil, then the EasyItem is used; otherwise a new `EasyHandle` is constructed.

## Requirements
This function is available from libcurl-7.15.4. Calling this method in earlier versions will raise a [**cURLException**](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLException) with error number `libcURL.Errors.FEATURE_UNAVAILABLE` (`-4`).

## See also
* [URLDecode](https://github.com/charonn0/RB-libcURL/wiki/libcURL.URLDecode)
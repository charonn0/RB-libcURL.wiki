# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLClient).[cURLSession](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession).SetRequestMethod

## Method Signature
```realbasic
 Sub SetRequestMethod(RequestMethod As String)
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|RequestMethod|String|The literal method name to use in lieu of the default (e.g. `"TRACE"`)|

## Remarks
Overrides the request method used by libcurl. The behavior of this feature depends on which protocol is being used, and not all protocols are supported. Refer to the [libcurl documentation](http://curl.haxx.se/libcurl/c/CURLOPT_CUSTOMREQUEST.html#DESCRIPTION) for details. 

To reset the default method, pass the empty string (`""`).

## See also
* [HTTP TRACE example](https://github.com/charonn0/RB-libcURL/wiki/HTTP-TRACE-Example)
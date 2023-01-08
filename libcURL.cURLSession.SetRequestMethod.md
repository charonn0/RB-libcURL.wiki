# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLClient).[cURLSession](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession).SetRequestMethod

## Method Signature
```realbasic
 Function SetRequestMethod(RequestMethod As String) As Boolean
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|RequestMethod|String|The literal method name to use in lieu of the default (e.g. `TRACE`)|

## Return value
Returns `True` on success.

## Remarks
Overrides the request method used by libcurl. The behavior of this feature depends on which protocol is being used, and not all protocols are supported. Refer to the [libcurl documentation](http://curl.haxx.se/libcurl/c/CURLOPT_CUSTOMREQUEST.html#DESCRIPTION) for details. 

To reset the default method, pass the empty string (`""`).

## See also
* [HTTP TRACE example](https://github.com/charonn0/RB-libcURL/wiki/examples/protocols/HTTP-TRACE)
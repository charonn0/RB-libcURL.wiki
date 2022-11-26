# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLSession](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession).Error

## Event Signature
```realbasic
 Event Sub Error(cURLCode As Integer)
```
## Parameters
|Name|Type|Comment|
|----|----|-------|
|cURLCode|Integer|A curl_easy error code.|

## Remarks
The transfer failed due to an error of type [`cURLCode`](http://curl.haxx.se/libcurl/c/libcurl-errors.html).

By default this event will be raised for both runtime errors (e.g. a malformed URL) and server errors (e.g. `404 Not Found`). Server errors are indicated by cURLCode `CURLE_HTTP_RETURNED_ERROR` (22); use [cURLSession.LastStatusCode](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession.LastStatusCode) to determine what the server error code was. To treat server errors as successful transfers set [EasyHandle.FailOnServerError](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.FailOnServerError) to `False`.

To get extended error information [enable the error buffer](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.UseErrorBuffer) and/or [debug messages](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession.DebugMessage) before performing the transfer.


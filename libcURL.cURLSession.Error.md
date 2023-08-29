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

By default this event will be raised only for cURL errors (e.g. a malformed URL). Server errors (e.g. `404 Not Found`) are not considered an error unless the transfer was configured to [fail on server errors](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.FailOnServerError).

To get extended error information refer to the [error buffer](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.UseErrorBuffer) and/or [debug messages](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession.DebugMessage).


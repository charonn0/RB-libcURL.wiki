# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLManager](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager).Error

## Event Signature
```vbnet
 Event Sub Error(cURLCode As Integer)
```
## Parameters
|Name|Type|Comment|
|----|----|-------|
|cURLCode|Integer|A curl_easy error code.|

## Remarks
The transfer failed due to an error of type [`cURLCode`](http://curl.haxx.se/libcurl/c/libcurl-errors.html).


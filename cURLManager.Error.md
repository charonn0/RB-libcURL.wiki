#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLManager](https://github.com/charonn0/RB-libcURL/wiki/cURLManager).Error

##Event Signature
```vbnet
 Event Sub Error(cURLCode As Integer)
```
##Parameters
|Name|Type|Comment|
|----|----|-------|
|cURLCode|Integer|A curl_easy error code.|

##Notes
An error of type `cURLCode` occurred while attempting the operation.


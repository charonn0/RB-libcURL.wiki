# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[MultiHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle).GetInfo

## Method Signature
```realbasic
 Function GetInfo(InfoType As Integer) As Integer
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|InfoType|`Integer`|The info type to retrieve (see remarks).|

## Return value
Returns the requested info type.

## Remarks
This method is only available in libcurl 8.16.0 and newer.

Calls [curl_multi_get_offt](https://curl.se/libcurl/c/curl_multi_get_offt.html). If the operation succeeded then this method returns the requested information. If an error occurs then this method will return `0`. Check the LastError property to determine whether an error occured.

The `InfoType` parameter may be one of the following class constants:

* [CURLMINFO_XFERS_CURRENT](https://curl.se/libcurl/c/CURLMINFO_XFERS_CURRENT.html)
* [CURLMINFO_XFERS_RUNNING](https://curl.se/libcurl/c/CURLMINFO_XFERS_RUNNING.html)
* [CURLMINFO_XFERS_PENDING](https://curl.se/libcurl/c/CURLMINFO_XFERS_PENDING.html)
* [CURLMINFO_XFERS_DONE](https://curl.se/libcurl/c/CURLMINFO_XFERS_DONE.html)
* [CURLMINFO_XFERS_ADDED](https://curl.se/libcurl/c/CURLMINFO_XFERS_ADDED.html)

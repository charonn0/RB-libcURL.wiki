# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).Reset

## Method Signature
```realbasic
 Sub Reset()
```

## Remarks
Resets the EasyHandle to a pristine state. All options that were previously set will be cleared and returned to their default values. Existing connections, the Session ID cache, the DNS cache, cookies, and shares are not affected. 

It is not necessary to call this method between transfers. 

To return the EasyHandle to basic retrieval semantics without resetting all other options you may call the [ClearFormData](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.ClearFormData) method instead.

## See also
* [curl_easy_reset](http://curl.haxx.se/libcurl/c/curl_easy_reset.html) in the libcURL documentation
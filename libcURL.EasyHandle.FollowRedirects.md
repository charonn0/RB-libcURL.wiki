# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).FollowRedirects

## Property Declaration
```realbasic
 Dim FollowRedirects As Boolean
```

## Remarks
Gets and sets whether libcURL will follow HTTP redirection. If set to `True` then libcURL will automatically follow the `Location:` header, if present, in HTTP 3xx responses. If set to `False` (default) then redirects are not followed but the transfer is considered successful. 

This property has been superseded by the [FollowMode](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.FollowMode) option.

## See also
* [AutoReferer](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.AutoReferer)
* [CURLOPT_FOLLOWLOCATION](http://curl.haxx.se/libcurl/c/CURLOPT_FOLLOWLOCATION.html) in the libcURL documentation.

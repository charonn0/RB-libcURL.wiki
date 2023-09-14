# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).MaxRedirects

## Property Declaration
```realbasic
 Dim MaxRedirects As Integer
```

## Remarks
Gets and sets the maximum number of redirects to [follow automatically](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.FollowRedirects). In libcurl < 8.3.0 the default is `-1`, which means unlimited. In 8.3.0 and newer the default is `30`.

## See also
* [CURLOPT_MAXREDIRS](http://curl.haxx.se/libcurl/c/CURLOPT_MAXREDIRS.html) in the libcURL documentation.
# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).URL

## Property Declaration
```realbasic
 Dim URL As String
```

## Remarks
[Gets](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.GetInfo) the most recently used URL, or [sets](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.SetOption) the URL to be used next. 

Setter accepts URLs as curl would on the command line, allowing you to set the port, host, username and password, etc. simply by setting them in the URL passed to the setter. 

Getter returns the effective URL of the most recent transfer. This means the _final_ URL after all redirects, etc. have completed and may not correspond to the original URL. To retrieve the original URL use the [GetOption method](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.GetOption) and pass `libcURL.Opts.URL` as the option number.

## See also
* [CURLOPT_URL](http://curl.haxx.se/libcurl/c/CURLOPT_URL.html) in the libcURL documentation
* [CURLINFO_EFFECTIVE_URL](http://curl.haxx.se/libcurl/c/CURLINFO_EFFECTIVE_URL.html) in the libcURL documentation
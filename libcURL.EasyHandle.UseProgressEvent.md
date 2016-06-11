#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).UseProgressEvent

##Property Declaration
```vbnet
 Dim UseProgressEvent As Boolean
```

##Remarks
Gets and [sets](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.SetOption) whether libcURL will raise the [Progress](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.Progess) event. The Progress event might be called very frequently, so if you aren't handling it then you may see a performance boost by disabling the event entirely. This can be toggled on and off at any time. The default is `True`.

##See also
* [CURLOPT_NOPROGRESS](http://curl.haxx.se/libcurl/c/CURLOPT_NOPROGRESS.html) in the libcURL documentation.

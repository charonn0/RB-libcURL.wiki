# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).UploadLength

## Property Declaration
```realbasic
 Dim UploadLength As Int64 = -1
```

## Remarks
Get and sets the size of the upload if the next transfer is an upload. This is (usually) optional, and the effect of setting this property will vary, depending on which protocol is being used. The default is `-1`, which means unspecified.

## See also
* [CURLOPT_INFILESIZE](https://curl.haxx.se/libcurl/c/CURLOPT_INFILESIZE.html) and [CURLOPT_INFILESIZE_LARGE](https://curl.haxx.se/libcurl/c/CURLOPT_INFILESIZE_LARGE.html) in the libcURL documentation.
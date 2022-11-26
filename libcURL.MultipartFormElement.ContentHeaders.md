# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[MultipartFormElement](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultipartFormElement).ContentHeaders
## Property Declaration
```realbasic
 Dim ContentHeaders As ListPtr
```

## Remarks
A list of additional headers to be included with the form element. If no additional headers were [specified](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultipartForm.AddElement) then this property will be `Nil`

## See also
* [CURLFORM_CONTENTHEADER](https://curl.haxx.se/libcurl/c/curl_formadd.html#CURLFORMCONTENTHEADER) in the libcURL documentation
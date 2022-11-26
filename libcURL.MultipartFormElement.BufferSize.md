# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[MultipartFormElement](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultipartFormElement).BufferSize
## Property Declaration
```realbasic
 Dim BufferSize As Integer
```

## Remarks
If the form element's `Type` is `FormElementType.MemoryBlock`, then this property will return length of the buffer in bytes.

## See also
* [MultipartFormElement.Buffer](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultipartFormElement.Buffer) 
* [CURLFORM_BUFFERPTR](https://curl.haxx.se/libcurl/c/curl_formadd.html#CURLFORMBUFFERPTR) in the libcURL documentation
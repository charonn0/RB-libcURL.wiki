# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[MultipartFormElement](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultipartFormElement).Buffer
## Property Declaration
```realbasic
 Dim Buffer As MemoryBlock
```

## Remarks
If the form element's `Type` is `FormElementType.MemoryBlock`, then this property will return a pointer to the MemoryBlock being used. Otherwise, this property returns `Nil`.

## See also
* [MultipartFormElement.BufferSize](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultipartFormElement.BufferSize) 
* [CURLFORM_BUFFERPTR](https://curl.haxx.se/libcurl/c/curl_formadd.html#CURLFORMBUFFERPTR) in the libcURL documentation
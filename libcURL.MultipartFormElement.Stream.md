# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[MultipartFormElement](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultipartFormElement).Stream
## Property Declaration
```vbnet
 Dim Stream As Readable
```

## Remarks
Returns a reference to the `Readable` object from which the form element contents will be read when the form is actually posted to a server. If the element [Type](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultipartFormElement.Type) is not a `FormElementType.Stream` then this will be `Nil`.

## See also
* [CURLFORM_STREAM](https://curl.haxx.se/libcurl/c/curl_formadd.html#CURLFORMSTREAM) in the libcURL documentation
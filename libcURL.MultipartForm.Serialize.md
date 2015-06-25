#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[MultipartForm](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultipartForm).Serialize

##Method Signature
```vbnet
 Function Serialize() As String
```

##Return value
A serialized representation of the form.

##Notes
Serializes the form structure into a multipart/form-data string. The serialized form may be used with other HTTP libraries, including the built-in HTTPSocket.

##See also
* [curl_formget](http://curl.haxx.se/libcurl/c/curl_formget.html) in the libcURL documentation.
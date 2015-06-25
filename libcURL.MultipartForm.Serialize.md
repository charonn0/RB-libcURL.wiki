#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[MultipartForm](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultipartForm).Serialize

##Method Signature
```vbnet
 Function Serialize() As String
```

##Return value
A serialized representation of the form.

##Notes
Serializes the form structure into a multipart/form-data string. The serialized form may be used with other HTTP libraries, including the built-in HTTPSocket.

##Example
```vbnet
  Dim form As New libcURL.MultipartForm
  Call form.AddElement("username", "Bob")
  Call form.AddElement("password", "seekrit")
  Dim formdata As String = form.Serialize
```
After running, the contents of the `formdata` String will be:
```
  Content-Type: multipart/form-data; boundary=------------------------82a03fc80fa35c1c
  --------------------------82a03fc80fa35c1c
  Content-Disposition: form-data; name="username"
  
  Bob
  --------------------------82a03fc80fa35c1c
  Content-Disposition: form-data; name="password"
  
  seekrit
  --------------------------82a03fc80fa35c1c--
```
##See also
* [curl_formget](http://curl.haxx.se/libcurl/c/curl_formget.html) in the libcURL documentation.
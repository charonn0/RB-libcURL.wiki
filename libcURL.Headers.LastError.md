#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[Headers](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Headers).LastError

##Method Signature
```vbnet
 Function LastError() As Integer
```
##Return value
Returns the most recent libCURL error code for the Headers.

##Notes
Adds a single header line to the list of header lines. For example, the HTTP header `Connection: close` would be added like this:
```vbnet
   Dim curlHead As New libcURL.Headers
   curlHead.AddHeader("Connection", "close")
```


##See also
* [libcURL.FormatError](https://github.com/charonn0/RB-libcURL/wiki/libcURL.FormatError)
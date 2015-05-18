#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLHandle](https://github.com/charonn0/RB-libcURL/wiki/cURLHandle).LastError

##Method Signatures
```vbnet
 Function LastError() As Integer
 Protected Sub LastError(Assigns NewError As Integer)
```

##Notes
Gets and sets the most recent libcURL error code for the instance. The Setter method is only callable by subclasses.

##See also
* [libcURL.FormatError](https://github.com/charonn0/RB-libcURL/wiki/libcURL.FormatError)
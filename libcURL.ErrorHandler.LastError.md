#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[ErrorHandler](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ErrorHandler).LastError

##Method Signatures
```vbnet
 Function LastError() As Integer
 Sub LastError(Assigns NewError As Integer)
```

##Notes
Gets or sets the internal LastError number. All implementations of the setter method should be private methods.
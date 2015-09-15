#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[ListPtr](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ListPtr).Handle

##Method Signature
```vbnet
 Function Handle() As Integer
```

##Return value
Returns the pointer value of the first element in the list. If the list is empty this value will be `0`.

##Remarks
This value can be passed directly to libCURL.

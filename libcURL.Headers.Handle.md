#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[Headers](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Headers).Handle

##Method Signature
```vbnet
 Function Handle() As Ptr
```

##Return value
Returns a Ptr to the first element in the header list. 

##Notes
This value can be passed directly to libCURL when it expects a headers list (see e.g. [cURLItem](https://github.com/charonn0/RB-libcURL/wiki/cURLItem).[SetOption](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.SetOption))

#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[curl_slist](https://github.com/charonn0/RB-libcURL/wiki/libcURL.curl_slist).Handle

##Method Signature
```vbnet
 Function Handle() As Ptr
```

##Return value
Returns a Ptr to the first element in the list. 

##Notes
This value can be passed directly to libCURL when it expects a `curl_slist` (see e.g. [cURLItem](https://github.com/charonn0/RB-libcURL/wiki/cURLItem).[SetOption](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.SetOption))

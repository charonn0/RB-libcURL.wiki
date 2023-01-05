# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).HeaderCallback

## Callback Method Signature
```realbasic
 Private Shared Function HeaderCallback(char As Ptr, size As Integer, nmemb As Integer, UserData As Integer) As Integer
```

## Remarks
Do not call this method.

Called by libcURL. `UserData` is a key into [EasyHandle.Instances](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.Instances), which contains weak references to instances of `EasyHandle`. This callback locates the specific instance in `EasyHandle.Instances` and calls [EasyHandle.curlHeader](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.curlHeader)

## See also
* [EasyHandle.HeaderReceived](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.HeaderReceived)
* [EasyHandle.cURLIOCallback](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.cURLIOCallback)
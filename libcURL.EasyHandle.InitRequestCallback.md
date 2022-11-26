# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).InitRequestCallback

## Callback Method Signature
```realbasic
 Private Shared Function InitRequestCallback(UserData As Integer, PrimaryIP As Ptr, LocalIP As Ptr, PrimaryPort As Int32, LocalPort As Int32) As Integer
```

## Remarks
Do not call this method.

Called by libcURL. UserData is a key into EasyHandle.Instances, which contains weak references to instances of EasyHandle. This callback locates the specific instance in [EasyHandle.Instances](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.Instances) and calls [EasyHandle.curlInitRequest](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.curlInitRequest)

## See also
* [EasyHandle.RequestInitiated](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.RequestInitiated)

# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).curlInitRequest

## Method Signature
```realbasic
 Private Function curlInitRequest(PrimaryIP As MemoryBlock, LocalIP As MemoryBlock, PrimaryPort As Int32, LocalPort As Int32) As Integer
```

## Remarks
Do not call this method.

This method is called only by [EasyHandle.InitRequestCallback](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.InitRequestCallback). Raises the [EasyHandle.RequestInitiated](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.RequestInitiated) event.

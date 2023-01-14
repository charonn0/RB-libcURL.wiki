# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).cURLProgressCallback

## Method Signature
```realbasic
 Private Delegate Function cURLProgressCallback(UserData As Integer, dlTotal As Int64, dlNow As Int64, ulTotal As Int64, ulNow As Int64) As Integer
```

## Remarks
Used in [EasyHandle.SetOption](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.SetOption) to set callback functions.

## Implemented by
* [EasyHandle.ProgressCallback](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.ProgressCallback)

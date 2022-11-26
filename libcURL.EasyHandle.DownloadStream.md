# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).DownloadStream

## Property Declaration
```realbasic
 Dim DownloadStream As Writeable
```

## Remarks
Sets a `Writeable` object to which all downloaded data will be written. If this property is set (i.e. not Nil) then the [DataAvailable](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.DataAvailable) event will not be raised. 

You **must** explicitly set this property to `Nil` after closing the stream. Failing to do so will cause any subsequently received data to be _silently discarded_.

## See also
* [UploadStream](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.UploadStream)
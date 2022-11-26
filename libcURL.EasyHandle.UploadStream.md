# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).UploadStream

## Property Declaration
```realbasic
 Dim UploadStream As Readable
```

## Remarks
Sets a `Readable` object from which all uploaded data will be read. If this property is set (i.e. not Nil) then the [DataNeeded](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.DataNeeded) event will not be raised. 

You **must** explicitly set this property to `Nil` after closing the stream. Failing to do so will cause all upload attempts to **abort**.

## See also
* [DownloadStream](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.DownloadStream)
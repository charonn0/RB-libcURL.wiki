# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLClient).[cURLSession](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession).SetUploadData

## Method Signature
```realbasic
 Sub SetUploadData(UploadData As MemoryBlock)
```

## Remarks
Sets a `MemoryBlock` containing all data to be uploaded during the next transfer. If you pass a `Readable` object to any of the transfer methods (get, post, put, perform) then the data passed to this method will be discarded. 

Setting the upload data using this method is incompatible with using the [Put](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLClient.Put) transfer method of the [cURLClient](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLClient) subclass; call [cURLSession.Perform](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession.Perform) instead.

Once the transfer completes the `UploadData` is discarded; it does not persist between transfers.
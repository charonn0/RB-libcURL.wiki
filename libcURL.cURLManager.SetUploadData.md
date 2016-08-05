#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLClient).[cURLManager](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager).SetUploadData

##Method Signature
```vbnet
 Sub SetUploadData(UploadData As MemoryBlock)
```

##Remarks
Sets a `MemoryBlock` containing all data to be uploaded during the next transfer. If you pass a `Readable` object to any of the transfer methods (get, post, put, perform) then the data passed to this method will be discarded. 

Once the transfer completes the `UploadData` is discarded; it does not persist between transfers.
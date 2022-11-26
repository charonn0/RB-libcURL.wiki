# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLSession](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession).TransferComplete

## Event Signature
```realbasic
 Event Sub TransferComplete(BytesRead As Integer, BytesWritten As Integer)
```
## Parameters
|Name|Type|Comment|
|----|----|-------|
|BytesRead|Integer|The total number of bytes downloaded during the transfer.|
|BytesWritten|Integer|The total number of bytes uploaded during the transfer.|

## Remarks
The transfer operation has completed without a client-side error (e.g. invalid upload stream.) If the transfer was configured to [fail on server errors](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.FailOnServerError) (e.g. 404 Not Found) then this event also implies that the server successfully fulfilled the request.

## See also
* [IsTransferComplete](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession.IsTransferComplete)
* [Error](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession.Error) event
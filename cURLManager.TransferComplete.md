#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLClient](https://github.com/charonn0/RB-libcURL/wiki/cURLClient).Progress

##Event Signature
```vbnet
 Event Sub TransferComplete(BytesRead As Integer, BytesWritten As Integer)
```
##Parameters
|Name|Type|Comment|
|----|----|-------|
|BytesRead|Integer|The total number of bytes downloaded during the transfer.|
|BytesWritten|Integer|The total number of bytes uploaded during the transfer.|

##Notes
The transfer has completed, successfully or not.

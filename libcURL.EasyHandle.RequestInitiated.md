# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).RequestInitiated

## Event Signature
```realbasic
 Event Function RequestInitiated(RemoteIP As String, LocalIP As String, RemotePort As Integer, LocalPort As Integer) As Boolean
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|RemoteIP|String|The IP address of the remote host.|
|LocalIP|String|The IP address of the local network adapter being used.|
|RemotePort|Integer|The port number on the remote host.|
|LocalPort|Integer|The port number on the local network interface being used.|

## Return value
Return `True` to cancel the request.

## Remarks
This event handles the [PREREQFUNCTION ](http://curl.haxx.se/libcurl/c/CURLOPT_PREREQFUNCTION.html) callback. It is raised after the connection is established but before libcurl begins sending the request. If the request results in one or more redirects then this event is raised for each redirect as well.

## See also
* [EasyHandle.curlInitRequest](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.curlInitRequest)
* [EasyHandle.InitRequestCallback](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.InitRequestCallback)
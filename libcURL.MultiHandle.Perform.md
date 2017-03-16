# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[MultiHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle).Perform

## Method Signature
```vbnet
 Sub Perform()
```

## Remarks
Calling `MultiHandle.Perform` will activate a timer which calls [MultiHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle).[PerformOnce](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle.PerformOnce) on the multistack until
the last item is Removed from the stack. If the stack is not being processed, calling Perform will begin processing the stack. If the stack is already being processed calling Perform will update the PerformTimer period with libcURL's best estimate of an optimum interval. 

## See also
* [MultiHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle).[PerformOnce](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle.PerformOnce)
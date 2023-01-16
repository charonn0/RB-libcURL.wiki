# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[MultiHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle).Perform

## Method Signature
```realbasic
 Sub Perform()
```

## Remarks
Calling this method will activate a timer which calls [PerformOnce](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle.PerformOnce) on the `MultiHandle` until the last item is [removed](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle.RemoveTransfer). If the timer is not already running then calling this method starts it, otherwise calling this method will update the timer's period with libcURL's best estimate of an optimum interval. 

## See also
* [MultiHandle.PerformOnce](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle.PerformOnce)
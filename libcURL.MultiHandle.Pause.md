# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[MultiHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle).Pause

## Method Signature
```realbasic
 Sub Pause()
```

## Remarks
Pauses the timer that runs transfers on the main event loop. This has the effect of pausing all transfers withour removing them. Calling this method has no effect if you're using the [`PerformOnce`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle.PerformOnce) method to run transfers on a thread (just stop calling `PerformOnce` if you want to pause.)

# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLClient).[cURLSession](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession).EasyHandle

## Property declaration
```realbasic
 Dim EasyHandle As libcURL.EasyHandle
```
## Return value
Gets and sets the [`EasyHandle`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle) instance which will be/has been used to conduct transfers.

When setting a new value, event handlers will be added to certain `EasyHandle` events. If the event already has a handler then an exception will be raised, but it will be caught and handled. It is assumed that you know what you are doing and are handling those events yourself.
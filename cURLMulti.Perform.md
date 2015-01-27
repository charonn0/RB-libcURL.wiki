#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLMulti](https://github.com/charonn0/RB-libcURL/wiki/cURLMulti).Perform

##Method Signature
```vbnet
 Sub Perform()
```

##Notes
Calling `cURLMulti.Perform` will activate a timer which calls [cURLMulti.PerformOnce](https://github.com/charonn0/RB-libcURL/wiki/cURLMulti.PerformOnce) on the multistack until
the last item is Removed from the stack. If the stack is not being processed, calling Perform will begin processing the stack. If the stack is already being processed calling Perform will update the PerformTimer period with libcURL's best estimate of an optimum interval. 

See also:
* [cURLMulti.PerformOnce](https://github.com/charonn0/RB-libcURL/wiki/cURLMulti.PerformOnce)
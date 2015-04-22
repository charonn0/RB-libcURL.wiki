#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLShare](https://github.com/charonn0/RB-libcURL/wiki/cURLShare).Close

##Method Signature
```vbnet
 Sub Close() 
```
##Notes
Calls the overridden [cURLMulti.Close](https://github.com/charonn0/RB-libcURL/wiki/cURLMulti.Close) method, then cleans up the share.

Called automatically by the superclass destructor. 

##See also
* [`CURLOPT_SHARE`](http://curl.haxx.se/libcurl/c/CURLOPT_SHARE.html) in the libcURL documentation 
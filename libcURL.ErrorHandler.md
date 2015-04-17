# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).ErrorHandler

##Class Interface Declaration
```vbnet 
 Private Interface ErrorHandler
```

##Notes
This Interface is only accessible to code within the `libcURL` module. It allows code within the module (even other classes) to alter the internal `LastError` variable of an implementer object while preventing code from outside the module from tampering with things it oughtn't.

It also allows a [`cURLException`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLException) to be constructed from the implementer object.

##Methods
* [LastError](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ErrorHandler.LastError)

##Implemented by
* [cURLItem](https://github.com/charonn0/RB-libcURL/wiki/cURLItem)
* [cURLMulti](https://github.com/charonn0/RB-libcURL/wiki/cURLMulti)
* [Form](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Form)
* [cURL_slist](https://github.com/charonn0/RB-libcURL/wiki/libcURL.curl_slist)
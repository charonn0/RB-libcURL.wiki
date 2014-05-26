#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLItem](https://github.com/charonn0/RB-libcURL/wiki/cURLItem).Disconnected

##Event Signature
```vbnet
 Event Sub Disconnected()
```

##Notes
A socket created by libcURL has disconnected. For multi-connection protocols like FTP, this may not mean that the session has ended.

##See also
* [cURLItem.CloseCallback](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.CloseCallback)
* [cURLItem.curlClose](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.curlClose)
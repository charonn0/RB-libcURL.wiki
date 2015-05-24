#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLItem](https://github.com/charonn0/RB-libcURL/wiki/cURLItem).HeaderReceived

##Event Signature
```vbnet
 Event Sub HeaderReceived(HeadersLine As String)
```

##Notes
This event is raised in response to libcURL invoking [cURLItem.HeaderCallback](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.HeaderCallback). _HeaderLine_ is the most recently processed header.
Not all supported protocols use headers.

##See also
* [cURLItem._curlHeader](https://github.com/charonn0/RB-libcURL/wiki/cURLItem._curlHeader)
* [cURLItem.HeaderCallback](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.HeaderCallback)
* [cURLItem.curlHeaderCallback](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.curlHeaderCallback)
#Event [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLItem](https://github.com/charonn0/RB-libcURL/wiki/cURLItem).DataAvailable

##Event Signature
    Event Sub DataAvailable(NewData As String)

##Notes
This event is raised in response to libcURL invoking [cURLItem.WriteCallback](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.WriteCallback). _NewData _is the new data that is available. The new data is discarded once this event returns.

##See also
* [cURLItem.curlWrite](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.curlWrite)
* [cURLItem.WriteCallback](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.WriteCallback)
* [cURLItem.cURLWriteCallback](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.cURLWriteCallback)
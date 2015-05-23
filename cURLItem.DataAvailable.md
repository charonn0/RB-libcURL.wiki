#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLItem](https://github.com/charonn0/RB-libcURL/wiki/cURLItem).DataAvailable

##Event Signature
```vbnet
 Event Sub DataAvailable(NewData As String)
```

##Parameters
|Name|Type|Comment|
|----|----|-------|
|NewData|String|The data that is available.|

##Notes
This event is raised in response to libcURL invoking [cURLItem.WriteCallback](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.WriteCallback). The new data is _discarded_ once this event returns.

##See also
* [cURLItem.curlWrite](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.curlWrite)
* [cURLItem.WriteCallback](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.WriteCallback)
* [cURLItem.cURLCallback](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.cURLCallback)
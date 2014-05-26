# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).cURLMulti

##Class Declaration
```vbnet 
 Class libcURL.cURLMulti
```

##Notes
This class provides basic access to the curl_multi API. This class is not yet complete and is subject to revision.

Create a new instance, then use the [cURLMulti.AddInstance](https://github.com/charonn0/RB-libcURL/wiki/cURLMulti.AddInstance) method to add a cURLItem to be managed by the cURLMulti instance. Call [cURLMulti.SetOption](https://github.com/charonn0/RB-libcURL/wiki/cURLMulti.SetOption) to set curl_multi options for the cURLMulti instance. Once all options are set, call [cURLMulti.Perform](https://github.com/charonn0/RB-libcURL/wiki/cURLMulti.Perform) to begin processing the cURLItems managed by the cURLMulti instance.

##Event Definitions
* [cURLEvent](https://github.com/charonn0/RB-libcURL/wiki/cURLMulti.cURLEvent)

##Methods
* [AddInstance](https://github.com/charonn0/RB-libcURL/wiki/cURLMulti.AddInstance)
* [Close](https://github.com/charonn0/RB-libcURL/wiki/cURLMulti.Close)
* [Constructor](https://github.com/charonn0/RB-libcURL/wiki/cURLMulti.Constructor)
* [Destructor](https://github.com/charonn0/RB-libcURL/wiki/cURLMulti.Destructor)
* [Handle](https://github.com/charonn0/RB-libcURL/wiki/cURLMulti.Handle)
* [LastError](https://github.com/charonn0/RB-libcURL/wiki/cURLMulti.LastError)
* [NextMessage](https://github.com/charonn0/RB-libcURL/wiki/cURLMulti.NextMessage)
* [Perform](https://github.com/charonn0/RB-libcURL/wiki/cURLMulti.Perform)
* [RemoveInstance](https://github.com/charonn0/RB-libcURL/wiki/cURLMulti.RemoveInstance)
* [SetOption](https://github.com/charonn0/RB-libcURL/wiki/cURLMulti.SetOption)

##Properties
* [cURLHandles() As cURLItem](https://github.com/charonn0/RB-libcURL/wiki/cURLMulti.cURLHandles)

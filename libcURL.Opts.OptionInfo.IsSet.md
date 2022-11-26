# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[Opts](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Opts).[OptionInfo](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Opts.OptionInfo).IsSet

## Method Signature
```realbasic
 Function IsSet(Session As libcURL.EasyHandle) As Boolean
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Session|[`EasyHandle`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle)|The `EasyHandle` whose option you want to check.|

## Return value
Returns `True` if the option represented by this `OptionInfo` instance has been modified on the given instance of `EasyHandle`.


# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[Opts](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Opts).[OptionIterator](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Opts.OptionIterator).Constructor

## Method Signatures
```realbasic
 Sub Constructor()
 Sub Constructor(Session As libcURL.EasyHandle)
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Session|[`EasyHandle`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle)|The `EasyHandle` whose options you want to iterate over.|

## Remarks
When no `Session` parameter is used this class enumerates all known options. When `Session` is used this class enumerates all the options that have been set for the `Session`.
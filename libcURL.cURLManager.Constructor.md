# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLManager](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager).Constructor

## Method Signatures
```vbnet
 Sub Constructor()
 Sub Constructor(ExistingEasy As libcURL.EasyHandle) 
 Sub Constructor(CopyOpts As libcURL.cURLManager) '(Deprecated)
```

## Parameters
### `Constructor()`
Passing no parameters will create a brand-new instance with default values.

### `Constructor(ExistingEasy As libcURL.EasyHandle)`
|Name|Type|Comment|
|----|----|-------|
|ExistingEasy|`EasyHandle`|An instance of `EasyHandle` to be used directly (i.e. not duplicated)|

### `Constructor(CopyOpts As libcURL.cURLManager)` (Deprecated)
|Name|Type|Comment|
|----|----|-------|
|CopyOpts|`cURLManager`|An instance of `cURLManager` whose options should be copied. This method has been deprecated; to duplicate an instance of cURLManager, [duplicate](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.Constructor) its [EasyItem](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager.EasyItem) and pass the duplicate to `cURLManager.Constructor(EasyHandle)` instead.|

## Remarks
Creates a new instance of a cURLManager. If libcURL is not available at runtime, a `PlatformNotSupportedException` will be raised.

If you pass an instance of cURLManager then the new instance will clone its options.

If you pass an instance of EasyHandle then the new instance will take ownership of the EasyHandle and use it to conduct transfers.

In every case the cURManager will add handlers to all EasyHandle events except `DataAvailable`, `DataNeeded`, and `SeekStream`.
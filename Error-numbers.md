In addition to [libcURL's error codes](http://curl.haxx.se/libcurl/c/libcurl-errors.html), RB-libcURL defines several of its own error codes. These wrapper errors will always have a negative error number (to differentiate them from libcURL's positive numbers.)

|Error Name|Error Number|Comment|
|----------|------------|-------|
|`CURLE_OK`|`0`|No error|
|N/A|`-1`|Reserved/Unused|
|`NO_TARGET`|`-2`|Reserved/Unused|
|`INIT_FAILED`|`-3`|Unknown failure while creating a libcURL handle.|
|`FEATURE_UNAVAILABLE`|`-4`|A required feature is not available. libcURL may be too old, or it may have been compiled with the feature disabled.|
|`NOT_INITIALIZED`|`-5`|The object's constructor has not yet been called. This condition is possible because several classes implement an `Operator_Convert` method.|

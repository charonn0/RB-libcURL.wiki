# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).IsProtocolAvailable

## Method Signature
```realbasic
 Protected Function IsFeatureAvailable(Feature As libcURL.FeatureType) As Boolean
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Feature|[FeatureType](https://github.com/charonn0/RB-libcURL/wiki/libcURL.FeatureType)|The feature to query.|

## Return value
Returns `True` if libcURL is available and the requested feature is available.

## Example
This example checks to see whether libcURL was built with SSL/TLS support:

```realbasic
 Dim available As Boolean = libcURL.IsFeatureAvailable(libcURL.FeatureType.SSL)
```

## See also
* [libcURL.Version.FeatureList](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Version.FeatureList)
* [libcURL.Version.Features](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Version.Features)
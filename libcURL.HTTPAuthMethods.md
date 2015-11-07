# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).HTTPAuthMethods

##Class Declaration
```vbnet
 Public Class HTTPAuthMethods
```

##Remarks
This class represents a bitmask of available or permitted proxy authentication methods. Enabling or disabling an authentication method sets or clears the corresponding bit in the value returned from the Mask method.

You may pass this class directly to EasyHandle.SetOption.

##Methods
* [Constructor](https://github.com/charonn0/RB-libcURL/wiki/libcURL.HTTPAuthMethods.Constructor)
* [Mask](https://github.com/charonn0/RB-libcURL/wiki/libcURL.HTTPAuthMethods.Mask)
* [Operator_Convert](https://github.com/charonn0/RB-libcURL/wiki/libcURL.HTTPAuthMethods.Operator_Convert)
* [SetAll](https://github.com/charonn0/RB-libcURL/wiki/libcURL.HTTPAuthMethods.SetAll)
* [SetOnly](https://github.com/charonn0/RB-libcURL/wiki/libcURL.HTTPAuthMethods.SetOnly)
* [SetSafe](https://github.com/charonn0/RB-libcURL/wiki/libcURL.HTTPAuthMethods.SetSafe)

##Properties
* [Basic](https://github.com/charonn0/RB-libcURL/wiki/libcURL.HTTPAuthMethods.Basic)
* [Digest](https://github.com/charonn0/RB-libcURL/wiki/libcURL.HTTPAuthMethods.Digest)
* [Digest_IE](https://github.com/charonn0/RB-libcURL/wiki/libcURL.HTTPAuthMethods.Digest_IE)
* [Negotiate](https://github.com/charonn0/RB-libcURL/wiki/libcURL.HTTPAuthMethods.Negotiate)
* [NTLM](https://github.com/charonn0/RB-libcURL/wiki/libcURL.HTTPAuthMethods.NTLM)
* [NTLM_WB](https://github.com/charonn0/RB-libcURL/wiki/libcURL.HTTPAuthMethods.NTLM_WB)

##See also
* [ProxyEngine](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ProxyEngine).[GetAuthMethods](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ProxyEngine.GetAuthMethods)
* [ProxyEngine](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ProxyEngine).[SetAuthMethods](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ProxyEngine.SetAuthMethods)
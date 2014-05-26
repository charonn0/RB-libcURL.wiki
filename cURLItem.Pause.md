#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLItem](https://github.com/charonn0/RB-libcURL/wiki/cURLItem).Pause

##Method Signature
```vbnet
 Function Pause(PauseUpload As Boolean = True, PauseDownload As Boolean = True) As Boolean
```

##Notes
Pass _True_ for _PauseUpload_ and/or _PauseDownload_ to pause one or both. Pass _False_ for both paramethers to resume both.

If no error, returns _True_.
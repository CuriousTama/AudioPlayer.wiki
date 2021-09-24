This function X3DAUDIO_EMITTER use by sound class.

```c++
X3DAUDIO_EMITTER& getEmitter ();
```

### Parameters
  None.

### Return value
  Emitter struct, see x3daudio documentation.

### Notes
  This function is accessible via Define access,   
  use only if you know what you are doing.

### Usage

```c++
Sound sfx;
...

X3DAUDIO_EMITTER& emitter = sfx.getEmitter();
...
```

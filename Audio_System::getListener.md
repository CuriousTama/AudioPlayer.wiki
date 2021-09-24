This function X3DAUDIO_LISTENER use by Audio_System.

```c++
X3DAUDIO_LISTENER& getListener();
```

### Parameters
  None.

### Return value
  Listener struct, see x3daudio documentation.

### Notes
  This function is accessible via Define access,  
  use only if you know what you are doing.

### Usage

```c++
X3DAUDIO_LISTENER& listener = Audio_System::getListener();
...
```

This function get the X3DAUDIO_HANDLE used.

```c++
X3DAUDIO_HANDLE& getX3DAUDIO_Handle();
```

### Parameters
  None.

### Return value
  X3DAUDIO_HANDLE struct, see x3daudio documentation.

### Notes
  This function is accessible via Define access,  
  use only if you know what you are doing.  

### Usage

```c++
X3DAUDIO_HANDLE& x3dHandle = Audio_System::getX3DAUDIO_Handle();
...
```

This function get the listener top (normalized).

```c++
template <typename T = X3DAUDIO_VECTOR>
    const T getListenerTop();
```

### Parameters
  None.

### Return value
  Template type : vector3.

### Notes
  The template type need to be constructible (float x, float y, float z).  

### Usage

```c++
auto ListenerTop = Audio_System::getListenerTop();
// or 
auto ListenerTop = Audio_System::getListenerTop<CustomVector>();
...
```

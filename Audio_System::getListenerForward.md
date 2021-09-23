This function get the listener forward (normalized).

```c++
template <typename T = X3DAUDIO_VECTOR>
    const T getListenerForward();
```

### Parameters
  None.

### Return value
  Template type : vector3.

### Notes
  The template type need to be constructible (float x, float y, float z).  

### Usage

```c++
auto ListenerForward = Audio_System::getListenerForward();
// or 
auto ListenerForward = Audio_System::getListenerForward<CustomVector>();
...
```

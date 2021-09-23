This function get the listener position.

```c++
template <typename T = X3DAUDIO_VECTOR>
    const T getListenerPosition();
```

### Parameters
  None.

### Return value
  Template type : vector3.

### Notes
  The template type need to be constructible (float x, float y, float z).  

### Usage

```c++
auto ListenerPos = Audio_System::getListenerPosition();
// or 
auto ListenerPos = Audio_System::getListenerPosition<CustomVector>();
...
```

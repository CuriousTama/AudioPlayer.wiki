This function get the position of the emitter.

```c++
template <typename T = X3DAUDIO_VECTOR>
    T getPosition ();
```

### Parameters
  None.

### Return value
  Template type : vector3.

### Notes
  The template type need to be constructible (float x, float y, float z).

### Usage

```c++
Sound sfx;
...

auto EmitterPos = sfx.getPosition();
// or 
auto EmitterPos = sfx.getPosition<CustomVector>();
...
```

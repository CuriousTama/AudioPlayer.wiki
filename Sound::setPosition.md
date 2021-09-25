This function set the position of the emitter in 3D.

```c++
void setPosition (float x, float y, float z);
void setPosition (X3DAUDIO_VECTOR pos);
```

### Parameters
  x, y, z and pos : 3D coordinates. 

### Return value
  None.

### Notes
  X3DAUDIO_VECTOR is a 3D vector from X3DAudio.  

### Usage

```c++
Sound sfx;
sfx.setPosition(15.f, 0.f, 0.f);
...

```

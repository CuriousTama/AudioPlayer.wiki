This function set the position of the listener in 3D

```c++
void setListenerPosition (float x, float y, float z);
void setListenerPosition (X3DAUDIO_VECTOR pos);
```

### Parameters
  x, y, z and pos : 3D coordinates. 

### Return value
  None.

### Notes
  X3DAUDIO_VECTOR is a 3D vector from X3DAudio.  

### Usage

```c++
Audio_System::setListenerPosition(10.f, 10.f, 10.f);
...

```

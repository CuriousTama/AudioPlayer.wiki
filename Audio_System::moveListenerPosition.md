This function move the current 3D position of the listener by an offset.

```c++
void moveListenerPosition(float x, float y, float z);
void moveListenerPosition(X3DAUDIO_VECTOR pos);
```

### Parameters
  x, y, z and pos : 3D offset.

### Return value
  None.

### Notes
  X3DAUDIO_VECTOR is a 3D vector from X3DAudio.

### Usage

```c++
Audio_System::moveListenerPosition(10.f, 0.f, 0.f);
...
```

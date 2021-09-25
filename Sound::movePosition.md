This function move the current 3D position of the emitter by an offset.

```c++
void movePosition(float x, float y, float z);
void movePosition(X3DAUDIO_VECTOR pos);
```

### Parameters
  x, y, z and pos : 3D offset.

### Return value
  None.

### Notes
  X3DAUDIO_VECTOR is a 3D vector from X3DAudio.

### Usage

```c++
Sound sfx;
sfx.setPosition(15.f, 0.f, 0.f);
// the position is now 15, 0, 0. 
sfx.movePosition(2.f, 0.f, -1.f);
// the position is now 17, 0, -1. 
...
```

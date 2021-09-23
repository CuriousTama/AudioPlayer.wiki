This function change the listener Top.

```c++
void setListenerTop(float x, float y, float z);
void setListenerTop(X3DAUDIO_VECTOR top);
```

### Parameters
  x, y, z and top are 3D normalized coordinates.

### Return value
  None.

### Notes
  Listener Top must be orthonormal to Forward.  
  X3DAUDIO_VECTOR is a 3D vector from X3DAudio.  

  ![](https://github.com/Tama-sama/AudioPlayer/blob/main/WikiStuff/Orientation.jpg)

### Usage

```c++
// Let's admit actual Forward is {0.707f, 0.f, 0.707f}
Audio_System::setListenerTop(0.f, 1.f, 0.f);
...
```

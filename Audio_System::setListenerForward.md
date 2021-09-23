This function change the listener Forward.

```c++
void setListenerForward(float x, float y, float z);
void setListenerForward(X3DAUDIO_VECTOR forward);
```

### Parameters
  x, y, z and forward are 3D normalized coordinates.

### Return value
  None.

### Notes
  Listener Forward must be orthonormal to Top.  
  X3DAUDIO_VECTOR is a 3D vector from X3DAudio.  

  ![](https://github.com/Tama-sama/AudioPlayer/blob/main/WikiStuff/Orientation.jpg)

### Usage

```c++
// Let's admit actual Top is {0.f, 1.f, 0.f}
Audio_System::setListenerForward(0.707f, 0.f, 0.707f);
```

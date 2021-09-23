This function change the listener Orientation (Top and Forward).

```c++
void setListenerOrientation(X3DAUDIO_VECTOR forward, X3DAUDIO_VECTOR TopOfHead);
void setListenerOrientation(float f_x, float f_y, float f_z, X3DAUDIO_VECTOR TopOfHead);
void setListenerOrientation(X3DAUDIO_VECTOR forward, float t_x, float t_y, float t_z);
void setListenerOrientation(float f_x, float f_y, float f_z, float t_x, float t_y, float t_z);
```

### Parameters
  x, y, z, forward and TopOfHead are 3D normalized coordinates.

### Return value
  None.

### Notes
  Listener Forward must be orthonormal to Top.  
  X3DAUDIO_VECTOR is a 3D vector from X3DAudio.  

  ![](https://github.com/Tama-sama/AudioPlayer/blob/main/WikiStuff/Orientation.jpg)

### Usage

```c++
Audio_System::setListenerOrientation({1.f,0.f,0.f}, {0.f,1.f,0.f});
```

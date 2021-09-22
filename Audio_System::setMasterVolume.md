This function change the volume of the master mixer.

```c++
void setMasterVolume(float volume);
```

### Parameters
  volume : new volume to set.

### Return value
  None

### Notes
  The volume is clamped between 0.f and 100.f

### Usage

```c++
Audio_System::setMasterVolume(50.f));
...
```

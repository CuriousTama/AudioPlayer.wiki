This function change the volume of a sub-mixer.

```c++
void setSubMixerVolume(std::string MixerName, float volume);
```

### Parameters
  MixerName : Name of the sub-mixer to change volume.  
  volume : new volume to set.

### Return value
  None

### Notes
  The name given is automatically set to lowercase.  
  The volume is clamped between 0.f and 100.f.  
  If the name is "master" it change the master mixer volume.

### Usage

```c++
Audio_System::setSubMixerVolume("sfx", 50.f);
...
```

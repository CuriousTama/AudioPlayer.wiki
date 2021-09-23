This function get the volume of a sub-mixer.

```c++
float getSubMixerVolume(std::string MixerName);
```

### Parameters
  MixerName : Name of the  sub-mixer.

### Return value
  Volume of chosen mixer, 0.f if the sub-mixer don't exist. 

### Notes
  The name given is automatically set to lowercase.  
  Value returned is between 0.f and 100.f.  
  If the name is "master" it get the master mixer volume.

### Usage

```c++
float sfxVolume = Audio_System::getSubMixerVolume("sfx");
...
```

This function check if a sub-mixer exist.

```c++
bool SubMixerFind (std::string MixerName);
```

### Parameters
  MixerName : Name of the sub-mixer.

### Return value
  If found.

### Notes
  The name given is automatically set to lowercase.  
  "master" will return true. 

### Usage

```c++
if (Audio_System::SubMixerFind("sfx")) {
    ...
}
```

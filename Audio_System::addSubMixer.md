This function create a new sub-mixer if none of existing sub-mixer have the same name.

```c++
bool addSubMixer (std::string MixerName);
```

### Parameters
  MixerName : Name of the new sub-mixer, can't be "master" or a one already defined.

### Return value
  If successfully added.

### Notes
  The name given is automatically set to lowercase.  

### Usage

```c++
if (Audio_System::addSubMixer("sfx")) {
    ...
}
```

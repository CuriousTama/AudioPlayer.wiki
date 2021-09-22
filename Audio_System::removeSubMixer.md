This function remove a sub-mixer.

```c++
bool removeSubMixer (std::string MixerName);
```

### Parameters
  MixerName : Name of the sub-mixer to remove, can't be "master".

### Return value
  If successfully removed.

### Notes
  The name given is automatically set to lowercase. <br>
  If sounds playing with this sub-mixer they automatically change to master mixer.   

### Usage

```c++
if (Audio_System::removeSubMixer("sfx")) {
    ...
}
```

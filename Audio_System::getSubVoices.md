This function get the list of sub-mixers.

```c++
std::map<std::string, IXAudio2SubmixVoice*>& getSubVoices();
```

### Parameters
  None.

### Return value
  map of sub-mixers and there names.

### Notes
  This function is accessible via Define access,  
  use only if you know what you are doing.

### Usage

```c++
auto subMixers = Audio_System::getSubVoices();
...
```

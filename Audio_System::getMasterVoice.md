This function get the master mixer.

```c++
IXAudio2MasteringVoice* getMasterVoice();
```

### Parameters
  None.

### Return value
  Master mixer.

### Notes
  This function is accessible via Define access,  
  use only if you know what you are doing.

### Usage

```c++
IXAudio2MasteringVoice* masterMixer = Audio_System::getMasterVoice();
...
```

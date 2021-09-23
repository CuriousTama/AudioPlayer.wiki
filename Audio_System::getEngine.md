This function get the audio engine (IXAudio2).

```c++
IXAudio2* getEngine();
```

### Parameters
  None.

### Return value
  IXAudio2 engine.

### Notes
  This function is accessible via Define access,  
  use only if you know what you are doing.

### Usage

```c++
IXAudio2* xaudio = Audio_System::getEngine();
...
```

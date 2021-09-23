This function get master mixer details.

```c++
XAUDIO2_VOICE_DETAILS getVoiceDetails ();
```

### Parameters
  None.

### Return value
  XAUDIO2_VOICE_DETAILS struct of master mixer.

### Notes
  This function is accessible via Define access.

### Usage

```c++
auto masterDetail = Audio_System::getVoiceDetails();
...
```

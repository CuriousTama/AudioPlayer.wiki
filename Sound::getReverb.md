This function get the current reverb use by the sound.

```c++
std::variant<std::reference_wrapper<const XAUDIO2FX_REVERB_PARAMETERS>, std::reference_wrapper<const XAUDIO2FX_REVERB_I3DL2_PARAMETERS>>& getReverb();
```

### Parameters
  None.

### Return value
  Current reverb use.

### Notes
  This function is accessible via Define access,  
  use only if you know what you are doing.

### Usage

```c++
Sound sfx;
...

auto sfxReverb = sfx.getReverb();
...
```

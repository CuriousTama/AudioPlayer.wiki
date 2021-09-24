This function Change the reverb parameters of a sound.

```c++
void setReverb (const XAUDIO2FX_REVERB_I3DL2_PARAMETERS& rev);
void setReverb (const XAUDIO2FX_REVERB_PARAMETERS& rev);
```

### Parameters
  reverb to set, prefab reverb exist (Sound::Reverb) but you can do your own see Xaudio2fx documentation.

### Return value
  None.

### Notes
  Sound::Reverb::Default deactivate reverb.  

### Usage

```c++
Sound sfx;
...

sfx.setReverb(Sound::Reverb::Forest);
...
```

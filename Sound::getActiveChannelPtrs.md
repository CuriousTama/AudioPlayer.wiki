This function get all actives channels opened by this instance.

```c++
std::vector<std::reference_wrapper<class Channel>> getActiveChannelPtrs ();
```

### Parameters
  None.

### Return value
  vector of channels.

### Notes
  This function is accessible via Define access,  
  use only if you know what you are doing.

### Usage

```c++
Sound sfx;
...

auto sfxChannels = sfx.getActiveChannelPtrs();
...
```

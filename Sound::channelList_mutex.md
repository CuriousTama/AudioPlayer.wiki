This function get the mutex to use with Sound::getActiveChannelPtrs function.

```c++
std::mutex& channelList_mutex ();
```

### Parameters
  None.

### Return value
  Mutex used with Sound::getActiveChannelPtrs.

### Notes
  This function is accessible via Define access,  
  use only if you know what you are doing.

### Usage

```c++
Sound sfx;
...

std::lock_guard<std::mutex> lock(sfx.channelList_mutex());
...
```

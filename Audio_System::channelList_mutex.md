This function get the mutex to use with Audio_System::getActiveChannels function.

```c++
std::mutex& channelList_mutex ();
```

### Parameters
  None.

### Return value
  Mutex used with Audio_System::getActiveChannels.

### Notes
  This function is accessible via Define access,
  use only if you know what you are doing.

### Usage

```c++
std::lock_guard<std::mutex> lock(Audio_System::channelList_mutex());
...
```

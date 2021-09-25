This function set the first instance find in the sound to a current time.

```c++
template <class _Rep, class _Period>
void setAudioTime (const std::chrono::duration<_Rep, _Period>& _Rel_time)
```

### Parameters
  _Rel_time : time to set.

### Return value
  None.

### Notes
  Need to use chrono standard library chrono.  

### Usage

```c++
Sound MenuMusic;
...

MenuMusic.setAudioTime(std::chrono::seconds(10)); // seconds don't take floating point.
// or
MenuMusic.setAudioTime(std::chrono::milliseconds(1500)); // so use milliseconds (here 1.5 seconds)
...
```

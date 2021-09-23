This function get all actives channels.

```c++
std::map<std::string, std::vector<class std::unique_ptr<class Channel>>>& getActiveChannels ();
```

### Parameters
  None.

### Return value
  Map of channels with the name of the mixer they are affiliated.

### Notes
  This function is accessible via Define access,  
  use only if you know what you are doing.

### Usage

```c++
auto& allChannels = Audio_System::getActiveChannels();
...
```

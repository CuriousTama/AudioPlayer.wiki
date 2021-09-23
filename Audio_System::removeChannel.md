This function remove a channel from active one.
Use with high cautionnes.

```c++
void removeChannel (Channel& channel);
```

### Parameters
  channel to remove.

### Return value
  None.

### Notes
  This function is accessible via Define access,  
  use only if you know what you are doing.  
  Use with high cautionnes.  
  Once this function called, the channel put in argument will die.

### Usage

```c++
// get a channel with Audio_System::getActiveChannels and isolate it into "chan" variable.
Audio_System::removeChannel(var);
...
```

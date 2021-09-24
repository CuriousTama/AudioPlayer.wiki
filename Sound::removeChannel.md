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
Sound sfx;
... // get a channel and isolate it into "chan" variable.

sfx.removeChannel(chan);
...
```

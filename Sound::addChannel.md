This function add a channel into the list of active channels.

```c++
void addChannel (Channel& channel);
```

### Parameters
  Channel to add.

### Return value
  None.

### Notes
  This function is accessible via Define access,  
  use only if you know what you are doing.

### Usage

```c++
Sound sfx;
... // get a channel "chan" variable.

sfx.addChannel(chan);
...
```

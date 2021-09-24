This function get the "Buffer" class.

```c++
std::shared_ptr<FileProcessing> getFileProcessing ();
```

### Parameters
  None.

### Return value
  Buffer use by the sound class.

### Notes
  This function is accessible via Define access,  
  use only if you know what you are doing.

### Usage

```c++
Sound sfx;
...

auto sfxFileProcessing = sfx.getFileProcessing();
...
```

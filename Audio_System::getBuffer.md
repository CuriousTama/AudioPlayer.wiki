This function get all buffers loaded.
Those buffer are stocked for reuse if multiple sounds use the same file, if no sounds use it then it will be destroyed.

```c++
std::map<std::filesystem::path, std::shared_ptr<class FileProcessing>>& getBuffer();
```

### Parameters
  None.

### Return value
  Map of buffers with there paths.

### Notes
  This function is accessible via Define access,  
  use only if you know what you are doing.

### Usage

```c++
auto buffers = Audio_System::getBuffer();
...
```

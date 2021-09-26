This function load a sound from a file.

```c++
bool loadFromFile (const std::filesystem::path path);
```

### Parameters
  The path of the file to load.

### Return value
  If successfully loaded.

### Notes
  None.  

### Usage

```c++
Sound MenuMusic;
MenuMusic.loadFromFile("../Menu.ogg");
...
```

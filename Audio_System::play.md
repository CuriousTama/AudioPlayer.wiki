This function do the same thing that play function in sound class.

```c++
void play (class Sound& sound);
```

### Parameters
  sound : Sound you'd like to play.

### Return value
  None.

### Notes
  This function is accessible via Define access. 

### Usage

```c++
Sound sound("../sfx.wav");
Audio_System::play(sound);
...
```

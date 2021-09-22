This function get the current volume of the master mixer.

```c++
float getMasterVolume ();
```

### Parameters
  None

### Return value
  Volume of master mixer.

### Notes
  Value returned is between 0.f and 100.f.

### Usage

```c++
float MasterVolume = Audio_System::getMasterVolume();
...

```

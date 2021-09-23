This function set the default distance a sound emit.

```c++
void setDefaultMaxDistance(float maxDistance);
```

### Parameters
  maxDistance : new distance.

### Return value
  None.

### Notes
  If a sound is already created it's emit distance doesn't change automatically.  

### Usage

```c++
Audio_System::setDefaultMaxDistance(75.f);
...
```

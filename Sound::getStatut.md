This function get the current statut of the sound.

```c++
Sound::Statut getStatut();
```

### Parameters
  None.

### Return value
  not_ready   = no file loaded.  
  stopped      = no instance is playing.  
  paused     = instances exist but all are paused.  
  partially_paused = instances exist but some are paused.  
  playing     = instances exist but all are playing.  

### Notes
  None.  

### Usage

```c++
Sound sfx;
...

if (sfx.getStatut() == Sound::Statut::stopped) {
    sfx.play();
}
...
```

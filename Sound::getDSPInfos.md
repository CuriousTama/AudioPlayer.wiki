This function get the X3DAudio dsp settings struct.

```c++
X3DAUDIO_DSP_SETTINGS& getDSPInfos () const;
X3DAUDIO_DSP_SETTINGS& getDSPInfos ();
```

### Parameters
  None.

### Return value
  Dsp settings.

### Notes
  See X3DAudio for more informations.  
  The non const version is accessible via define access.  

### Usage

```c++
Sound MainMusic("../music1.ogg");
MainMusic.setPosition(12, 0, 0);
Emitter.play();

// get left and right ear ration (between 0.f and 1.f).
float leftEar  = Emitter.getDSPInfos().pMatrixCoefficients[0];
float RightEar = Emitter.getDSPInfos().pMatrixCoefficients[1];
...
```

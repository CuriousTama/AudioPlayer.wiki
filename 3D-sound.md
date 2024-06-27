### Set position of sound emitter
```c++
Sound sfx("../Sound/sfx1.wav");
sfx.enable3D(true);
sfx.setPosition(-10.f, 15.f, 0.f);
sfx.play()
```

### Move sound emitter
```c++
Sound sfx("../Sound/sfx1.wav");
sfx.enable3D(true);
sfx.setPosition(-10.f, 15.f, 0.f);
sfx.play()

sfx.movePosition(1.f, 0.f, 0.f);
```

### Set position of sound listener
```c++
Audio_System* audioSystem = Audio_System::getExistingInstance();
audioSystem->setListenerPosition(5.f, 15.f, 0.f);
```

### Move sound listener
```c++
Audio_System* audioSystem = Audio_System::getExistingInstance();
audioSystem->moveListenerPosition(1.f, 0.f, 0.f);
```
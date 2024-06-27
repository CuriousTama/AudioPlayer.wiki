Here we will create a new submixer and apply it to a sound.
```c++
Audio_System* audioSystem = Audio_System::getExistingInstance();
audioSystem->addSubMixer("CustomSubMixer");
audioSystem->setSubMixerVolume("CustomSubMixer", 50.f);

Sound sfx("../Sound/sfx1.wav");
sfx.setMixer("CustomSubMixer");
sfx.play()
```
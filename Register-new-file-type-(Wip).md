First create your reading logic (See FileProcessing_WAV, FileProcessing_OGG, FileProcessing_MP3 for references)
```c++
class FileProcessing_YOUREXTENSION : public FileProcessing
{
  ...
};
```

Then register it to the audio system : 
```c++
Audio_System* audioSystem = Audio_System::getExistingInstance();
audioSystem->getFileFactory().registerExtention<FileProcessing_YOUREXTENSION >(".YOUREXTENSION");
```
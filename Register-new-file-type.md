First create your reading logic (See FileProcessing_WAV, FileProcessing_OGG, FileProcessing_MP3 for references)
```c++
class FileProcessing_YOUREXTENSION : public FileProcessing
{
  public:
    virtual ~FileProcessing_YOUREXTENSION();

    bool load(const std::string& _path) override; // called when a sound is loaded to the audio system sound buffer
    bool onBufferEnd(Channel& channel) override; // called when current current buffer is finished (exemple for streaming is OGG and MP3, WAV are filly loaded in buffer)

    double getFileDuration() const override; // get sound duration
    double currentPlayTime(Channel& channel) const override; // get current position in the sound

    void setPlayTime(Channel& channel, double time) override; // set current position in the sound
};
```

Then register it to the audio system : 
```c++
Audio_System* audioSystem = Audio_System::getExistingInstance();
audioSystem->getFileFactory().registerExtension<FileProcessing_YOUREXTENSION >(".YOUREXTENSION");
```
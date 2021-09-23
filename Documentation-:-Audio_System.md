## Audio_System

<div><big><pre>

   [~Audio_System]() ();
    - Destructor

   bool  [addSubMixer](https://github.com/Tama-sama/AudioPlayer/wiki/Audio_System::addSubMixer) (std::string MixerName);
    - Add a new sub-mixer.

   bool  [removeSubMixer](https://github.com/Tama-sama/AudioPlayer/wiki/Audio_System::removeSubMixer) (std::string MixerName);
    - Remove a sub-mixer.

   bool  [SubMixerFind](https://github.com/Tama-sama/AudioPlayer/wiki/Audio_System::SubMixerFind) (std::string MixerName);
    - check if sub-mixer exist.
 
   void  [setMasterVolume](https://github.com/Tama-sama/AudioPlayer/wiki/Audio_System::setMasterVolume) (float volume);
    - Set the volume of the master Mixer.

   float [getMasterVolume](https://github.com/Tama-sama/AudioPlayer/wiki/Audio_System::getMasterVolume) ();
    - Get the volume of the master Mixer.

   void  [setSubMixerVolume](https://github.com/Tama-sama/AudioPlayer/wiki/Audio_System::setSubMixerVolume) (std::string MixerName, float volume);
    - Set the volume of a sub-mixer.

   float [getSubMixerVolume](https://github.com/Tama-sama/AudioPlayer/wiki/Audio_System::getSubMixerVolume) (std::string MixerName);
    - Get the volume of a sub-mixer.

   void  [setListenerPosition](https://github.com/Tama-sama/AudioPlayer/wiki/Audio_System::setListenerPosition) (float x, float y, float z);
   void  [setListenerPosition](https://github.com/Tama-sama/AudioPlayer/wiki/Audio_System::setListenerPosition) (X3DAUDIO_VECTOR pos);
    - Set 3D position of the listener.

   void  [moveListenerPosition](https://github.com/Tama-sama/AudioPlayer/wiki/Audio_System::moveListenerPosition) (float x, float y, float z);
   void  [moveListenerPosition](https://github.com/Tama-sama/AudioPlayer/wiki/Audio_System::moveListenerPosition) (X3DAUDIO_VECTOR pos);
    - Move 3D position of the listener.

   void  [setListenerForward](https://github.com/Tama-sama/AudioPlayer/wiki/Audio_System::setListenerForward) (float x, float y, float z);
   void  [setListenerForward](https://github.com/Tama-sama/AudioPlayer/wiki/Audio_System::setListenerForward) (X3DAUDIO_VECTOR forward);
    - Set the listener Forward(Orientation).

   void  [setListenerTop](https://github.com/Tama-sama/AudioPlayer/wiki/Audio_System::setListenerTop) (float x, float y, float z);
   void  [setListenerTop](https://github.com/Tama-sama/AudioPlayer/wiki/Audio_System::setListenerTop) (X3DAUDIO_VECTOR top);
    - Set the listener top(Orientation).

   void  [setListenerOrientation](https://github.com/Tama-sama/AudioPlayer/wiki/Audio_System::setListenerOrientation) (X3DAUDIO_VECTOR forward, X3DAUDIO_VECTOR TopOfHead);
   void  [setListenerOrientation](https://github.com/Tama-sama/AudioPlayer/wiki/Audio_System::setListenerOrientation) (float f_x, float f_y, float f_z, X3DAUDIO_VECTOR TopOfHead);
   void  [setListenerOrientation](https://github.com/Tama-sama/AudioPlayer/wiki/Audio_System::setListenerOrientation) (X3DAUDIO_VECTOR forward, float t_x, float t_y, float t_z);
   void  [setListenerOrientation](https://github.com/Tama-sama/AudioPlayer/wiki/Audio_System::setListenerOrientation) (float f_x, float f_y, float f_z, float t_x, float t_y, float t_z);
    - Set the listener Orientation.

   T     [getListenerPosition](https://github.com/Tama-sama/AudioPlayer/wiki/Audio_System::getListenerPosition) ();
    - Give the listener position, x, y, z.

   T     [getListenerForward](https://github.com/Tama-sama/AudioPlayer/wiki/Audio_System::getListenerForward) ();
    - Give the listener Forward(Orientation), x, y, z.

   T     [getListenerTop](https://github.com/Tama-sama/AudioPlayer/wiki/Audio_System::getListenerTop) ();
    - Give the listener Top(Orientation), x, y, z.

   void  [setDefaultMaxDistance](https://github.com/Tama-sama/AudioPlayer/wiki/Audio_System::setDefaultMaxDistance) (float maxDistance);
    - Set the listener Max hearing distance.

   float [getDefaultMaxDistance](https://github.com/Tama-sama/AudioPlayer/wiki/Audio_System::getDefaultMaxDistance) ();
    - Give the listener Max hearing distance.
</pre></big></div>


### with Define access

<div><big><pre>

std::map<std::filesystem::path, std::shared_ptr<class FileProcessing>>& [getBuffer](https://github.com/Tama-sama/AudioPlayer/wiki/Audio_System::getBuffer) ();
    - Get path and FileProcessing.

std::map<std::string, IXAudio2SubmixVoice*>& [getSubVoices](https://github.com/Tama-sama/AudioPlayer/wiki/Audio_System::getSubVoices) ();
    - Get sub-mixer name and sub-mixer struct.

IXAudio2* [getEngine](https://github.com/Tama-sama/AudioPlayer/wiki/Audio_System::getEngine) ();
    - Get IXAudio2 engine.

IXAudio2MasteringVoice* [getMasterVoice](https://github.com/Tama-sama/AudioPlayer/wiki/Audio_System::getMasterVoice) ();
    - Get Master voice.

X3DAUDIO_HANDLE& [getX3DAUDIO_Handle](https://github.com/Tama-sama/AudioPlayer/wiki/Audio_System::getX3DAUDIO_Handle) ();
    - Get X3DAUDIO Handle.

X3DAUDIO_LISTENER& [getListener](https://github.com/Tama-sama/AudioPlayer/wiki/Audio_System::getListener) ();
    - Get Listener struct.

void [removeChannel](https://github.com/Tama-sama/AudioPlayer/wiki/Audio_System::removeChannel) (Channel& channel);
    - Remove a channel.

XAUDIO2_VOICE_DETAILS [getVoiceDetails](https://github.com/Tama-sama/AudioPlayer/wiki/Audio_System::getVoiceDetails) ();
    - Get master voice details.

void [updateBuffersLife](https://github.com/Tama-sama/AudioPlayer/wiki/Audio_System::updateBuffersLife) ();
    - Erase buffers if unused.

void [play](https://github.com/Tama-sama/AudioPlayer/wiki/Audio_System::play) (class Sound& sound);
    - Add and play a new channel of a sound.

std::map<std::string, std::vector<class std::unique_ptr< class Channel>>>& [getActiveChannels](https://github.com/Tama-sama/AudioPlayer/wiki/Audio_System::getActiveChannels) ();
    - Get all actives channels.

std::mutex& [channelList_mutex](https://github.com/Tama-sama/AudioPlayer/wiki/Audio_System::channelList_mutex) ();
    - Get mutex for getActiveChannels.
</pre></big></div>
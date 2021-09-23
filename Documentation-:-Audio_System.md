## Audio_System

<div><big><pre>

   [~Audio_System]() ();
    - Destructor

   bool  [addSubMixer]() (std::string MixerName);
    - Add a new sub-mixer.

   bool  [removeSubMixer]() (std::string MixerName);
    - Remove a sub-mixer.

   void  [setMasterVolume]() (float volume);
    - Set the volume of the master Mixer.

   float [getMasterVolume]() ();
    - Get the volume of the master Mixer.

   void  [setSubMixerVolume]() (std::string MixerName, float volume);
    - Set the volume of a sub-mixer.

   float [getSubMixerVolume]() (std::string MixerName);
    - Get the volume of a sub-mixer.

   void  [setListenerPosition]() (float x, float y, float z);
   void  [setListenerPosition]() (X3DAUDIO_VECTOR pos);
    - Set 3D position of the listener.

   void  [moveListenerPosition]() (float x, float y, float z);
   void  [moveListenerPosition]() (X3DAUDIO_VECTOR pos);
    - Move 3D position of the listener.

   void  [setListenerForward]() (float x, float y, float z);
   void  [setListenerForward]() (X3DAUDIO_VECTOR forward);
    - Set the listener Forward(Orientation).

   void  [setListenerOrientation]() (X3DAUDIO_VECTOR forward, X3DAUDIO_VECTOR TopOfHead);
   void  [setListenerOrientation]() (float f_x, float f_y, float f_z, X3DAUDIO_VECTOR TopOfHead);
   void  [setListenerOrientation]() (X3DAUDIO_VECTOR forward, float t_x, float t_y, float t_z);
   void  [setListenerOrientation]() (float f_x, float f_y, float f_z, float t_x, float t_y, float t_z);
    - Set the listener Orientation.

   T     [getListenerPosition]() ();
    - Give the listener position, x, y, z.

   T     [getListenerForward]() ();
    - Give the listener Forward(Orientation), x, y, z.

   void  [setDefaultMaxDistance]() (float maxDistance);
    - Set the listener Max hearing distance.

   float [getDefaultMaxDistance]() ();
    - Give the listener Max hearing distance.
</pre></big></div>


### with Define access

<div><big><pre>

std::map<std::filesystem::path, std::shared_ptr<class FileProcessing>>& [getBuffer]() ();
    - Get path and FileProcessing.

std::map<std::string, IXAudio2SubmixVoice*>& [getSubVoices]() ();
    - Get sub-mixer name and sub-mixer struct.

IXAudio2* [getEngine]() ();
    - Get IXAudio2 engine.

IXAudio2MasteringVoice* [getMasterVoice]() ();
    - Get Master voice.

X3DAUDIO_HANDLE& [getX3DAUDIO_Handle]() ();
    - Get X3DAUDIO Handle.

X3DAUDIO_LISTENER& [getListener]() ();
    - Get Listener struct.

void [removeChannel]() (Channel& channel);
    - Remove a channel.

XAUDIO2_VOICE_DETAILS [getVoiceDetails]() ();
    - Get master voice details.

void [updateBuffersLife]() ();
    - Erase buffers if unused.

void [play]() (class Sound& sound);
    - Add and play a new channel of a sound.

std::map<std::string, std::vector<class std::unique_ptr< class Channel>>>& [getActiveChannels]() ();
    - Get all actives channels.

std::mutex& [channelList_mutex]() ();
    - Get mutex for getActiveChannels.
</pre></big></div>
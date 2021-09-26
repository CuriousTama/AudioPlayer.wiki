## Sound

<div><big><pre>

   [Sound]() ();
    - Default constructor, don't have a loaded sound.

   [Sound]() (const std::string path);
    - Constructor that load a file if the path is found.

   [Sound]() (ST simultaneous_Tracks, const std::string path);
    - Constructor that set if the sound can be played multiple times together load a file if the path is found.

   [~Sound]() ();
    - Destructor.

   bool [loadFromFile](https://github.com/Tama-sama/AudioPlayer/wiki/Sound::loadFromFile) (const std::filesystem::path);
    - Load a sound file.

   void [play](https://github.com/Tama-sama/AudioPlayer/wiki/Sound::play) ();
    - Play the file loaded.

   void [resume](https://github.com/Tama-sama/AudioPlayer/wiki/Sound::resume) ();
    - Resume paused instances of this sound.

   void [pause](https://github.com/Tama-sama/AudioPlayer/wiki/Sound::pause) ();
    - Pause all instances of this sound.

   void [stop](https://github.com/Tama-sama/AudioPlayer/wiki/Sound::stop) ();
    - Stop all instances of this sound.

   void [setMixer](https://github.com/Tama-sama/AudioPlayer/wiki/Sound::setMixer) (std::string);
    - Change Mixer output.

   std::string [getMixer](https://github.com/Tama-sama/AudioPlayer/wiki/Sound::getMixer) () const;
    - Give the Mixer name.

   void [setVolume](https://github.com/Tama-sama/AudioPlayer/wiki/Sound::setVolume) (float volume);
    - Set sound volume.

   float [getVolume](https://github.com/Tama-sama/AudioPlayer/wiki/Sound::getVolume) () const;
    - Give the sound volume.

   void [setLooping](https://github.com/Tama-sama/AudioPlayer/wiki/Sound::setLooping) (bool loop);
    - Set if the sound replay a the end of it.

   bool [isLooping](https://github.com/Tama-sama/AudioPlayer/wiki/Sound::isLooping) () const;
    - Give if the sound loop.

   void [setSpeed](https://github.com/Tama-sama/AudioPlayer/wiki/Sound::setSpeed) (float speed);
    - Set the sound speed.

   float [getSpeed](https://github.com/Tama-sama/AudioPlayer/wiki/Sound::getSpeed) () const;
    - Give the sound speed.

   double [getAudioDuration](https://github.com/Tama-sama/AudioPlayer/wiki/Sound::getAudioDuration) ();
    - Give the sound duration.

   double [getAudioTime](https://github.com/Tama-sama/AudioPlayer/wiki/Sound::getAudioTime) ();
    - Give the sound current time.

   template <class _Rep, class _Period>
   void [setAudioTime](https://github.com/Tama-sama/AudioPlayer/wiki/Sound::setAudioTime) (const std::chrono::duration<_Rep, _Period>& _Rel_time)
    - Set the sound time position to given time.

   bool [isLinked](https://github.com/Tama-sama/AudioPlayer/wiki/Sound::islinked) () const;
    - Give if a file is linked(Loaded).

   Sound::Statut [getStatut](https://github.com/Tama-sama/AudioPlayer/wiki/Sound::getStatut) ();
    - Give the sound statut.

   void [setPosition](https://github.com/Tama-sama/AudioPlayer/wiki/Sound::setPosition) (float x, float y, float z);
   void [setPosition](https://github.com/Tama-sama/AudioPlayer/wiki/Sound::setPosition) (X3DAUDIO_VECTOR pos);
    - Set 3D position.

   void [movePosition](https://github.com/Tama-sama/AudioPlayer/wiki/Sound::movePosition) (float x, float y, float z);
   void [movePosition](https://github.com/Tama-sama/AudioPlayer/wiki/Sound::movePosition) (X3DAUDIO_VECTOR pos);
    - Move 3D position.

   T [getPosition](https://github.com/Tama-sama/AudioPlayer/wiki/Sound::getPosition) ();
    - Give the emitter position, x, y, z.

   bool [is3D](https://github.com/Tama-sama/AudioPlayer/wiki/Sound::is3D) () const;
    - Give if the 3D calcule is activated.

   void [enable3D](https://github.com/Tama-sama/AudioPlayer/wiki/Sound::enable3D) (bool b);
    - Enable 3D position.

   void [setMaxDistance](https://github.com/Tama-sama/AudioPlayer/wiki/Sound::setMaxDistance) (float distance);
    - Set the max hearing distance.

   float [getMaxDistance](https://github.com/Tama-sama/AudioPlayer/wiki/Sound::getMaxDistance) () const;
    - Give the max hearing distance.

   void [setReverb](https://github.com/Tama-sama/AudioPlayer/wiki/Sound::setReverb) (const XAUDIO2FX_REVERB_I3DL2_PARAMETERS& rev);
   void [setReverb](https://github.com/Tama-sama/AudioPlayer/wiki/Sound::setReverb) (const XAUDIO2FX_REVERB_PARAMETERS& rev);
    - Set new reverb parameters.

   X3DAUDIO_DSP_SETTINGS& [getDSPInfos](https://github.com/Tama-sama/AudioPlayer/wiki/Sound::getDSPInfos) () const;
    - Get dsp information.
</pre></big></div>


### with Define access

<div><big><pre>

   void [addChannel](https://github.com/Tama-sama/AudioPlayer/wiki/Sound::addChannel) (class Channel& channel);
    - Add a channel to the active channel List.

   void [removeChannel](https://github.com/Tama-sama/AudioPlayer/wiki/Sound::removeChannel) (class Channel& channel);
    - Remove a channel from the active channel List.

   std::variant<std::reference_wrapper< const XAUDIO2FX_REVERB_PARAMETERS>, std::reference_wrapper< const XAUDIO2FX_REVERB_I3DL2_PARAMETERS>>& [getReverb](https://github.com/Tama-sama/AudioPlayer/wiki/Sound::getReverb) ();
    - Get reverb parameters.

   std::shared_ptr< FileProcessing> [getFileProcessing](https://github.com/Tama-sama/AudioPlayer/wiki/Sound::getFileProcessing) ();
    - Get FileProcessing class.

   X3DAUDIO_EMITTER& [getEmitter](https://github.com/Tama-sama/AudioPlayer/wiki/Sound::getEmitter) ();
    - Get X3DAUDIO_EMITTER struct.

   std::vector<std::reference_wrapper< class Channel>> [getActiveChannelPtrs](https://github.com/Tama-sama/AudioPlayer/wiki/Sound::getActiveChannelPtrs) ();
    - Get the list of channels use by this sound.

   std::mutex& [channelList_mutex](https://github.com/Tama-sama/AudioPlayer/wiki/Sound::channelList_mutex) ();
    - Get mutex for getActiveChannelPtrs.

   X3DAUDIO_DSP_SETTINGS& [getDSPInfos](https://github.com/Tama-sama/AudioPlayer/wiki/Sound::getDSPInfos) ();
    - Get dsp information.
</pre></big></div>
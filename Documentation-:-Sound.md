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

   bool [loadFromFile]() (const std::filesystem::path);
    - Load a sound file.

   void [play]() ();
    - Play the file loaded.

   void [resume]() ();
    - Resume paused instances of this sound.

   void [pause]() ();
    - Pause all instances of this sound.

   void [stop]() ();
    - Stop all instances of this sound.

   void [setMixer]() (std::string);
    - Change Mixer output.

   std::string [getMixer]() () const;
    - Give the Mixer name.

   void [setVolume]() (float volume);
    - Set sound volume.

   float [getVolume]() () const;
    - Give the sound volume.

   void [setLooping]() (bool loop);
    - Set if the sound replay a the end of it.

   bool [isLooping]() () const;
    - Give if the sound loop.

   void [setSpeed]() (float speed);
    - Set the sound speed.

   float [getSpeed]() () const;
    - Give the sound speed.

   double [getAudioDuration]() ();
    - Give the sound duration.

   double [getAudioTime]() ();
    - Give the sound current time.

   template <class _Rep, class _Period>
   void [setAudioTime]() (const std::chrono::duration<_Rep, _Period>& _Rel_time)
    - Set the sound time position to given time.

   bool [isLinked]() () const;
    - Give if a file is linked(Loaded).

   Sound::Statut [getStatut]() ();
    - Give the sound statut.

   void [setPosition]() (float x, float y, float z);
   void [setPosition]() (X3DAUDIO_VECTOR pos);
    - Set 3D position.

   void [movePosition]() (float x, float y, float z);
   void [movePosition]() (X3DAUDIO_VECTOR pos);
    - Move 3D position.

   T [getPosition]() ();
    - Give the emitter position, x, y, z.

   bool [is3D]() () const;
    - Give if the 3D calcule is activated.

   void [enable3D]() (bool b);
    - Enable 3D position.

   void [setMaxDistance]() (float distance);
    - Set the max hearing distance.

   float [getMaxDistance]() () const;
    - Give the max hearing distance.

   void [setReverb]() (const XAUDIO2FX_REVERB_I3DL2_PARAMETERS& rev);
   void [setReverb]() (const XAUDIO2FX_REVERB_PARAMETERS& rev);
    - Set new reverb parameters.

   X3DAUDIO_DSP_SETTINGS& [getDSPInfos]() () const;
    - Get dsp information.
</pre></big></div>


### with Define access

<div><big><pre>

   void [addChannel]() (class Channel& channel);
    - Add a channel to the active channel List.

   void [removeChannel]() (class Channel& channel);
    - Remove a channel from the active channel List.

   std::variant<std::reference_wrapper< const XAUDIO2FX_REVERB_PARAMETERS>, std::reference_wrapper< const XAUDIO2FX_REVERB_I3DL2_PARAMETERS>>& [getReverb]() ();
    - Get reverb parameters.

   std::shared_ptr< FileProcessing> [getFileProcessing]() ();
    - Get FileProcessing class.

   X3DAUDIO_EMITTER& [getEmitter]() ();
    - Get X3DAUDIO_EMITTER struct.

   std::vector<std::reference_wrapper< class Channel>> [getActiveChannelPtrs]() ();
    - Get the list of channels use by this sound.

   std::mutex& [channelList_mutex]() ();
    - Get mutex for getActiveChannelPtrs.

   X3DAUDIO_DSP_SETTINGS& [getDSPInfos]() ();
    - Get dsp information.
</pre></big></div>
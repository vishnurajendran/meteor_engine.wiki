
Back to [Home](Home) · Prev: [Physics](Physics) · Next: [Scripting](Scripting)

Code: `src/core/engine/audio/` — miniaudio 0.11.25.

## Structure

```
audio/
├── interfaces/       IAudioEngineSubsystem, IAudioSource, IAudioListener, IAudioClip
├── impl_miniaudio/   MMiniAudioEngineSubsystem, sources/listener/clip on ma_engine, SMiniAudioAssetVFS
├── asset/            MAudioClipAsset + importer (.wav, .mp3, .flac)
└── audio_entity/     MAudioSource, MAudioListener (scene entities)
```

Only `impl_miniaudio/` includes miniaudio. The subsystem is a factory and owner: `createAudioSource/Listener/Clip`, `release*`.

## Clips — `MAudioClipAsset`

- Lazily creates an `IAudioClip` through the engine on first `getAudioClip()`. The clip exposes length, channels, sample rate and frame count.
- **Preload vs streaming:** by default sources stream from the file. `setPreloaded(true)` decodes the whole file into memory (`MA_SOUND_FLAG_DECODE`). Stored in the `.meta` as `<audioclip><preload>`.
- Reload drops the runtime clip; sources pick up the new audio next time they bind it.

## Sources — `MAudioSource`

Fields: `clipRef`, `loop`, `volume`, `pitch`, `autoStart` (play on start), `useSpatial`, `rollOff`, `minDist`, `maxDist`, `dopplerStrength`.

API (Lua too): `play()`, `stop()`, `playOneShot(clip)`, `setClip(clip)`, `isPlaying()`, getters/setters for every field. Position, direction and velocity are pushed to miniaudio every update (velocity is used for Doppler).

## Listener — `MAudioListener`

Pushes its position, direction and velocity to miniaudio each update. Put one on (or under) the active camera.

## Reading through the asset source

`SMiniAudioAssetVFS` is a miniaudio VFS installed on the engine's resource manager. Every file miniaudio opens, including streaming reads on its own job threads, goes through `MAssetSources::getActive()`. The same code plays audio from loose files or from a package.

## Editor

The asset inspector previews clips and shows a waveform, generated asynchronously (`editor/audio_helpers`). Dropping an audio clip into the scene creates an `MAudioSource` with it assigned.

## Strengths and weaknesses

**Strengths:** small, clean interfaces; streaming and preloading; spatial audio with Doppler; works from packages through the VFS.

**Weaknesses:** no mixer, buses or global volume control; no effects (reverb, filters); one listener assumed; no audio settings in `PlayerSettings.xml` yet.

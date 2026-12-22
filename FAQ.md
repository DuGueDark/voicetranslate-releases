# FAQ

## Do I need to configure anything?

No. On the first run the addon picks the target language from your game
language and downloads the speech engines in the background. Open
**Mods → Voice Translate** if you want to change something.

## Which engines are free?

Google Translate (free endpoint), MyMemory, Lingva and the local Argos/whisper
engines. OpenAI-compatible, DeepL and Azure need a key.

## The speech bubble does not appear

1. `/vt doctor` shows what is wrong.
2. `/vt repair all` restarts the engines and clears caches.
3. `/vt mode laby` (LabyMod bubble) or `/vt mode custom`.
4. If flags break the bubble, turn off "Flags in the LabyMod bubble".

## Nothing is transcribed

- Check `/vt status`: is the speech engine installed?
- Enable `/vt debug` and look for `[VoiceTranslate]` in the LabyMod log.
- Increase **Minimum audio energy** if background noise is transcribed.
- Decrease it if quiet speech is ignored.

## Is my audio sent anywhere?

Only when you pick an online engine. With whisper.cpp/faster-whisper and Argos
everything stays on your machine. With Google/MyMemory/OpenAI/DeepL/Azure the
text (not the audio) is sent to the chosen service.

## TTS does not speak

Your system needs a speech synthesizer. Test with `/vt tts test`:
`sudo pacman -S espeak-ng` (Arch) or `sudo apt install espeak-ng`
(Debian/Ubuntu), or install `edge-tts`.

## How do I update?

Download the latest `voicetranslate.jar` from this repository, replace the old
one in the addons folder and restart LabyMod (or run `./install-remote.sh`).

## Where are the settings and data?

```
~/.minecraft/labymod-neo/configs/voicetranslate/settings.json
~/.minecraft/labymod-neo/voice-translate/   (models, caches, history, logs)
```

## Which versions are supported?

LabyMod 4 with Minecraft 26.4 (the addon declares compatibility with all
Minecraft versions, but it is developed and tested against 26.4). Linux and
Windows for the local engines; macOS needs API mode or a manual whisper.cpp
build.

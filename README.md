# Voice Translate

Voice chat translation for **LabyMod 4** (Minecraft): it listens to the voice
chat, transcribes each speaker and shows the translation above their head or in
a speech bubble.

![Voice Translate](banner.svg)

This repository only hosts the **downloads and releases**. The source code is
kept private.

## Download

- Latest jar: [`voicetranslate.jar`](voicetranslate.jar) in this repository
- Or from the [Releases](../../releases/latest) page (`voicetranslate-<version>.jar`)

Also see the [FAQ](FAQ.md) and the [landing page](https://duguedark.github.io/voicetranslate-releases/).

## Installation

1. Close LabyMod.
2. Copy the jar to the addons folder:

   ```
   Linux:   ~/.minecraft/labymod-neo/addons/voicetranslate.jar
   Windows: C:\Users\<you>\.minecraft\labymod-neo\addons\voicetranslate.jar
   ```

   Or run the installer:

   ```bash
   ./install-remote.sh
   ```

3. Open LabyMod and enable **Voice Translate** in the addon list.

Requirements: LabyMod 4 (Minecraft 26.4), the LabyMod **Voice Chat** addon and
Java 21. Linux or Windows for the local engines (macOS: API mode).

Nothing needs to be configured: the first run picks the target language from
your game language and downloads the speech engines in the background.

## Usage

- `/vt help` - all commands
- `/vt fast` - low latency preset (live mode)
- `/vt mode <nametag|laby|custom|both>` - where to show
- `/vt editor` - visual editor with a live preview
- `/vt status` / `/vt doctor` / `/vt repair all` - check and fix

Open **Mods → Voice Translate** for every setting (target language, engines,
bubble style, colors, distance limit, glossary...).

## Features

- Speech to text: whisper.cpp (server/CLI), faster-whisper, OpenAI or Groq
- Translation: Google (free), Argos, MyMemory, LibreTranslate, Lingva,
  OpenAI-compatible, DeepL or Azure, with automatic fallback
- Independent per-player channels: new speech has priority
- Live partial transcription while the player is still talking
- Country detection (LabyMod profile, skin, name) to improve language guesses
- Flags/codes, custom glossary, literal translation, quoted-term protection
- Customizable history HUD, voice activity indicator and distance limit

## Changelog

See [CHANGELOG.md](CHANGELOG.md).

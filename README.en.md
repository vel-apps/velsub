<p align="center">
  <img src="assets/velsub-icon.png" width="96" alt="Velsub">
</p>

<h1 align="center">Velsub</h1>

<p align="center">A light, fast video player that translates foreign subtitles with AI</p>

<p align="center">
  <a href="README.md">한국어</a> · <b>English</b>
</p>

<p align="center">
  <a href="https://github.com/vel-apps/velsub/releases/latest"><b>⬇ Download the latest version</b></a>
</p>

![Velsub](images/en/00-cover-wide.png)

## Features

- **AI subtitle translation** — press "AI translation" in the subtitle panel and Velsub translates the current subtitles, showing each line as soon as it's ready and saving an SRT file next to the video. Uses your Gemini or ChatGPT (OpenAI) API key.
- **Skip intro** — a "Skip intro" button appears during the opening. Even without chapters, Velsub finds the intro by comparing the audio of neighboring episodes in the same folder. Auto-skip is optional.
- **Seek bar preview** — hover the seek bar to see a thumbnail of that moment.
- **Fast keyboard seeking** — tap an arrow key for a precise jump, hold it to fly through without the picture freezing.
- **Resume · next episode** — reopen a video to continue where you left off; when it ends, the next episode in the folder plays.
- **Speed · dialogue boost** — 0.25× to 3× without changing pitch, and a night mode that softens explosions and lifts quiet dialogue.
- **Subtitle and audio tracks** — embedded and external subtitles in one list; subtitle files with matching names load automatically (SRT · SMI · ASS · WebVTT).
- **Hardware decoding** — decoding runs on the graphics card, and most videos play without installing codec packs.
- **Korean and English** — follows the system display language, or choose it in Settings.
- **Windows · macOS** — runs on both (macOS on Apple Silicon).

| | |
|---|---|
| ![Foreign subtitles, translated by AI](images/en/02-ai-subtitle.png) | ![Skip the intro, every episode](images/en/03-skip-intro.png) |
| ![See it before you jump](images/en/04-seek-preview.png) | ![Pick up where you left off](images/en/05-playback.png) |
| ![Tracks and info, one click away](images/en/06-tracks.png) | ![Proven engine, native app](images/en/07-tech.png) |

## Install

### Windows

1. Download `Velsub-<version>-setup.exe` from [Releases](https://github.com/vel-apps/velsub/releases/latest) and run it.
2. Follow the steps; Velsub appears in the Start menu. No administrator rights needed.
3. To open videos with Velsub by double-clicking them: Settings → File associations.

- **Update:** run the installer of the new version. Your settings and resume history are kept.
- **Portable (no install):** download `Velsub-<version>-win-x64-portable.zip`, unzip it anywhere you like (for example `D:\Apps\Velsub`) and run `Velsub.exe`. To update, close Velsub and overwrite the files with the ones from the new zip.

**If Windows shows "Windows protected your PC" on the first run,** click <b>[More info] → [Run anyway]</b>. Velsub is a new program that isn't code-signed yet, so Windows asks once.

### macOS

1. Download `Velsub-<version>-macos-arm64.dmg` from [Releases](https://github.com/vel-apps/velsub/releases/latest) and open it.
2. Drag Velsub into the **Applications** folder.
3. Open Velsub from Applications.

- **Update:** drag Velsub from the new dmg into Applications again and choose "Replace". Your settings are kept.
- To open videos with Velsub by double-clicking them: select a video, Get Info (⌘I) → "Open with" → Velsub → [Change All].

**If macOS says Velsub can't be opened the first time,** go to System Settings → <b>Privacy & Security</b>, click <b>[Open Anyway]</b> next to Velsub, then open it again. Velsub isn't notarized by Apple yet, so macOS asks once.

## Using AI subtitle translation

1. Get an API key from your own account (usage is billed according to each service's pricing).
   - Gemini: [Google AI Studio](https://aistudio.google.com/apikey)
   - ChatGPT: [OpenAI API keys](https://platform.openai.com/api-keys)
2. In Settings → AI translation, choose the service and enter your key. Pick the target language there too (Korean · English · Japanese · Simplified Chinese).
3. Open a video, then click CC → **AI translation**.

- Your key stays on this computer (Windows: encrypted for your user account, macOS: Keychain), and nothing but the subtitle text being translated is sent anywhere.
- The translation is saved next to the video as `video name.AI.en.srt` and loads automatically next time.
- If you stop midway or quit Velsub, CC → "Resume AI translation" translates only the remaining lines.
- Image-based subtitles (PGS, VobSub) can't be translated yet.

## Requirements

- Windows 10 or Windows 11, 64-bit
- macOS 13 or later, Apple Silicon (M1 or later)
- A graphics card with hardware video decoding is recommended (Windows)

## Tips

| Key | Action |
|---|---|
| `←` `→` | Seek 5 s (`Shift`: 1 s, `Ctrl`: 30 s · adjustable in Settings) |
| `Space` | Play / pause |
| `↑` `↓` · mouse wheel | Volume |
| `S` | Skip intro (while the button is shown) |
| `PgUp` `PgDn` | Previous / next file |
| `Home` | Play from the beginning |
| `[` `]` `\` | Slower / faster / normal speed |
| `C` | Subtitles on / off |
| `N` | Dialogue boost (night mode) |
| `M` | Mute |
| `Enter` · double-click the video | Full screen |
| `Ctrl` + `O` | Open file |
| `Ctrl` + `,` | Settings |

- On macOS, use `⌘` instead of `Ctrl` (for example `⌘` + `O`).
- You can change shortcuts in Settings → Shortcuts, up to two per action.
- You can also drag video and subtitle files onto the window.
- Settings are stored in `%APPDATA%\Velsub` (Windows) or `~/Library/Application Support/Velsub` (macOS).
- To uninstall on Windows, go to Settings → Apps → Installed apps and remove Velsub. File associations are removed too. To remove settings as well, also delete `%APPDATA%\Velsub` and `%LOCALAPPDATA%\Velsub`.
- Portable (zip) version: delete the unzipped folder. If you set up file associations, turn them off in Settings → File associations first.
- To uninstall on macOS, move Velsub from Applications to the Trash. To remove settings as well, also delete `~/Library/Application Support/Velsub`.

## Feedback

Please open an issue in [Issues](https://github.com/vel-apps/velsub/issues).

## Terms of use

Velsub is **free** for everyone, for personal and work use alike.

We've built and tested it with care, but we can't promise it will work perfectly on every PC with every video.
AI translations are for reference and may differ from the original. We can't take responsibility for problems or data loss that occur while using it — thank you for understanding.
If something bothers you, please tell us in [Issues](https://github.com/vel-apps/velsub/issues); it helps make Velsub better.

## License

© 2026 SHOCAT

Velsub uses [libmpv](https://mpv.io) (LGPL) as its playback engine. Open-source components included in Velsub, their licenses and source locations are listed in [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt) (Windows) and [THIRD-PARTY-NOTICES-macOS.txt](THIRD-PARTY-NOTICES-macOS.txt) (macOS).

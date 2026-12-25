# ANDW TTS

**American National Data Wiki · Text to Speech**

[Open ANDW TTS](https://edsilf.github.io/andw-tts/) · [Download the complete offline HTML (395 MiB)](https://github.com/edsilf/andw-tts/releases/latest/download/ANDW-TTS.html)

Listen to an article, a study passage or your own notes. The eight Piper voices generate speech on your device. Copy some text and press **Paste / Play** to start reading.

## Faster playback

The web reader starts preparing the selected built-in voice when you open the page. Allow time for the first download (about 44 MB for most voices or 70 MB for LJ Speech). To wait until you press Play, open **How to use** and turn off **Prepare the selected voice before I press Play**. Early loading also waits on connections the browser identifies as 2G or in data-saving mode.

When browser storage allows, the reader keeps verified copies of the voice and engine files for later visits. It checks the files before using them. Clearing site data, private browsing or storage limits can cause another download. The voice cache contains no pasted text or generated speech.

During Piper playback, the reader prepares up to eight upcoming passages, aiming for about 18 seconds of speech at your current speed. On slower devices or at high speeds, you may still hear a pause.

## Use it offline

1. Select **Offline HTML** at the top of the [reader](https://edsilf.github.io/andw-tts/) or download **ANDW-TTS.html** from [Releases](https://github.com/edsilf/andw-tts/releases). The standalone file contains all eight voices and the speech engine. GitHub's source archive contains the web edition.
2. Save the file in a folder you plan to keep. Open it in Firefox or Chrome and give the voices a few seconds to load.
3. Choose a voice, copy a passage, and click **Paste / Play**. If your browser asks for clipboard access, choose Paste or use the shortcut shown in the reader.

**Paste / Pause** pauses the reading. Press **Paste / Play** again to continue. To replace a paused reading with a new passage, press **Stop** first.

You can also type or paste directly into the page, open a plain text or Markdown file, or try **Mary summary**. Use **Play** to read what is already on the page.

## Make it yours

| Control | What it does |
| --- | --- |
| Original / Cleaned | Switch between the original pronunciation and additional English pronunciation rules. In Cleaned mode, open **Pronunciation** to preview and save your own spellings. |
| Speed, pitch and volume | Adjust speed from 33% to 300%, pitch from 0% to 200%, and volume from 0% to 100%. Click a percentage to reset it to 100%. |
| Follow voice | Highlight the spoken passage and keep it in view. Scrolling manually turns following off. Check **Follow voice** to catch up. |
| Colors ▼ | Click the color square beside **Dark mode**, then the triangle by **Colors**. Choose **Save** and an empty slot to store all six colors and the current mode. Click a saved name under **Save** to rename it. Under **Load**, choose a scheme to apply it or use its trash icon to delete it. |

## Voices and languages

The included voices are Ibrahim, Cori, Kristin, HFC Female, LJ Speech, Southern English Female, Northern English Male, and Amy.

To add a compatible voice, download its `.onnx` model and matching `.onnx.json` settings from the [Piper voice catalog](https://huggingface.co/rhasspy/piper-voices/tree/main). Click **Import voices** and select or drop both files together. Only use models from sources you trust.

The importer supports single-file Piper models up to 256 MiB that use the eSpeak pronunciation engine. For a voice with multiple speakers, choose one from the Speaker menu. Use text in the language of the voice. The reader does not translate text.

## Privacy and storage

The built-in voices and compatible imported models generate audio on your device. Optional online browser voices may send text to their provider. You can leave them disabled.

The reader does not save the passage between sessions. Preferences, named color schemes, pronunciation entries, and optionally imported voices use browser storage when available. Keep the same browser profile, file name, and location. Moving the HTML file, using a private window, or clearing site data can make saved settings unavailable. Export your pronunciation dictionary and keep the original voice files as backups.

## Build a personal ChatGPT plugin with Render

The website and offline HTML work independently and use **zero Render hours**. To create your own ChatGPT plugin, build a separate MCP server and adapt the interface for ChatGPT. The HTML download alone is a standalone app.

1. Follow [OpenAI’s MCP server and UI quickstart](https://developers.openai.com/plugins/build/app-quickstart). One possible design uses a tool that passes text to a compact player and a widget that reads it aloud.
2. Deploy your server to your own [Render web service](https://render.com/docs/web-services). The Free instance type is an option for personal projects and testing.
3. If your account or workspace allows custom MCP servers, [connect the HTTPS endpoint in ChatGPT](https://developers.openai.com/plugins/deploy/connect-chatgpt). Use the server’s MCP path, typically `/mcp`, and configure authentication.

[Render’s free tier](https://render.com/docs/free) includes **750 free instance hours per workspace per calendar month** shared by all Free web services in that workspace. A service spins down after 15 minutes without incoming traffic and stops using hours until it wakes up. If the workspace uses all 750 hours, its free services pause until the next month. Bandwidth and build minutes have separate limits.

## License

The original ANDW TTS code and documentation are licensed under the [MIT License](LICENSE). You may use, modify, distribute and sell this software. Keep the copyright and permission notices with copies or substantial portions.

Third-party libraries, voice models and datasets keep their own terms. See [Credits and reuse](#credits-and-reuse) and **Offline voice credits and licenses** in the reader.

## Credits and reuse

Open **Offline voice credits and licenses** in the reader for model cards, attributions, and software notices. The reader uses [Piper voices](https://huggingface.co/rhasspy/piper-voices), [ONNX Runtime Web](https://onnxruntime.ai/), [eSpeak NG](https://github.com/espeak-ng/espeak-ng), and [Phonemizer.js](https://github.com/xenova/phonemizer.js). For the imported-voice engine, see the [Read Aloud build](https://github.com/Read-Aloud/piper-browser-extension/tree/12dd379aba8018727019cc12bc9457ee6b7aafe3/web/dist) and [Piper phonemizer source](https://github.com/Read-Aloud/piper-phonemize/tree/36feefa09a6706b622e5ac44342d6ebe4bbf5cc8). The built-in voices use ONNX Runtime Web 1.17.3 and [Phonemizer.js 1.2.1](https://www.npmjs.com/package/phonemizer/v/1.2.1) with an adapted worker export. The voice weights use half precision for large arrays to reduce file size.

The bundled components have different terms. For example, the [HFC Female model card](https://huggingface.co/rhasspy/piper-voices/blob/main/en/en_US/hfc_female/medium/MODEL_CARD) lists a noncommercial, share-alike dataset license. Review the relevant terms before redistributing the bundle or using it commercially.

## Check the download

Compare the SHA-256 checksum of `ANDW-TTS.html` with the one on the [release page](https://github.com/edsilf/andw-tts/releases/latest) for your download.

The [December 19, 2026 offline edition](https://github.com/edsilf/andw-tts/releases/tag/offline-2026-12-19-mit) has this SHA-256 checksum.

```text
23d36e898c26c4452f4896b9d75b0ffea450a415811cbfeb8e41f7d05c37bd86
```

**Disclaimer:** For informational, educational, research purposes only. Do your own research. Provided as-is, no warranty, the author accepts no responsibility for any losses, damages, injury caused.

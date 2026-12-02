# Linkz's Gen Studio Beta

A Windows app for making images and short clips of your original characters. Upload a reference sheet for each character, write a scene, and generate with Grok Imagine, GPT Image, or a local ComfyUI setup on your own PC.

**The beta is open to everyone.** You don't need a beta code, and there's no time limit.

This repository holds the beta downloads. It doesn't contain the source code.

**[⬇ Download the latest beta](https://github.com/LinkzVR/Linkzs-Gen-Studio-Beta/releases/latest)** · **[📖 Wiki](https://github.com/LinkzVR/Linkzs-Gen-Studio-Beta/wiki)** · **[🌐 linkzhq.com/studio](https://linkzhq.com/studio)**

## Download

1. Open the [latest release](https://github.com/LinkzVR/Linkzs-Gen-Studio-Beta/releases/latest).
2. Download `LinkzGenStudio.exe`. It's a single file with no installer.
3. Double-click it. The first time, Windows SmartScreen may say "Windows protected your PC" because the beta isn't code-signed yet. Click **More info**, then **Run anyway**.

The welcome tour asks your character's name, and then you add an API key. Click **Getting Started Tutorial** in the menu, right under **Settings**, for a 3-minute walkthrough video.

Each release's notes list the EXE's SHA-256, so you can check your download with `Get-FileHash .\LinkzGenStudio.exe -Algorithm SHA256`.

## What you need

- **Windows 10 or 11.** The app opens in its own Microsoft Edge window, and Edge is already on Windows.
- **An xAI or OpenAI API key**, or a local ComfyUI install instead. The [API Keys](https://github.com/LinkzVR/Linkzs-Gen-Studio-Beta/wiki/API-Keys) page explains what each one costs.

You don't need Python. A strong graphics card only matters if you run ComfyUI locally. ComfyUI, Ollama and model weights aren't part of the download; they're optional, and the app's **Requirements** page can set them up.

## Updates

The app checks this repository each time it starts. When there's a newer beta, a banner appears. Click **Install and restart**, and the app downloads the new EXE, checks its SHA-256 and restarts. `latest.json` in this repository is what the app reads for that check.

On a build older than 0.9B.11, download the latest EXE once by hand. After that the app updates itself.

## Your files

Your keys, character sheets, pictures and logs stay on your PC, in `%LOCALAPPDATA%\LinkzGenStudio`. Replacing or updating the EXE doesn't touch that folder. See [Privacy and Your Files](https://github.com/LinkzVR/Linkzs-Gen-Studio-Beta/wiki/Privacy-and-Your-Files).

## Help

- The **[wiki](https://github.com/LinkzVR/Linkzs-Gen-Studio-Beta/wiki)** covers every page of the app, local ComfyUI setup, and [troubleshooting](https://github.com/LinkzVR/Linkzs-Gen-Studio-Beta/wiki/Troubleshooting-and-FAQ).
- The [Release History](https://github.com/LinkzVR/Linkzs-Gen-Studio-Beta/wiki/Release-History) page lists what changed in each beta.
- For questions, feedback or bugs, message **linkz.vr** on Discord.

## License

The beta is for personal testing only; see `LICENSE.txt`. Third-party components are listed in `THIRD-PARTY-NOTICES.txt`. This project isn't affiliated with xAI, OpenAI or Anthropic.

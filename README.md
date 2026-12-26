# # WatchParty Browser

Windows x64 browser build with H.264/AAC for the WatchParty Minecraft mod. Twitch needs these codecs, and the browser that the mod normally uses does not include them.

You don't need to download anything here yourself. WatchParty asks in the game and then downloads the browser on its own.

## What it is

This is an unofficial build of the [Chromium Embedded Framework](https://github.com/chromiumembedded/cef) (CEF), packaged for [Rinku](https://github.com/Keksuccino/jcef-rinku). It uses the same CEF version as Rinku's own browser. The difference is that it is built with `proprietary_codecs=true` and `ffmpeg_branding="Chrome"`.

The exact versions and source commits are in the description of each release. All build arguments are in `watchparty-codecs.txt` inside the archive.

## Verify a download

Each archive comes with a `.sha256` file. In PowerShell:

```powershell
Get-FileHash windows_amd64.tar.gz -Algorithm SHA256
```

## Licenses

The license files are inside the archive. `CREDITS.html` lists Chromium's third-party components.

- CEF, JCEF and Chromium: BSD license
- FFmpeg: LGPL 2.1 or later, source code attached to each release as `ffmpeg-source.zip`

These software licenses do not cover H.264 and AAC patents.

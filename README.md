# maddy plugins — downloads

Installers for the maddy plugin family. Source lives in separate private repos;
this repo only hosts the release artifacts.

## Download

**[→ Latest release](https://github.com/composrr/maddy-releases/releases/latest)**

Grab `maddy-Suite-1.0.0.pkg` (macOS) or `maddy-Suite-1.0.0-Windows-Setup.exe`
(Windows) to install all four plugins at once — the installer has a checkbox per
plugin, so you can take only what you want. The individual installers are on the
same page if you'd rather install one plugin on its own.

## The plugins

| | |
|---|---|
| **maddyQ** | Visual EQ |
| **maddyMeter** | Loudness meter + true-peak limiter |
| **maddyComp** | Transparent leveling compressor |
| **maddyClean** | AI noise reduction, vocal isolation and dereverb |

Each installs a VST3 and, on macOS, an Audio Unit. Both work in most DAWs.

## macOS

Signed with a Developer ID and notarized by Apple, so they install without a
Gatekeeper warning. Requires macOS 11 or later.

Installs to:

    /Library/Audio/Plug-Ins/VST3/         (VST3)
    /Library/Audio/Plug-Ins/Components/   (Audio Unit)

**maddyClean is Apple Silicon only.** It depends on ONNX Runtime, which no
longer publishes an Intel Mac build. The other three are universal and run on
both Apple Silicon and Intel.

## Uninstalling on macOS

Every installer also puts an uninstaller at:

    /Applications/maddy/Uninstall maddy.command

Double-click it. It lists whichever maddy plugins are actually installed and
lets you remove all of them or pick individual ones, then asks for your
password (the plug-in folders are owned by the system). Restart your DAW
afterwards. Once the last maddy plugin is gone, the uninstaller removes itself.

## Windows

64-bit Windows. Installs the VST3 to `C:\Program Files\Common Files\VST3`, with
the standalone app as an option.

The Windows installers are **not code-signed**, so SmartScreen shows an
"unrecognized app" prompt on first run. Click **More info → Run anyway**. This is
expected — it reflects the absence of a Windows code-signing certificate, not a
problem with the download.

To uninstall, use **Settings → Apps → Installed apps** (or Add/Remove Programs)
and remove the entry, same as any other Windows application. No separate
uninstaller needed — Windows handles it.

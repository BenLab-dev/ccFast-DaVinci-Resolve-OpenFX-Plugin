# ccFast – Face-driven color balance · OpenFX plugin for DaVinci Resolve

Free OpenFX (OFX) plugin for DaVinci Resolve. One click sets exposure and white balance from the face. ACES 2.0. Mac and Windows.

## What it does

- **Auto Balance (A):** exposure and white balance from the faces in the shot.
- **Normalize:** sets black and white so the picture uses the full range.
- **Drag in the viewer:** exposure, tones, white balance and saturation directly in the picture.
- **Select Face, Select Skin, Select Neutrals:** draw an ellipse, ccFast measures inside it.

## Download and install

Get the latest version under [Releases](https://github.com/BenLab-dev/ccFast-DaVinci-Resolve-OpenFX-Plugin/releases).

**macOS (Apple silicon):** quit DaVinci Resolve and double-click `ccFast_<version>_macOS.pkg`. macOS says it cannot check the package – click *Done*, open *System Settings › Privacy & Security* and click *Open Anyway*. Then follow the installer.

**Windows (64-bit):** quit DaVinci Resolve and double-click `ccFast_<version>_Windows_Setup.exe`. If Windows shows *Windows protected your PC*, click *More info*, then *Run anyway*. To remove ccFast: *Settings › Apps › Installed apps › ccFast › Uninstall*.

Start DaVinci Resolve: ccFast is in the Effects library under OpenFX. In the viewer, set the overlay to *Open FX Overlay* to see the toolbar. The Help button in the plugin explains every tool.

## Requirements

| | |
|---|---|
| DaVinci Resolve | free version or Studio, 20 or newer |
| macOS | Apple silicon |
| Windows | Windows 10 or 11, 64-bit |
| Graphics on Windows | NVIDIA · **AMD and Intel: beta** |

**AMD and Intel graphics are in beta.** ccFast runs on them, but it has been checked on few computers. Please tell us how it runs on yours in [AMD and Intel beta](https://github.com/BenLab-dev/ccFast-DaVinci-Resolve-OpenFX-Plugin/discussions/categories/amd-intel-beta).

## Feedback

All contact runs through GitHub. In ccFast, open *Help › Feedback*: your browser opens a short form with the ccFast version, your system and your graphics card filled in. You see everything before you send it; ccFast itself sends nothing and never connects to the internet. You can also use the forms directly:

- [Works for me](https://github.com/BenLab-dev/ccFast-DaVinci-Resolve-OpenFX-Plugin/issues/new?template=works.yml)
- [Report a problem](https://github.com/BenLab-dev/ccFast-DaVinci-Resolve-OpenFX-Plugin/issues/new?template=problem.yml)

No time for a form? Just leave a short comment in [Works for you?](https://github.com/BenLab-dev/ccFast-DaVinci-Resolve-OpenFX-Plugin/discussions/2) – for example *Windows 11 · RTX 4070 · Resolve Studio 21.1.2 · works*.

Please do not post personal data.

## Updates

Click *Watch › Custom › Releases* at the top of this page to hear about new versions.

## Licences

ccFast uses third-party components; their licences are in the plugin, `Contents/Resources` (THIRD-PARTY-NOTICES.txt and the other licence files).

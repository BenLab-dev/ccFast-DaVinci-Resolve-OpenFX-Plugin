<p align="center"><img src="docs/logo.png" width="128" alt="ccFast"></p>

# ccFast – Face-driven color balance · OpenFX plugin for DaVinci Resolve

<div align="center">
<table>
<tr>
<td align="center">
<sub><b>CURRENT RELEASE</b></sub>
<h2>ccFast 1.0</h2>
Mac with Apple silicon and Windows · free for private and commercial work<br><br>
<a href="https://github.com/BenLab-dev/ccFast-DaVinci-Resolve-OpenFX-Plugin/releases/latest"><b>⬇&nbsp;Download&nbsp;1.0</b></a> &nbsp;·&nbsp; <a href="#download-install-and-update">Install and update</a> &nbsp;·&nbsp; <a href="https://github.com/BenLab-dev/ccFast-DaVinci-Resolve-OpenFX-Plugin/releases">All releases</a><br><br>
<sub>ccFast is published only on this page. Copies from other sites may have been altered.</sub>
</td>
</tr>
</table>
</div>

## Why free?

Everything costs more these days, and editors, colorists and content creators all feel it – while AI is changing how we work. So this tool is free. If it saves you a little time, that's all we wanted. The Free Edition stays free – for private and commercial work.

<div align="center">
<table>
<tr>
<td align="center">
<sub><b>WANT TO GIVE SOMETHING?</b></sub>
<h3>♥ Please give it to people who need it more.</h3>
<a href="https://plan-international.org/get-involved/make-a-donation/"><b>Plan International</b></a> &nbsp;·&nbsp; <a href="https://donate.unicef.org/donate/now"><b>UNICEF</b></a> &nbsp;·&nbsp; <a href="https://www.directrelief.org/donate"><b>Direct Relief</b></a> &nbsp;·&nbsp; <a href="https://www.savethechildren.net/"><b>Save the Children</b></a> &nbsp;·&nbsp; <a href="https://childfindofamerica.org/donate/"><b>Child Find of America</b></a> &nbsp;·&nbsp; <a href="https://www.caritas-international.de/hilfeweltweit/naherosten/palaestina/israel-palaestina-konflikt"><b>Caritas international</b></a> &nbsp;·&nbsp; <a href="https://www.malteser-international.org/de/hilfe-weltweit/naher-osten/spenden-gaza-nothilfe.html"><b>Malteser International</b></a> &nbsp;·&nbsp; <a href="https://www.aerztederwelt.org/spenden/spenden-fuer-gaza/"><b>Ärzte der Welt</b></a><br><br>
<sub>Entirely voluntary. Your donation goes straight to them – we receive nothing.</sub>
</td>
</tr>
</table>
</div>

<h2 align="center">The correction you do in Resolve anyway. Just faster.</h2>

**ccFast** – a free OpenFX plug-in for DaVinci Resolve on Mac and Windows. The go-to balancer for your daily work.

- Exposure and white balance from the face – one click
- Something grey or white in the shot? Circle it – white balance from the grey
- Everything else: drag right in the picture
- Any footage: RAW, ProRes or H.265
- Optional: Normalize finishes the clip
- Contrast, saturation and skin: one drag each – the skin stays natural
- Ready for AI: an assistant balances a whole timeline for you
- 100 % offline: no internet, no account, nothing is sent – works in closed networks too

<img src="docs/viewer.png" alt="The ccFast bar in the DaVinci Resolve viewer">
<sub>Example picture made with AI.</sub>

> [!IMPORTANT]
> **Switch on the Open FX overlay.** In Resolve's viewer, set the overlay menu (bottom left, the **fx** button) to **Open FX Overlay**. Only then does the ccFast bar appear in the picture, and you can work with the mouse right in the image.

## Feels like part of Resolve – because it lives there

- The bar sits right in Resolve's viewer, under Resolve's own controls.
- Same dark grey, same type, same line icons. The active tool lights up white.
- No extra window, no second app, nothing to switch to.
- Copy, paste, keyframe and save as a PowerGrade like any Resolve node.

## Work in the picture

<img src="docs/bar.png" alt="The ccFast bar">

Colorists use panels to keep their eyes on the image. ccFast does it with a mouse: pick a tool, drag in the picture.

- **One hand** – the whole plug-in runs with one hand on the mouse. No shortcuts to remember.
- **Click to switch** – a click in the picture without dragging steps to the next area.
- **One direction per drag** – up and down, left and right: the first direction counts until you let go.
- **Built for speed** – thought through from A to Z. No detours, no interruptions.

## All tools

<img src="docs/tools.png" alt="All ccFast tools: Exposure, White Balance, Saturation, Automatic">

| Exposure | White Balance | Saturation | Automatic |
|---|---|---|---|
| **Select Face** – exposure from the face | **Select Neutrals** – grey turns neutral | **Protect Skin** – skin stays natural | **Auto Balance** – exposure and white balance from the face |
| **Contrast** – drag left or right | **Select Skin** – white balance from the skin | **Skin Tone** – change only the skin | **Normalize** – optional finish: black and white in place, also after your LUT |
| **Tones** – shadows, mid tones, highlights | **Kelvin and Tint** – drag up and down, left and right | **Saturation** – drag up or down | **Reset All** – all controls back to the start |

Auto Balance, Normalize and Reset All also work on several selected clips at once (DaVinci Resolve Studio).

## Built around the face

ccFast stands for color correction that starts from the face.

- **A face is in almost every shot** – and it is what the audience looks at first.
- **White and grey are not.** Plenty of frames have nothing neutral to pick.
- **And grey is not always grey.** A grey wall in the shade or a white shirt under a warm lamp will fool a neutral picker.

**The automatic reads the face** – because faces are what most shots have in common. **Grey works too, when you point at it:** is there a grey card or a white wall in the same light as your subject? Draw an ellipse around it with **Select Neutrals** – it turns neutral, and the white balance comes from there. Face automatically, grey by choice – shot by shot.

<img src="docs/select_neutrals.jpg" alt="Before and after Select Neutrals: an ellipse on a grey card sets the white balance">
<sub>Example picture made with AI.</sub>

### Before and after – one click on Auto Balance

<img src="docs/before_after_hero.jpg" alt="Before and after Auto Balance: woman at a table lamp">
<img src="docs/before_after_mann.jpg" alt="Before and after Auto Balance: man by a window">
<img src="docs/before_after_nord_mann.jpg" alt="Before and after Auto Balance: man in a wooden cabin">
<img src="docs/before_after_nord_frau2.jpg" alt="Before and after Auto Balance: woman in a wooden café">
<img src="docs/before_after_frau2.jpg" alt="Before and after Auto Balance: woman in a workshop">
<img src="docs/before_after_markt.jpg" alt="Before and after Auto Balance: woman at a market stall">

<sub>Example pictures made with AI.</sub>

### Under the hood: shot, not graded

**Intelligence, not chance**
- Finds the faces – even small ones in a wide shot – and weighs them by size and position.
- Measures the skin against a standard from measured skin spectra.
- No face, no change. Intended light keeps its colour.
- Runs entirely on your own computer. No cloud, no upload.

**No tricks: precise maths in linear light, tuned to human vision**
- **Exposure** – real stops: a multiplication in linear scene light, like opening the aperture.
- **White balance** – chromatic adaptation, the way the eye adjusts to a new light. More than a temperature and tint shift.
- **Contrast and tones** – in linear light, pivoting on 18 % mid grey and measured in stops.
- **Saturation and skin** – in a perceptual colour model: colourfulness changes, hue and lightness stay.
- Displayed with ACES 2.0, itself built on a model of human colour perception.

## Contrast, colour and skin – natural by design

- **Contrast** – drag left or right. It works around mid grey, the way light behaves on set: colours stay natural instead of washing out or turning garish.
- **Saturation with Protect Skin** – more or less colour for the whole scene, while the skin stays as it is.
- **Skin Tone** – shows only the skin in colour and everything else in grey. Drag up or down for richer or paler skin, right for redder, left for more yellow – the rest of the picture does not change. Switch it off before you deliver.

<img src="docs/skin_tone.jpg" alt="Skin Tone: only the skin stays in colour, everything else turns grey">
<sub>Example picture made with AI.</sub>

## Balance first

LUTs and looks are everywhere. The balance underneath gets little attention – yet balancing is the slow part: exposure, white balance and skin, shot by shot. With 300 or 400 clips it grinds, and copy and paste grade won't match a scene. ccFast does the groundwork, so you keep the time for the creative grade. Sometimes a clean shot with natural skin is the most beautiful version.

## One node, wherever you work

<img src="docs/workflow.png" alt="Edit page, Color page, Fusion – and one ccFast node instead of seven">

Exposure, contrast, tones, white balance, skin, saturation and your LUT: the whole base grade in one node. The project stays clean.

- **Edit page – on the timeline:** add it to a clip as an effect. No need to open the Color page.
- **Color page – as a node:** anywhere in your node tree, also behind other nodes.
- **Fusion – in the comp:** the same tools and the same bar in the Fusion node tree.

**Bring your own look:** load your film LUT inside ccFast and balance cleanly underneath it.

## Whole scenes at once

In DaVinci Resolve Studio: select the clips of a scene and click Auto Balance in one of them. Every other clip is matched to it: same exposure, same skin. Normalize and Reset work on the whole selection too.

This helps wherever people are in the picture, shot after shot: interviews, weddings, events, conferences, dailies. Clips without faces – landscape, product shots, B-roll – stay as they are and are listed for you; so does light that looks intended, like candle light or backlight.

**A whole photo album** (DaVinci Resolve Studio): on the Photo page, *Workspace › Scripts › Color › ccFast* has **Auto Balance Photo Album**, **Normalize Photo Album** and **Reset Photo Album**. Every photo of the open album is balanced on its own; photos with other grading stay as they are. Needs DaVinci Resolve 21.1.2 or later.

## Where ccFast works

| | DaVinci Resolve (free) | DaVinci Resolve Studio |
|---|:---:|:---:|
| The whole plug-in with every tool – on the Color, Edit, Fusion and Photo page | ✓ | ✓ |
| Several clips or a whole timeline at once | – | ✓ |
| A whole photo album at once | – | ✓ |
| Remote control by AI | – | ✓ |

ccFast also runs in Fusion Studio. To balance several clips at once, put ccFast on the Color page. Photo albums need Resolve 21.1.2 or later.

## Remote control by AI

ccFast is prepared to be run by an AI assistant. Instead of clicking through 300 clips, you say:

> **"Balance my timeline with ccFast."**

The assistant runs ccFast's own script on every clip of the timeline – Auto Balance, and Normalize if you want it – and a window tells you when it is done. Clips that already have ccFast keep their grade, other nodes and keyframes; only exposure and white balance are set. Nothing is rendered and nothing leaves your computer. Afterwards the assistant tells you which clips you should look at – the final touch is yours.

- **You need** DaVinci Resolve **Studio** with *Preferences › System › General › External scripting using: Local*, and an assistant that may run programs on your computer. Tested with **Claude Code** and **Codex** on the Mac; on Windows not yet tested.
- **Set up once:** in ccFast open *Help › Remote control by AI* and give the assistant the short text there (Copy button). It keeps the rules: use only ccFast, do no grading of its own, ask before changing the look.
- **The guide for the assistant** is inside the plug-in: `Contents/Resources/auto_balance/AI-INTERFACE.md`.
- **Photos:** say *"Balance my photo album with ccFast."* – the assistant does every photo of the open album the same way.

## Requirements

| | |
|---|---|
| DaVinci Resolve | 21 or later, free version or Studio |
| Mac | Apple silicon (M1 or later), macOS 11 or later · also runs in Fusion Studio |
| Windows | Windows 10 or 11, 64-bit · NVIDIA graphics · **AMD and Intel graphics: beta** |
| Several clips, photo albums, AI | DaVinci Resolve Studio – see [Where ccFast works](#where-ccfast-works) |
| Internet | not needed – ccFast works 100 % offline, also in closed networks. It sends nothing; **Feedback** and **Check for Update** only open a web page when you click them |
| Engine | on the graphics card for maximum speed: Metal on the Mac, CUDA (NVIDIA) and OpenCL (AMD, Intel) on Windows |
| Find it | type **cc** in the effects search |

**AMD and Intel graphics are in beta.** ccFast runs on them, but it has been checked on few computers. Please tell us how it runs on yours in [AMD or Intel graphics (beta)](https://github.com/BenLab-dev/ccFast-DaVinci-Resolve-OpenFX-Plugin/issues/new?template=amd-intel-beta.yml).

## Download, install and update

The newest version is always in the box at the top of this page – or under [Releases](https://github.com/BenLab-dev/ccFast-DaVinci-Resolve-OpenFX-Plugin/releases).

**Download ccFast only from this page.** We publish it nowhere else – copies from other sites may have been altered. Every release lists a checksum for each file in `SHA256SUMS.txt`. To compare, type `shasum -a 256 <file>` in the Mac Terminal or `certutil -hashfile <file> SHA256` in the Windows Command Prompt – the long number must match.

**macOS (Apple silicon):** quit DaVinci Resolve and double-click `ccFast_<version>_macOS.pkg`. macOS says it cannot check the package – click *Done*, open *System Settings › Privacy & Security* and click *Open Anyway*. Then follow the installer.

**Windows (64-bit):** quit DaVinci Resolve and double-click `ccFast_<version>_Windows_Setup.exe`. If Windows shows *Windows protected your PC*, click *More info*, then *Run anyway*. Prefer no installer? Download `ccFast_<version>_Windows.zip` instead and copy the two folders as its README.txt describes – then Windows shows no warning. To remove ccFast: *Settings › Apps › Installed apps › ccFast › Uninstall*.

Start DaVinci Resolve and type **cc** in the effects search. Drop ccFast on a clip or a node, then switch on the **Open FX Overlay** as shown above. Choose **Input** (your camera) and **Output** – until then the picture stays unchanged – and press **Save as Default** to keep them for every new node. The Help button in the plug-in explains every tool.

**Update:** the **Check for Update** button at the bottom of the ccFast Inspector brings you here. The version you have is shown next to the name: *ccFast 1.0*. To update, quit Resolve and install the new version over the old one – your gradings and what you kept with **Save as Default** stay. Click *Watch › Custom › Releases* at the top of this page to hear about new versions.

## Feedback

All contact runs through GitHub. Tell us in two clicks whether ccFast runs on your computer: press **Feedback** at the bottom of the ccFast controls (or *Help › Feedback*), choose **✓ Works** or **✗ Doesn't work**, then send the form. The ccFast version, your system and your graphics card are filled in; a comment is welcome, but not needed. You see everything before you send it; ccFast itself sends nothing and never connects to the internet. A free GitHub account is needed. The forms directly:

- [Works](https://github.com/BenLab-dev/ccFast-DaVinci-Resolve-OpenFX-Plugin/issues/new?template=works.yml)
- [Doesn't work](https://github.com/BenLab-dev/ccFast-DaVinci-Resolve-OpenFX-Plugin/issues/new?template=doesnt-work.yml)
- [Report a problem in detail](https://github.com/BenLab-dev/ccFast-DaVinci-Resolve-OpenFX-Plugin/issues/new?template=problem.yml)
- [Question or idea](https://github.com/BenLab-dev/ccFast-DaVinci-Resolve-OpenFX-Plugin/issues/new?template=question.yml)
- [AMD or Intel graphics (beta)](https://github.com/BenLab-dev/ccFast-DaVinci-Resolve-OpenFX-Plugin/issues/new?template=amd-intel-beta.yml)

We read every message, but there is no guaranteed support or response time.

## Licence

ccFast is free. The installer shows the licence, and you accept it before installing.

**Allowed**
- Use ccFast for private and for commercial work – paid jobs included, on any number of your own computers.
- Everything you make with it – pictures, films, grades – belongs to you.

**Not allowed**
- Selling, renting, lending or passing on ccFast, or offering it for download anywhere else. Please link to this page instead.
- Reverse engineering: decompiling, disassembling, changing or otherwise taking ccFast apart.
- Copying or imitating its user interface – the bar in the viewer, the icons, the layout and the way of working with the mouse in the picture.
- Extracting or rebuilding its image processing, its face measurement or its other methods, or using ccFast or anything learned from it to build a product or feature that does the same job.
- Removing the name ccFast, copyright notices or licence texts.

As usual for free software, ccFast comes as it is, without warranty. The full terms are in [LICENSE](LICENSE). ccFast uses components by other authors; their licences are in the plug-in, `Contents/Resources` (THIRD-PARTY-NOTICES.txt and the other licence files).

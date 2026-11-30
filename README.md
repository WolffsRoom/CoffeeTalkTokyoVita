<div align="center">

<img src="https://github.com/user-attachments/assets/f0e9902a-68a0-4cb0-9854-643064db10a3" alt="Coffee Talk Tokyo" width="320">

# Coffee Talk Tokyo Vita

*Every cup holds a story. Now, on PlayStation Vita.*

An unofficial native Unity backport by **Wolff's Room**.

<a href="https://github.com/WolffsRoom/CoffeeTalkTokyoVita/releases"><img src="https://img.shields.io/github/downloads/WolffsRoom/CoffeeTalkTokyoVita/total?style=for-the-badge&color=blue&logo=github" alt="Downloads"></a>
<a href="https://github.com/WolffsRoom/CoffeeTalkTokyoVita/releases"><img src="https://img.shields.io/badge/RELEASE-COMING%20SOON-orange?style=for-the-badge&logo=github" alt="Public release: coming soon"></a>
<br>
<img src="https://img.shields.io/badge/DEMO-v0.33-brightgreen?style=for-the-badge" alt="Internal demo v0.33">
<img src="https://img.shields.io/badge/FULL-v0.4-ffc107?style=for-the-badge" alt="Internal full v0.4">
<img src="https://img.shields.io/badge/STATE-DEMO%20PLAYABLE-brightgreen?style=for-the-badge" alt="Demo playable">
<br>
<img src="https://img.shields.io/badge/SOURCE-PC%2FSTEAM-004aa5?style=for-the-badge&logo=steam&logoColor=white" alt="Source: PC Steam">
<img src="https://img.shields.io/badge/PLATFORM-PS%20VITA-003791?style=for-the-badge&logo=playstation&logoColor=white" alt="Platform: PS Vita">
<img src="https://img.shields.io/badge/ENGINE-UNITY%202017-222222?style=for-the-badge&logo=unity&logoColor=white" alt="Unity 2017">
<br>
<img src="https://img.shields.io/badge/BUILD-NATIVE%20IL2CPP-555555?style=for-the-badge" alt="Native IL2CPP">
<img src="https://img.shields.io/badge/STATUS-WORK%20IN%20PROGRESS-ffc107?style=for-the-badge" alt="Work in progress">
<img src="https://img.shields.io/badge/MANUAL-EN%20%2F%20PT--BR-795548?style=for-the-badge" alt="Manual: English and Brazilian Portuguese">

[**Wolff's Store**](https://wolffsroom.github.io/WolffsRoomSite/) · [**Releases**](https://github.com/WolffsRoom/CoffeeTalkTokyoVita/releases) · [**Report an issue**](https://github.com/WolffsRoom/CoffeeTalkTokyoVita/issues) · [**Original game on Steam**](https://store.steampowered.com/app/3161220/)

<a href="assets/vita-screen.png"><img src="assets/vita-screen.png" alt="Coffee Talk Tokyo on PlayStation Vita" width="900"></a>

</div>

---

## Contents

[About](#about-the-project) · [Demo](#about-the-demo) · [Screenshots](#screenshots) · [Controls](#controls) · [Vita glyphs](#custom-vita-glyphs) · [Extra options](#extra-options) · [Manual](#barista-handbook) · [Changes](#port-specific-changes) · [Tools and workflow](#tools-and-development-workflow) · [Structure](#folder-structure) · [Credits](#credits) · [AI notice](#ai-notice)

## About the project

**Coffee Talk Tokyo Vita** is my first Unity port, an independent effort to bring the latest Coffee Talk entry to the PlayStation Vita.

The project backports the original PC/Steam game from **Unity 6 (the Unity 2024 generation)** to **Unity 2017.4.10f1**, the legacy runtime used for this Vita build. Instead of streaming or emulating the PC version, the game is adapted and rebuilt as a native PSP2/IL2CPP application.

My goal is to preserve its pixel art, characters, storytelling, atmosphere, original music and coffee-brewing gameplay as closely as possible, while adapting its interface, controls and resource usage to the handheld.

In the longer term, I would like to bring the entire Coffee Talk series to PS Vita. This project is a first step towards that goal.

## About the demo

<div align="center">
<a href="assets/demo-cover.png"><img src="assets/demo-cover.png" width="720" alt="Coffee Talk Tokyo Vita Demo"></a>
</div>

The free Demo is based on the original [Coffee Talk Tokyo Demo on Steam](https://store.steampowered.com/app/3606110/). It introduces the cafe, characters and brewing system, covering the first day and part of the second day of the story.

| Edition | Internal version | Title ID | Status |
|---|---|---|---|
| **Free Demo** | **v0.33** | CTTK01001 | Playable on physical PS Vita; latest build packaged with the manual, pending final device validation |
| **Full Game** | **v0.4** | CTTK02001 | Separate backport in development; campaign, Endless Mode and save compatibility require further testing |

> [!IMPORTANT]
> The versions above are internal builds, not public releases. The free Demo will be announced through Wolff's Store and GitHub Releases when ready. There is no public Full game download. No release date or completion percentage is being promised.

### Demo-to-Full progression

An experimental save-transfer system exports supported Demo checkpoints and profile data to a shared directory:

    ux0:/data/CoffeeTalkTokyoVitaShared/

The Full edition is designed to import compatible progress into a vacant profile slot without overwriting an existing profile. The end of the Demo has been mapped to the matching point in the Full campaign rather than skipping the rest of the day. End-to-end validation on real hardware is still in progress.

## Screenshots

<table align="center">
<tr>
<td align="center"><a href="docs/screenshots/main-menu.png"><img src="docs/screenshots/main-menu.png" alt="Main menu" width="300"></a><br><sub>Main menu</sub></td>
<td align="center"><a href="docs/screenshots/welcome.png"><img src="docs/screenshots/welcome.png" alt="Welcome" width="300"></a><br><sub>Welcome</sub></td>
<td align="center"><a href="docs/screenshots/dialogue.png"><img src="docs/screenshots/dialogue.png" alt="Story dialogue" width="300"></a><br><sub>Story dialogue</sub></td>
</tr>
<tr>
<td align="center"><a href="docs/screenshots/ingredients.png"><img src="docs/screenshots/ingredients.png" alt="Ingredient selection" width="300"></a><br><sub>Ingredient selection</sub></td>
<td align="center"><a href="docs/screenshots/recipes.png"><img src="docs/screenshots/recipes.png" alt="Recipe list" width="300"></a><br><sub>Recipe list</sub></td>
<td align="center"><a href="docs/screenshots/brewing.png"><img src="docs/screenshots/brewing.png" alt="Brewing" width="300"></a><br><sub>Brewing</sub></td>
</tr>
<tr>
<td align="center"><a href="docs/screenshots/coffee-ready.png"><img src="docs/screenshots/coffee-ready.png" alt="Coffee ready" width="300"></a><br><sub>Coffee ready</sub></td>
<td align="center"><a href="docs/screenshots/chat-history.png"><img src="docs/screenshots/chat-history.png" alt="Dialogue history" width="300"></a><br><sub>Dialogue history</sub></td>
<td align="center"><a href="docs/screenshots/options.png"><img src="docs/screenshots/options.png" alt="Options" width="300"></a><br><sub>Options</sub></td>
</tr>
</table>

<sub>Development captures at 960 × 544. Some screenshots are from earlier builds; UI details and features may differ in the latest version.</sub>

## Controls

<div align="center">
<a href="assets/controls.png"><img src="assets/controls.png" alt="PS Vita control layout" width="960"></a>
</div>

| Input | General gameplay |
|---|---|
| D-pad / left analog stick | Navigate menus, select ingredients and scroll supported lists |
| Cross (X) | Confirm, interact and advance dialogue |
| Circle | Cancel / go back |
| Square | Open the smartphone during dialogue; change hot/cold selection when available during brewing |
| Triangle | Open dialogue history; close it when already open |
| L | Toggle auto-dialogue |
| R (hold) | Fast-forward dialogue when enabled |
| SELECT | Open inventory during supported story gameplay; context-sensitive actions in other screens |
| START | Pause / options; exit prompt from the main menu |
| Right analog stick | Move the camera where supported |
| Front touchscreen | Interact directly with the UI and use supported touch gestures |

Shoulder buttons also switch between brewing and the smartphone, or navigate pages where applicable. Controls are context-sensitive, and the on-screen prompts show the available actions.

### Latte Art

| Input | Action |
|---|---|
| Left analog stick | Move the cursor |
| Square (hold) / touchscreen | Pour, etch or apply the selected stencil |
| D-pad Up | Pour milk |
| D-pad Left | Etch / smudge |
| D-pad Down | Stencils |
| D-pad Right | Reverse flow |
| L / R (hold) | Rotate the cup |
| Triangle | Clear the drawing |
| Cross (X) | Serve |

## Custom Vita glyphs

Two new pixel-art controller glyphs were drawn specifically for this port to match the visual language of the original UI and the physical buttons on the Vita.

<table align="center">
<tr>
<td align="center"><img src="assets/glyphs/select.png" width="92" alt="Custom SELECT glyph"><br><b>SELECT</b></td>
<td align="center"><img src="assets/glyphs/start.png" width="112" alt="Custom START glyph"><br><b>START</b></td>
</tr>
<tr><td align="center">Replaces the original mapped trigger prompt where applicable.</td><td align="center">Identifies pause and options.</td></tr>
</table>

The glyphs were integrated into the game's controller icon resources. Their in-game scale was increased by 30% in Demo v0.32 for improved readability, while the main menu retains its original scale.

## Extra options

Two Vita-specific options are available in the settings and pause menu. Both are saved locally.

| Option | ON | OFF |
|---|---|---|
| **DEV MODE** | Allows skipping unread dialogue and bypasses day-unlock checks for development/testing. It does not add content that is absent from the Demo. | Normal story progression and dialogue-skip rules. Default. |
| **VSYNC / 30 FPS** | Uses VSync with a 30 FPS target, prioritizing stable pacing. Default. | Disables the configured VSync lock and targets 60 FPS. Actual performance depends on the scene. |

DEV MODE is primarily intended for development and regression testing. For a normal playthrough, leave it disabled.

## Barista Handbook

<div align="center">
<table>
<tr>
<td align="center"><a href="assets/manual/cover-en.png"><img src="assets/manual/cover-en.png" width="420" alt="Barista Handbook cover in English"></a><br><b>English</b></td>
<td align="center"><a href="assets/manual/cover-ptbr.png"><img src="assets/manual/cover-ptbr.png" width="420" alt="Manual do Barista cover in Brazilian Portuguese"></a><br><b>Português Brasileiro</b></td>
</tr>
</table>
</div>

The **Barista Handbook** is an unofficial, 38-page digital manual created for the Vita port. It includes a guide to drinks, story-day routes, endings and original-game achievements. It contains spoilers for the Full game.

- English and Brazilian Portuguese editions.
- Native 960 × 544 page artwork.
- Designed for the PS Vita LiveArea manual viewer.
- Included in the Demo v0.33 VPK under <code>sce_sys/manual/</code>, with integration prepared for the next Full build.

To view the manual, open the game's LiveArea and select the manual icon. The packaged page files have passed integrity checks; on-device viewer validation remains pending.

<div align="center">
<a href="assets/manual/contents-en.png"><img src="assets/manual/contents-en.png" width="480" alt="Preview of the Barista Handbook"></a>
</div>

The handbook covers original-game achievements; this does not imply PSN trophy support in the Vita port. Guide references are listed in [Credits](#credits).

## Port-specific changes

| Area | Vita adaptation |
|---|---|
| Rendering | Native 960 × 544 output, compatible shaders, repaired alpha composition, optimized texture formats and auxiliary render targets |
| Controls | Physical input, touch, native on-screen keyboard, contextual remapping and Vita-specific glyphs |
| Animation | Spine compatibility, reduced unnecessary transform updates and background-object pooling |
| Dialogue | Reused TextMeshPro buffers, incremental glyph reveal, deferred history layout and optimized typing sounds |
| Audio / video | Adapted OGG streaming, native-compatible H.264 video assets and Vita-specific playback handling |
| Latte Art | Lightweight 2D fluid approximation with milk spreading, etching, flow direction, cup rotation and five original stencil masks |
| Presentation | Custom Wolff's Room startup/loading presentation, menu artwork and dedicated LiveArea assets |
| Memory | Compressed textures, cropped font atlas regions with glyphs preserved, reusable buffers and reduced allocation pressure |
| Diagnostics | Frame-time statistics, profiling of dialogue/Spine operations and persistent logs |
| Saves | Experimental Demo-to-Full checkpoint transfer |

### Recent development history

| Demo | Highlights |
|---|---|
| **v0.33** | Manual integration; TMP source-index mapping; deferred dialogue-history updates; reduced fade and telemetry allocations |
| **v0.32** | Larger START/SELECT glyphs; reusable text buffers; optimized dialogue sounds and portrait rendering |
| **v0.31** | Lightweight fluid dynamics for Latte Art; object pooling; frame-time percentiles; staged exit handling |
| **v0.30** | Direct 2D Latte Art rendering instead of the expensive auxiliary fluid camera |
| **v0.29** | Latte Art collision crash fixes and initial Demo-to-Full transfer support |

### Performance goals

The target is **stable 30 FPS**, with **60 FPS where the hardware allows**. The work focuses on consistent frame times, not just average FPS. Dialogue, character instantiation, brewing and UI transitions are still being profiled and improved.

Recent performance optimizations are implemented within Unity and its IL2CPP pipeline, without adding new external performance plugins or requiring CapUnlocker.

## Tools and development workflow

This is a compatibility backport, not a clean-room recreation. It reconstructs compatible Unity project assets from the original PC game and adapts them to a legacy engine and the Vita's hardware constraints.

| Tool / technology | Role |
|---|---|
| **AssetRipper** | Recovery of Unity assets and serialized project data for compatibility analysis |
| **Unity 6 source data** | Original modern scene, script and asset formats |
| **Unity 2017.4.10f1** | Compatible project editor and native PSP2 player build |
| **C# / IL2CPP** | Adapted gameplay scripts compiled to native ARM code |
| **PSP2 SDK 3.570** | Native target compilation, linking and application packaging in the local development environment |
| **Mono.Cecil / Roslyn** | Compatibility patches and diagnostic compilation of managed assemblies |
| **Python, PowerShell and Node.js** | Asset conversion, reference audits, build orchestration and VPK validation |
| **Spine, TextMeshPro, Fungus, OSA and InControl** | Original middleware and gameplay systems adapted to the legacy runtime |
| **Vita3K and physical PS Vita** | Development and hardware validation |

~~~text
Original PC/Steam game (Unity 6)
          |
          v
Asset recovery and compatibility analysis
          |
          v
Unity 2017 project reconstruction
          |
          +-- Scene and asset serialization
          +-- Scripts and middleware compatibility
          +-- Vita input, graphics, audio and memory
          |
          v
PSP2 / IL2CPP native build
          |
          v
VPK packaging + LiveArea + digital manual
          |
          v
Vita3K / physical PS Vita testing
~~~

The original Windows AssetBundles are not used directly on Vita. Assets are rebuilt for the target platform, modern Addressables-dependent scene paths are adapted to local scene loading, and incompatible runtime APIs and serialized references are migrated.

The native build is audited for required files, texture formats, audio links and manual integrity before device testing.

## Folder structure

### Public repository

~~~text
CoffeeTalkTokyoVita/
├── README.md
├── assets/
│   ├── demo-cover.png
│   ├── vita-screen.png
│   ├── controls.png
│   ├── glyphs/
│   │   ├── select.png
│   │   └── start.png
│   └── manual/
│       ├── cover-en.png
│       ├── cover-ptbr.png
│       └── contents-en.png
└── docs/
    └── screenshots/
        ├── main-menu.png
        ├── welcome.png
        ├── dialogue.png
        ├── ingredients.png
        ├── recipes.png
        ├── brewing.png
        ├── coffee-ready.png
        ├── chat-history.png
        ├── options.png
        └── demo-01.png ... demo-04.png (legacy captures)
~~~

### Local development workspace

The following folders belong to the private development workspace, not the public repository.

~~~text
CoffeeTalkTokyoVita/
├── OriginalProject/               # Recovered Demo project
├── Port2017/                      # Working Unity 2017 Demo project
│   ├── Assets/
│   └── ProjectSettings/
├── FullPort/
│   ├── OriginalProject/           # Separate Full recovery
│   ├── Port2017/                  # Working Full Unity 2017 project
│   ├── Tools/
│   └── Build/
├── Assets/
│   ├── README/
│   │   └── Prints/
│   ├── Glifos/                    # Controller glyph artwork
│   ├── LiveArea/
│   └── manual/
│       ├── en/
│       ├── ptbr/
│       └── sce_sys/manual/
├── Tools/                         # Conversion, audits and build scripts
├── Build/                         # Demo VPK outputs
├── logs/                          # Device test logs
└── Port2017-CompatibilityBackup/  # Compatibility backups
~~~

### Reporting issues

When reporting a problem, include the build version, steps to reproduce, a screenshot or short video if possible, and the relevant logs from:

    ux0:/data/CoffeeTalkTokyoVita/

Use [GitHub Issues](https://github.com/WolffsRoom/CoffeeTalkTokyoVita/issues). Remove any personal information from logs before sharing them.

## Credits

### Original game

- **Chorus Worldwide Games and Toge Productions** — original development of Coffee Talk Tokyo.
- **Chorus Worldwide Games** — original publisher.
- **The original Coffee Talk Tokyo development team** — writing, character design, artwork, music, sound, localization and the original gameplay experience.

Please support the creators by purchasing the [official game on Steam](https://store.steampowered.com/app/3161220/).

### PS Vita adaptation

- **Wolff's Room** — unofficial port, technical adaptation, compatibility work, Vita-specific controls, interface and glyph artwork, LiveArea design, testing and handbook preparation.
- **PS Vita homebrew community** — knowledge, documentation, tools, testing and continued support for the platform.
- **Unity and the original middleware/tool developers** — the engine, libraries and development technologies that made this project possible.

### Handbook references

- [The Wayside — Coffee Talk Tokyo trophy guide](https://thewayside.no/guides/trophies/coffee-talk-tokyo)
- [GAMES.GG — Best drinks guide](https://games.gg/coffee-talk-tokyo/guides/coffee-talk-tokyo-best-drinks-guide/)
- [Bonus Action — Walkthrough and drink recipes](https://bonus-action.com/guides/coffee-talk-tokyo-complete-walkthrough-all-drink-recipes-faq/)

These community guides were used as references when preparing the unofficial handbook. Routes and achievement requirements may need further verification in the Vita version.

## AI Notice

**ChatGPT Plus (OpenAI)** was used as an AI-assisted development tool during the creation of this unofficial port.

AI assistance contributed to code analysis, compatibility research, scripting, troubleshooting, debugging, optimization proposals, documentation and handbook preparation. Development decisions, project integration, hardware testing and publication remain the responsibility of Wolff's Room. AI-generated suggestions and code are subject to verification, and remaining issues are documented openly.

This notice refers to the porting process, not the creation of the original Coffee Talk Tokyo game. ChatGPT and OpenAI are not the original game's developers or publishers and do not sponsor or endorse this project.

## Disclaimer

Coffee Talk Tokyo and its original artwork, characters, music, dialogue and other game content belong to their respective rights holders.

This repository is a lightweight public project page, not a distribution of the proprietary Unity source project, commercial game data or licensed SDK files. The project is independent and unofficial; it is not affiliated with or endorsed by Chorus Worldwide Games, Toge Productions, Sony Interactive Entertainment or Unity.

<div align="center">

---

*Wolff's Room · Made for fans, by fans.*

**Every cup holds a story.**

</div>

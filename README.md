<div align="center">

<img src="https://github.com/user-attachments/assets/f0e9902a-68a0-4cb0-9854-643064db10a3" alt="Coffee Talk Tokyo" width="320">

# Coffee Talk Tokyo Vita

*An unofficial native Unity backport for PlayStation Vita.*

[![Status](https://img.shields.io/badge/Status-Work%20in%20Progress-orange?style=flat-square)](https://github.com/WolffsRoom/CoffeeTalkTokyoVita)
[![Platform](https://img.shields.io/badge/Platform-PS%20Vita-003791?style=flat-square)](https://github.com/WolffsRoom/CoffeeTalkTokyoVita)
[![Engine](https://img.shields.io/badge/Engine-Unity%202017-222222?style=flat-square)](https://unity.com/)

[**Wolff's Room**](https://wolffsroom.github.io/WolffsRoomSite/) · [**Releases**](https://github.com/WolffsRoom/CoffeeTalkTokyoVita/releases) · [**Report an issue**](https://github.com/WolffsRoom/CoffeeTalkTokyoVita/issues)

</div>

---

<div align="center">
  <a href="assets/demo-cover.png"><img src="assets/demo-cover.png" alt="Coffee Talk Tokyo Vita demo announcement" width="720"></a>
</div>

## About

**Coffee Talk Tokyo Vita** is a work-in-progress backport of **Coffee Talk Tokyo** for PlayStation Vita. I'm adapting the original Unity project from the modern **Unity 6 / 2024 generation** to **Unity 2017.4.10f1**, which supports native Vita (PSP2) builds.

This is my **first Unity port**. Rather than emulating the PC game, the goal is to adapt its scenes, gameplay systems, controls, assets, and presentation to run natively on the handheld.

My longer-term ambition is to bring the **Coffee Talk series** to PS Vita. Starting with this newer entry is an experiment in what the hardware and the legacy Unity runtime can support.

## Development status

| Edition | Latest internal build | Current status |
|---|---|---|
| **Free Demo** | **v0.33** | Playable on real PS Vita hardware; latest build compiled successfully and is undergoing final compatibility and performance testing |
| **Full Game** | **v0.4** | Separate backport in development; campaign, Endless Mode and save compatibility still require further testing |

> [!IMPORTANT]
> These are internal development builds, not public releases. The free demo will be available through [Releases](https://github.com/WolffsRoom/CoffeeTalkTokyoVita/releases) and Wolff's Store once it is ready. The Full edition is not available for download.

## Features and progress

- Native PS Vita rendering at **960 × 544**, using Unity 2017 and IL2CPP rather than PC emulation.
- Physical controls, touchscreen input, PlayStation button prompts and the Vita on-screen keyboard for entering the barista's name.
- Story dialogue, newspaper screens, drink preparation, smartphone interface and dialogue history.
- Reworked Latte Art for Vita, with milk flow, etching, rotation, reverse flow and the original stencil masks. Its lightweight fluid simulation is an adaptation of the original physics.
- Custom Wolff's Room startup and loading presentation, alongside dedicated LiveArea artwork.
- Optimized texture formats, font atlases, audio streaming, dialogue rendering, background animations and memory management.
- VSync and development diagnostics, with ongoing frame-time optimization targeting stable 30 FPS and up to 60 FPS where possible.

### In-game manual

A dedicated **38-page digital manual** in English and Brazilian Portuguese has been integrated into the Demo v0.33 VPK. It is packaged under `sce_sys/manual/` for access through the Vita's LiveArea manual viewer.

The same manual is prepared for the next Full build. On-device manual viewer validation is still pending.

### Demo-to-Full save transfer

An experimental shared-save system is being developed so players can carry their demo progress into the Full edition without starting over.

The Demo exports supported checkpoints and profile data to a shared storage directory. The Full edition imports the data into an empty profile slot without overwriting existing saves. The intended continuation point after completing the Demo is mapped to the corresponding dialogue in the Full campaign.

End-to-end validation on real hardware is still in progress. Back up your save data before testing development builds.

## Recent development changes

| Demo version | Highlights |
|---|---|
| **v0.33** | Digital manual integration, improved TextMeshPro character mapping, deferred dialogue-history layout updates and reduced temporary allocations |
| **v0.32** | Larger START and SELECT prompts in gameplay, optimized dialogue vertex updates, audio playback and portrait rendering |
| **v0.31** | Lightweight fluid dynamics for Latte Art, background object pooling, staged game-exit handling and frame-time diagnostics |
| **v0.30** | Direct 2D Latte Art rendering, removing the costly auxiliary fluid camera |
| **v0.29** | Latte Art crash fixes and initial Demo-to-Full checkpoint transfer support |

### Current focus

- Stabilizing frame times during dialogue, brewing, character loading and UI transitions.
- Reducing unnecessary Canvas rebuilds, Spine animation overhead and memory allocations within Unity/IL2CPP.
- Validating the newest Demo build, LiveArea manual and game-exit behavior on physical Vita hardware.
- Continuing Full campaign and Endless Mode compatibility work, including Demo save import.

Performance varies by scene. A locked 60 FPS experience is a development goal, not a current guarantee. No new external performance plugins are required by the recent optimization work.

## Screenshots

<table align="center">
<tr>
<td align="center"><a href="docs/screenshots/demo-01.png"><img src="docs/screenshots/demo-01.png" alt="Coffee Talk Tokyo Vita demo screenshot 1" width="400"></a></td>
<td align="center"><a href="docs/screenshots/demo-02.png"><img src="docs/screenshots/demo-02.png" alt="Coffee Talk Tokyo Vita demo screenshot 2" width="400"></a></td>
</tr>
<tr>
<td align="center"><a href="docs/screenshots/demo-03.png"><img src="docs/screenshots/demo-03.png" alt="Coffee Talk Tokyo Vita demo screenshot 3" width="400"></a></td>
<td align="center"><a href="docs/screenshots/demo-04.png"><img src="docs/screenshots/demo-04.png" alt="Coffee Talk Tokyo Vita demo screenshot 4" width="400"></a></td>
</tr>
</table>

<sub>Development captures at 960 × 544. Visuals and features are subject to change before release.</sub>

## Technical overview

```text
Coffee Talk Tokyo (modern Unity)
             |
   Compatibility backport
             |
      Unity 2017.4.10f1
             |
       PSP2 / IL2CPP
             |
      PlayStation Vita
```

The backport adapts the original gameplay systems to the legacy Unity runtime and uses Vita-compatible shaders, compressed textures, optimized audio and hardware-specific input handling. Recent optimizations are implemented within the Unity project and its IL2CPP pipeline.

This repository is a **lightweight public project page** for progress, screenshots and eventual release information. The full proprietary Unity project, commercial game data, and licensed development SDK files are **not distributed here**.

## Credits and legal

- **Toge Productions and the original Coffee Talk Tokyo development team** — original game and creative work.
- **Wolff's Room** — unofficial PS Vita backport and compatibility work.
- **Unity** — game engine.

Coffee Talk Tokyo and all original artwork, characters, music, dialogue and game content remain the property of their respective rights holders. This is an independent, unofficial fan project and is not endorsed by the original creators, Sony or Unity. Please support the official game.

<div align="center">

---

*Wolff's Room · Made for fans, by fans.*

</div>

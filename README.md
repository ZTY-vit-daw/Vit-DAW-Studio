<div align="center">

# Vit DAW

**An AI digital audio workstation where the agent and the workstation share one audio engine**

[中文](README.zh-CN.md) · [Download](#download) · [Three workflows](#three-workflows) · [Citation](#citation)

</div>

*The detailed docs are in Chinese for now. This page covers the essentials, and the interface is currently Chinese.*

You describe what you want in musical terms. The agent reads the current state of the project, proposes a plan with its reasons, and acts only after you confirm. Every change lands on real tracks and clips in the open project, where it can be read back and undone. You then decide the next step from what the project shows and what you hear.

[![Vit conversation view: the agent opens a project and checks each switching condition](assets/project-opening.png)](assets/project-opening.png)

<p align="center"><img src="assets/daw-timeline.png" alt="Vit project window with four tracks: melody, bass, accompaniment and a generated song" width="74%"></p>

<p align="center"><sub>Screenshots of version 1.2. Top: conversation view. Bottom: project window, cropped.</sub></p>

## Research question

Vit is the prototype behind the master's thesis 《人工智能数字音频工作站Vit的开发实践》 (Sichuan Conservatory of Music). The thesis asks how AI can take part in forming goals, organising means and revising results in music production, and how a creator interacts, negotiates and adjusts the workflow with it.

Vit is designed so that the agent and the workstation are one system, and three kinds of production task connect in a single project:

- **Mixing** — balance, level, frequency and dynamics between parts
- **Arranging** — notes, clips and the organisation of parts
- **Generation** — material obtained under specific musical conditions; generated audio becomes a clip that can be edited further

The three have no fixed order and are combined as the work needs.

## Three workflows

All three come from real production sessions. Each states what was actually done and what was not.

### 1. Lesson session: the agent speaks first

In a lesson session (乐局) the agent proposes the first move, and the creator decides where to go. The bundled lesson, "Melody writing" from a high-school music textbook, runs to 21 steps.

[![Start page: the agent opens with a question and three suggested next steps](assets/launcher.png)](assets/launcher.png)

<p align="center"><sub>Start page</sub></p>

| | |
|---|---|
| What you do | Listen, answer and write, following the prompts. You can interrupt at any point and ask, for example, what a question means. |
| What the software does | The agent makes the first move and guides you step by step. Saying "change the timbre" changes the instrument in the project; it does not play a different audio file. While you write, it points out which line fails a requirement (for example, "stepwise motion must stay within a fifth") and leaves the edit to you. |
| Result | Every note, track and audition lands in the live project. After you submit, the program computes the range, the counts of steps and leaps, and the direction changes, and passes them to the model for judgement. |

The 21 steps were run end to end by an automated script on the 1.2 runtime (regression of 2026-12-06, all passed). The parts sent to a model depend on a language-model service you configure yourself.

### 2. Conversation view: ask in musical terms, read back and check

The starting point is an eight-bar melody already written into the project. The agent proposed an arrangement and wrote a bass clip and an accompaniment clip. The author judged that the first accompaniment covered only the last four bars and was too rough; after revision the bass has 14 notes and the accompaniment 23. The author then asked for a read-only check:

> Read-only check, do not modify the project: which notes are in the bass clip (clip 1040) on Track 1013 and the accompaniment clip (clip 1041) on Track 1016? List pitch, onset, duration and velocity.

![Conversation view: a read-only readback of the notes in the bass and accompaniment clips](assets/conversation-readback.png)

| | |
|---|---|
| What you do | State in one sentence what to check, and say that the project must not be modified. |
| What the software does | The agent reads the clips without changing them and lists the notes by pitch, onset, duration and velocity. |
| Result | The notes of both clips can be read back line by line in the conversation view, for the author to compare with the score and the listening. |

A readback is there for the creator to check; it is not the authority. In this round the agent reported 20 notes for an accompaniment clip that has 23. The author pointed it out and the agent re-checked. The actual state of the project is what the engine reads.

### 3. Third-party plug-ins: semantic control, readback and in-project rendering

| | |
|---|---|
| What you do | Ask the agent to plan equalisation for the melody. |
| What the software does | The agent loads FabFilter Pro-Q 3, writes the gain of one band, and reads the parameters back. |
| Result | On the product's parameter surface, Band 1 was set to 250 Hz / −2 dB / Q 1.000. The readback matched item by item, and the measured change at 200–300 Hz was −1.93 dB. The project was rendered in place before, after and after restoring (82 seconds, 48 kHz / 24-bit); the restored render is sample-identical to the pre-processing render. |

![Pro-Q 3: the attenuation curve at 250 Hz, −2 dB](assets/proq3-eq-250hz.png)

**A boundary that needs saying:** the audible step was performed on the product's parameter surface, not in the conversation. The gain the agent wrote on its own, through the conversation path, landed on a band that was not enabled. The frequency stayed at the default of 1000 Hz, the parameter read back successfully, and the sound did not change. Judgement, parameter readback and listening confirmation still need a person in between. Third-party plug-ins are not bundled and require your own licence.

## Download

**Vit DAW Edu 1.2.0** · Windows x64

| | |
|---|---|
| Installer | `Vit_DAW_Edu_1.2_Setup.exe` (1,030,247,470 bytes, about 982 MiB) |
| SHA256 | `63135a94d2b0c85cd5912390c25b1e4da37223b8c2c6f450ad79a6eb179806d8` |
| Download | [GitHub Release v1.2.0](https://github.com/ZTY-vit-daw/Vit-DAW-Studio/releases/tag/v1.2.0), which also carries the corresponding source, licence texts and checksums |

- **System requirements:** Windows 10 (1809 or later) or Windows 11, x64. Installing and uninstalling need administrator rights.
- **Bundled:** the "Melody writing" lesson, an example project, the Godot runtime and bundled sound sources. Godot does not need to be installed separately.
- **Not bundled:** a language-model API key (configure your own for conversation and explanation), the YuE2 generation engine, and third-party plug-ins.
- Known issues and verification status are in the [release notes](docs/release-notes-1.2.0.zh-CN.md) (Chinese).

## Quick start

1. Run the installer and follow the wizard. Missing VC++ runtimes, WebView2 and Surge XT are installed along the way, with one UAC prompt in total.
2. Start from the desktop icon, the Start menu entry "Vit DAW Edu", or `启动VitDAW.cmd` in the install folder. The first start takes a few extra seconds.
3. To enable conversation and explanation, put your own model service URL, API key and model name in `%USERPROFILE%\.vit\config.json`. Without it, local lessons, scoring, the editor and auditioning still work.

Full steps, self-check and port requirements: [quick start](docs/quickstart.zh-CN.md) (Chinese).

## What is inside

- **Conversation view:** project cards, plans with reasons, and actions waiting for your confirmation. You can switch the permission scope or ask for a read-only check.
- **Project workbench:** tracks, clips, envelopes and meters. Manual editing and agent operations change the same project.
- **Project history:** project states are recorded as worktrees and branches, and can be checked out and rolled back.
- **Third-party plug-ins:** loads VST3 plug-ins, writes parameters from musical intent, and reads the actual values back.
- **Lesson sessions:** a course flow guided by the agent. The bundled lesson is "Melody writing" (listen and answer, write, scoring).
- **Library, macro control and score panels.**

## Architecture at a glance

```mermaid
flowchart LR
    U["Creator"] --> W["VitShell main window<br/>conversation view<br/>start page · project history"]
    W <-->|"HTTP"| A["Agent (Go)<br/>conversation orchestration<br/>observation layer<br/>permissions · CAS · idempotency"]
    A <-->|"ZMQ"| K["Audio engine (C++)<br/>Tracktion Engine / JUCE<br/>project state · audio<br/>VST3 host"]
    A <-->|"UDP"| D["DAW front end (Godot)<br/>tracks · clips · timeline"]
    A <--> L["Language-model service<br/>user-configured API"]
    K <--> D
```

Schematic diagram. Responsibilities, ports and the three technical problems are described in [Architecture](docs/architecture.zh-CN.md) (Chinese).

## Author

Vit is designed and developed by Zhang Tongyue (张彤悦), a master's student at the School of Music Engineering, Sichuan Conservatory of Music, whose research direction is AI music.

The thesis gives three design contributions:

1. **Designing the agent and the workstation as one system.** The graphical workbench and the agent connect to the same audio engine, so manual edits and agent operations both show up in the current tracks and clips.
2. **Observation material obtained on demand.** Sound and project state are organised as observations oriented to different musical questions. The model selects and combines them for the task at hand, so that its judgements land on specific tracks, sections and processing points.
3. **Semantic control of third-party plug-ins with verification of the result.** Musical intent is mapped to plug-in parameters by processing type. Control conditions are checked against the current instance, and the actual values are read after writing.

## Citation

Software:

> 张彤悦. Vit DAW: 版本 1.2.0[CP/OL]. 2026. https://github.com/ZTY-vit-daw/Vit-DAW-Studio/releases/tag/v1.2.0

Citation details for the thesis 《人工智能数字音频工作站Vit的开发实践》 will be added once it is finalised.

```bibtex
@software{zhang_vit_daw,
  author  = {Zhang, Tongyue},
  title   = {Vit DAW},
  year    = {2026},
  version = {1.2.0},
  url     = {https://github.com/ZTY-vit-daw/Vit-DAW-Studio/releases/tag/v1.2.0}
}
```

The same information is in [CITATION.cff](CITATION.cff).

## Source code

Vit DAW is free and open-source software. The corresponding source of each release is attached to that release as three archives: the main repository (agent, audio engine, extensions and packaging scripts), the DAW front end, and the Tracktion Engine / JUCE dependency. A development snapshot of the main repository is at [ZTY-vit-daw/Vit-DAW](https://github.com/ZTY-vit-daw/Vit-DAW) and may lag behind the releases.

## Licence

Vit DAW is licensed under the [GNU Affero General Public License v3](LICENSE) (AGPL-3.0-or-later). You may use, modify and redistribute it freely, provided that derivative works carry the same licence and that you make the corresponding source available.

The licence is AGPL because the audio engine links JUCE 8 (AGPLv3 or commercial) and Tracktion Engine (GPL3 or commercial); this project uses their open-source option.

Third-party components in the installer remain under their own licences; see the [third-party notices](THIRD_PARTY_NOTICES.md) (Chinese). Documentation and images in this repository are licensed under CC BY-NC-ND 4.0.

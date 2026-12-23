<div align="center">
  <img src="assets/brand/readme-hero.svg" alt="Resolve Color Atelier Skill" width="100%">
</div>

<div align="center">

[中文](README.md) · **English**

# Finish cinema-grade post-production without knowing DaVinci Resolve.

### Complete full-chain ACES and Dolby Vision without color-management expertise.

**Resolve Color Atelier is a beginner-first Codex Agent Skill for creators.**  
Tell it where your footage is, what you want to express and where the film will be published. The Skill owns the professional judgment and route planning, and guides you step by step as you operate DaVinci Resolve manually through the complete ACES pipeline and full-chain Dolby Vision production. The **free edition already contains the complete ACES pipeline breakdown and full Dolby Vision production specification** — following it step by step is enough to produce a high-standard finished film, with nothing held back. The paid edition only adds an MCP execution layer and interface components so an AI can operate DaVinci Resolve fully automatically, end to end. See “Free edition vs paid edition” below.

[![Agent Skill](https://img.shields.io/badge/AGENT_SKILL-CODEX-7469F7?style=for-the-badge&labelColor=10131C)](SKILL.md)
[![Zero to Master](https://img.shields.io/badge/ZERO_TO_MASTER-GUIDED_BY_SKILL-D6A15D?style=for-the-badge&labelColor=10131C)](SKILL.md)
[![ACES End to End](https://img.shields.io/badge/ACES-END_TO_END-45C9C2?style=for-the-badge&labelColor=10131C)](references/aces.md)
[![Dolby Vision Full Chain](https://img.shields.io/badge/DOLBY_VISION-FULL_CHAIN-111827?style=for-the-badge&labelColor=10131C)](references/hdr-dolby-vision.md)

</div>

---

## You create. The Skill handles the pipeline.

Conventional tutorials ask you to understand RAW, Log, IDTs, ODTs, gamuts, transfer functions, tone mapping, Dolby profiles and metadata before you are allowed to make a film. Resolve Color Atelier works in reverse: **first understand what you want to achieve, then translate that intent into the right professional route.**

| Where you are today | What the Skill does for you |
|---|---|
| You do not know DaVinci Resolve and freeze when you see its pages and menus | Guides you from project creation and media import through timeline setup, editing, grading and rendering, one current action at a time, with a clear description of what you should see afterward |
| You do not know how RAW, ProRes and phone HDR differ | Reads the media evidence, separates codec from color signal, and decides on camera RAW decoding, input gamut, transfer function and whether a conversion is needed |
| You do not know what ACES is, but the film needs a cinema-grade ACES workflow | Builds the entire chain from input to output: project, version, IDTs, working space, grading, output transforms, SDR/HDR and handoff |
| You do not understand PQ, HLG or L1/L8, but want Dolby Vision | Derives the Profile from the platform and playback target, creates the HDR master image, target mapping, metadata, master and final deliverable, then guides device QC |
| You cannot describe a grade beyond “clean, cinematic, premium” | Turns that feeling into exposure, skin tone, contrast, color relationships, shot matching, texture and HDR light allocation with reasoned aesthetic choices |
| You do not understand why a setting must change | Explains what problem each transform solves, its input and output, and what goes wrong when it is misused |
| You are afraid of damaging the project or export | Starts with read-only inspection, preserves camera originals and the existing project, works in a copy, then verifies results through file probes, device playback and QC records |

> **Your input is intent. Orchestrating the professional pipeline is the Skill's job.**

## Flagship 1｜Complete a cinema-grade ACES workflow from zero

You do not need to know what an IDT or ODT is beforehand. Simply tell the Skill: **“I want to make this film in ACES.”**

The Skill takes ownership of the complete route:

```mermaid
flowchart LR
    A[RAW · Log · ProRes<br/>Phone HDR · SDR] --> B[Identify every source]
    B --> C[ACEScct project<br/>Version and working space]
    C --> D[Correct IDT<br/>Camera or signal → ACES]
    D --> E[Technical normalization<br/>Exposure · white balance]
    E --> F[Shot matching and aesthetic grading<br/>ACES-aware tools]
    F --> G[Output transforms<br/>Rec.709 · PQ · HLG]
    G --> H[Final masters · SDR/HDR<br/>AMF / ACES exchange]

    classDef input fill:#162033,stroke:#6E8EFF,color:#EEF3FF
    classDef core fill:#18262A,stroke:#45C9C2,color:#EEF8F6
    classDef output fill:#2A231A,stroke:#D6A15D,color:#FFF7E8
    class A,B input
    class C,D,E,F,G core
    class H output
```

### Professional decisions owned by the Skill

- Determines whether ACES fits the project; a simple SDR project is not pushed into unnecessary complexity merely because ACES sounds advanced.
- Builds the ACEScct project and selects the ACES version. It locks to a partner's version when required, and otherwise evaluates the current **ACES 2.0** workflow.
- Matches an IDT to the real identity of every RAW, Log or already processed ProRes source. Ordinary ProRes is not treated as sensor RAW, and camera LUTs, IDTs and manual CSTs are not stacked into duplicate transforms.
- Grades exposure, white balance, contrast, skin, saturation and shot matching with ACES-aware tools. Conventional Rec.709 creative LUTs are handled within their real input and output domains.
- Sets the correct output transform for Rec.709, PQ, HLG or other targets instead of exporting a file and casually rewriting its tags.
- Explains and handles AMF, ACES versions, output transforms and intermediate responsibilities when a team or VFX handoff needs them.

**You receive a reproducible ACES project, a trustworthy image and deliverable files, not just a list of IDT and ODT terminology.**

## Flagship 2｜Complete full-chain Dolby Vision production from zero

You only need to tell the Skill: **“I want to make Dolby Vision for my target platform.”**

The Skill plans backward from delivery and treats Dolby Vision as an end-to-end production system covering image, dynamic metadata, mapping, packaging and playback.

### Phase 1 · Derive the technical route from the destination

| Your goal | Route evaluated by the Skill |
|---|---|
| Mobile, short-form video and UGC HDR ecosystems | Evaluates **HLG → Dolby Vision Profile 8.4**, keeps a sound SDR version and checks current platform support |
| Compatibility with both HDR10 and Dolby Vision devices | Evaluates **PQ → Profile 8.1**, confirming base-layer compatibility and whether the platform preserves dynamic information |
| Formal masters, OTT and shot-by-shot artistic mapping | Plans **PQ grading → analysis/trims → Profile 5 or Dolby Vision IMF/XML**, clearly separating service masters from directly encoded files |

### Phase 2 · Build a trustworthy HDR master image

- Separates HLG, PQ, HDR10, HDR10+ and Dolby Vision, and avoids decoding an iPhone Dolby file as if it were PQ.
- Builds the HDR project with Resolve Color Management and DaVinci Wide Gamut, setting matching output, monitoring and graphics white for the PQ or HLG route.
- Treats HDR as the **allocation of brightness**, not a global lift: practical lights, reflections, metal, sky and skin each occupy the correct tonal layer.
- Once the HDR master holds, maps and trims each shot for SDR or lower-luminance targets. A simple exposure pull does not replace creative judgement.

### Phase 3 · Enter Dolby metadata and mapping

- Organizes analyzed content on V1. Overlaps, transparency, titles and composites are represented as a single compound where the current manual requires it.
- Runs **L1 automatic analysis** after final picture and overlays are complete, explaining which information is shot-based analysis and which is generated per frame during encoding.
- With a Dolby license, uses **L3/L8** and other artistic trims to improve target mapping. Without one, it still completes the supported automatic chain and clearly states the boundary around manual trims.
- When a primary grade changes blacks or peak highlights substantially, rechecks mapping and decides whether re-analysis is required.

### Phase 4 · Outputs, masters and real playback

- Delivers H.265 review/UGC files, Dolby Vision IMF or MXF, or TIFF/EXR masters with Dolby XML according to the chosen route.
- Separates review files, social publishing files, OTT service masters and long-term archives. “It plays” does not mean “the platform accepts it as a master.”
- Checks profile, metadata, framing, duration, audio and representative shots, then verifies playback on supported Dolby hardware, regular HDR/HLG devices and SDR devices.

> The Skill does not skip hardware, licensing or platform requirements. It first checks what you actually have, then completes the highest-grade route possible under those conditions. Missing capabilities are explained before you reach the final step.

## From the first sentence to the final master｜Guided delivery

```text
You say: where the footage is, what the story is, who it is for and where it will be published.
  ↓
Codex inspects media and project state read-only. No unverified guesses.
  ↓
The Skill selects ACES, Dolby Vision or another more appropriate route.
  ↓
One step at a time: project → import → edit → grade → map → export.
  ↓
Every step explains: why it matters, where to act, what success looks like and how to diagnose failure.
  ↓
File QC + target-device QC + explicit list of unverified items.
```

### Start like this

**For ACES:**

```text
Use $resolve-color-atelier-skill. I know nothing about DaVinci Resolve or ACES.
My footage is in "FOOTAGE DIRECTORY". Start with project setup and guide me step by step
through a cinema-grade ACES finish and export.
```

**For Dolby Vision:**

```text
Use $resolve-color-atelier-skill. I do not understand color management or Dolby Vision.
My footage is "DEVICE AND FILES", and I want to publish to "TARGET PLATFORM".
Guide me through full-chain Dolby Vision production and delivery.
```

**When you do not know which route fits:**

```text
Use $resolve-color-atelier-skill. I only know where my footage is and what I want to create.
Decide whether SDR, ACES or HDR/Dolby Vision fits me, then guide me through the most
appropriate professional workflow in plain language.
```

## Why it can guide a beginner through a professional pipeline

Resolve Color Atelier turns professional knowledge into a Skill system that Codex can load for the current task, verify against evidence and constrain with explicit decisions.

| Layer | Responsibility |
|---|---|
| **Zero-baseline delivery contract** | The Skill owns professional defaults. You do not need to learn IDTs, ODTs, profiles or tone mapping first. It advances one safe action at a time |
| **Color-science knowledge base** | RAW, ProRes, HLG, PQ, RCM, ACES 1.x/2.0, Dolby Vision profiles, metadata and delivery are loaded for the problem at hand |
| **Decision guardrails and stop conditions** | No duplicated transforms, no treating a codec as a color space, no calling PQ “Dolby,” and no unverified claim of a master or certification |
| **Evidence and acceptance** | Media-tag probing, project-settings checklists and device playback QC establish facts instead of guesswork |
| **Aesthetic decision system** | Exposure, skin, shot matching, color relationships, texture and HDR light allocation become explainable and executable choices |
| **Step-by-step guidance** | Each stage explains the action, expected behavior and failure handling so a creator who does not know Resolve can keep moving |
| **Story and motion** | Editing rhythm, typography, sound-picture landing points and restrained Fusion motion give the finished film expressive power |

## Aesthetic Compilation｜From a feeling to executable visual language

When a user says only “lonely, restrained, cyan, near-silhouette, nothing influencer-like”, the skill compiles it into reviewable decisions using its built-in lexicon and layered prescription method:

- **Interpretation**: selects Restrained Cyan Solitude or marks generic terms such as “premium” as ambiguous; returns candidates, scores and assumptions.
- **Chinese grading prompt**: locks image invariants, separates deep shadow, deep midtone and diffuse highlights, protects skin independently, restricts cool/warm hue families and neutral blacks, controls microcontrast/diffusion and lists exclusions.
- **Edit/image-to-video prompt** and **English generation prompt**: preserve identity, geometry and material while changing only light organization, color relationships, texture, camera and motion.
- **Resolve intent**: maps the prose to HDR Palette, Curves, Color Warper, skin qualifiers and Texture before entering the still-review grading loop.
- **Original layered look prescription**: turns internalized capability into relative intent for Curve, Density, Split Tone, domain-specific Saturation, Hue Topology, Skin Matrix and Texture/Optics—without depending on third-party LUTs or tutorials.
- **Acceptance**: first-glance focus, luminous top-end, natural skin, readable shadows and non-plastic edges.

Eight structured directions are included: Restrained Cyan Solitude, Clear Natural Documentary, Ivory and Brass Editorial, Warm Film Memory, Steel Low-Key Suspense, Neon Nocturne, Airy Sunlit Lifestyle and Graphite Tech Editorial. See the [compiled cold-cyan example](assets/aesthetic-prompt-example-cold-cyan.md). The definitions, compilation rules, Resolve intent and acceptance criteria are independently authored and maintained here; third-party Skills, tutorials, plugin collections or resource catalogs are not imported.

## Free edition vs paid edition

| | Free edition (this repository) | Paid edition |
|---|---|---|
| Knowledge & spec | **Complete**: full ACES pipeline breakdown, Dolby Vision production specification, grading method, delivery and QC standards | Identical to the free edition |
| Finished-film capability | Follow the guidance manually and produce a high-standard finished film | Identical to the free edition |
| The only difference | You perform each step in Resolve yourself | **Adds an MCP execution layer and interface components** so an AI can operate Resolve fully automatically, end to end: project creation, color management, import and timelines, grading, Dolby analysis, rendering and read-back verification |
| Best for | Creators who want to learn the pipeline and stay in control | Creators who want the AI to do the work fully automatically |

**Buy the paid edition**: email the author at [zhengyuan2779@gmail.com](mailto:zhengyuan2779@gmail.com) with your setup (OS, Resolve version, Studio/free) to get purchase details.

## Repository Contents

```text
resolve-color-atelier-skill/
├── SKILL.md                          # Entry point, zero-baseline contract, workflow and guardrails
├── README.md                         # Chinese repository guide
├── README.en.md                      # English repository guide
├── LICENSE                           # Apache License 2.0
├── agents/openai.yaml                # Codex UI metadata and default invocation
├── assets/
│   ├── brand/readme-hero.svg
│   ├── production-brief.md           # Production brief and acceptance record
│   ├── aesthetic-lexicon.json        # Structured lexicon for eight visual directions
│   ├── aesthetic-prompt-example-cold-cyan.md
│   └── fusion/                       # Included Fusion motion starting points
├── references/
│   ├── color-science-and-formats.md  # RAW, ProRes, color spaces and tone mapping
│   ├── hdr-dolby-vision.md           # Full-chain Dolby Vision
│   ├── aces.md                       # Complete ACES from input to output
│   ├── color-grading-aesthetics.md   # Taste, skin, HDR and visual directions
│   ├── editing-and-motion-design.md  # Narrative rhythm and motion
│   ├── fusion-templates.md           # Included motion asset notes
│   ├── delivery-and-qc.md            # Masters, platforms and device QC
│   ├── look-prescription-method.md   # Original seven-layer grading prescription
│   └── sources.md                    # Primary sources and version boundaries
```

Fusion motion is a supporting capability that helps a finished film feel complete. The two `.comp` files in the repository can be opened, reworded and recolored for real storytelling. They serve picture and rhythm; they do not replace the core ACES, HDR, Dolby Vision and grading workflow.

## Installation

```bash
git clone https://github.com/mixsad/resolve-color-atelier-skill.git \
  ~/.codex/skills/resolve-color-atelier-skill
```

With a custom `CODEX_HOME`:

```bash
git clone https://github.com/mixsad/resolve-color-atelier-skill.git \
  "$CODEX_HOME/skills/resolve-color-atelier-skill"
```

Or link an existing checkout into Skills:

```bash
ln -s "/absolute/path/to/resolve-color-atelier-skill" \
  ~/.codex/skills/resolve-color-atelier-skill
```

Start a new conversation and invoke it directly. **The Skill name, invocation name, installation directory and GitHub repository name are all `resolve-color-atelier-skill`**. The display brand is **Resolve Color Atelier Skill**.

## Environment and real capability boundaries

| Item | Requirement and explanation |
|---|---|
| Codex | An environment that supports Agent Skills |
| DaVinci Resolve | Current workflow, manuals, API and asset generation were checked on macOS **Resolve Studio 21.2.1.7** |
| HDR and native Dolby features | The Resolve 21 reference manual lists HDR and native Dolby features as Studio capabilities |
| Dolby artistic trims | Studio users can run L1 automatic analysis. Manual L3/L8 artistic trims require the appropriate Dolby license. The Skill checks what is actually available and chooses the route accordingly |
| Reference monitoring | MacBook XDR hardware and the HDR Viewer help judgement but do not automatically equal a calibrated reference mastering display. Absolute luminance, gamut and certification items are marked verified or unverified |
| Tool runtime | The free advisor edition needs no scripts; `ffprobe`/MediaInfo can verify output tags |

## Verified Scope

- **Skill specification:** passes `quick_validate.py`; frontmatter, naming, resources and repository links are valid.
- **Included Fusion assets:** created, saved, reloaded and evaluated frame by frame through the official Fusion interface. Actual font rendering, transparent edges and HDR/SDR output still require review inside a specific timeline.
- **Advisor workflow:** route decisions, parameter guidance and acceptance checklists were checked against the macOS Resolve Studio 21.2.1.7 UI and manuals; automatic execution belongs to the paid edition and is not in this repository.
- **Aesthetic compilation:** the cold-cyan solitude regression selects a restrained low-key near-silhouette direction and emits bilingual prompts; generic “premium” is marked needs_confirmation instead of being assigned a random grade.
- **Project boundary:** this is an independent community Agent Skill. It is not an official Blackmagic Design, Dolby or Academy product, does not issue certifications and does not replace the current technical requirements of a target platform.

Technical material is based primarily on first-party Blackmagic Design, Dolby, ACES and Apple sources. See [Sources & Version Notes](references/sources.md).

## License

This project is licensed under the **Apache License 2.0**. You may copy, modify, distribute and commercially use it under the license terms, including attribution and notice-preservation requirements. See [LICENSE](LICENSE) for the complete terms.

---

<div align="center">

**Resolve Color Atelier Skill**

*You bring the story and the material. The Skill brings the pipeline.*

</div>


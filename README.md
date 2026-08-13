# Seedance 2.0 Skill — BytePlus API dialect

A [Claude Code](https://claude.com/claude-code) skill that turns Claude into a Seedance 2.0 prompt engineer, **targeting the BytePlus ModelArk API** rather than the Dreamina web UI.

The difference matters, and it is the reason this repo exists: Seedance's asset-reference syntax is platform-specific. Most published Seedance skills use the Dreamina UI dialect (`@Image 1`). If you are calling the BytePlus API directly, the API-facing dialect is `[Image 1]`. This skill uses brackets throughout.

## Which dialect do I need?

| Platform | Image | Video | Audio |
|---|---|---|---|
| **BytePlus API** (`ark.*.bytepluses.com`) | `[Image 1]` | `[Video 1]` | `[Audio 1]` |
| Dreamina UI | `@Image 1` | `@Video 1` | `@Audio 1` |
| Volcengine (CN) | `@图片1` | `@视频1` | `@音频1` |
| Fal | `@Image1` | `@Video1` | `@Audio1` |
| MuAPI | `@image1` | `@video1` | `@audio1` |

If your code POSTs to `https://ark.<region>.bytepluses.com/api/v3/contents/generations/tasks`, you want this repo.

**One important caveat.** The tag is only a textual pointer telling the model *which* asset a sentence refers to. The actual binding is the API `role` field on each content part (`reference_image`, `reference_audio`, `reference_video`) — that is authoritative, and typing a tag alone never changes transport semantics. Using the wrong dialect makes the pointer weaker, not broken.

## What the skill enforces

- **Three-section structure** — global settings → time-slice storyboard → image quality/style/constraints
- **Explicit asset declaration** — every reference is declared and mapped before use; raw `asset-xxx` IDs are never allowed to stand in for a subject
- **Anti-ambiguity rule** — every `[Image N]` is followed by a noun (`[Image 1] (Lee) stands up…`), so the model cannot read the reference together with a following number or quantifier
- **One camera movement per time slice**
- **Anti-distortion and quality tail** on every prompt

## Install

Claude Code discovers skills in `.claude/skills/<name>/SKILL.md`.

```bash
git clone https://github.com/zappox88/seedance-2.0-skill.git

# Per-project install
mkdir -p .claude/skills/seedance-2.0
cp seedance-2.0-skill/SKILL.md .claude/skills/seedance-2.0/SKILL.md

# Or globally, for every project
mkdir -p ~/.claude/skills/seedance-2.0
cp seedance-2.0-skill/SKILL.md ~/.claude/skills/seedance-2.0/SKILL.md
```

Then start `claude` and describe the video you want, or ask for prompt optimization directly.

## Usage

The skill activates when you provide a rough prompt, attach reference assets, or ask for a Seedance prompt. By default it runs as an **interactive interviewer** — it asks clarifying questions before producing a prompt.

### Running it unattended

If you are calling this from an automated pipeline, the interview will deadlock, because there is no one to answer. Suppress it with a system-prompt override alongside the skill:

```
## Operating mode for this request — overrides the workflow above

You are running unattended inside an automated pipeline. There is no user to answer questions.

- NEVER ask clarifying questions. NEVER emit multi-select interactions, checkboxes,
  or "please confirm" steps. Make every judgment call yourself.
- Output ONLY the finished prompt. No commentary, no "Optimization" section.

Still binding: the three-section structure, exactly ONE camera movement per time
slice, the [Image N] binding syntax, and the mandatory anti-distortion tail.
```

Declare your assets explicitly in the same override, for example:

```
1. [Image 1] — a portrait of the speaker, attached as reference_image.
2. [Audio 1] — a voice track, attached as reference_audio.
There is never a second image and never a reference video.
```

## Known limits of Seedance 2.0 / 2.5 audio

Worth knowing before you design a pipeline around it: **Seedance does not preserve a supplied audio track.** `reference_audio` is a *structural* guide — the model reads rhythm, tempo, cadence and vocal register, then generates fresh audio matching those characteristics. Supplied audio does drive lip-sync timing, but the voice you hear in the output is synthesised, not your file.

This is architectural and applies to the standard, fast and mini tiers alike, and to Seedance 2.5. No prompt wording changes it. If you need a specific cloned voice in the output, render the video and attach your own audio afterwards, and expect to need a dedicated lip-sync pass to make the mouth match.

## Provenance and attribution

**The skill definition in `SKILL.md` is not original work of this repository.** It derives from a third-party Seedance 2.0 prompt-optimizer specification (its frontmatter identifies it as `sd2-pe`); the original author and licence are not known to me. It appears to be a translation of a Chinese-language source.

What is contributed here is the **conversion to the BytePlus bracket dialect** and the surrounding documentation — the platform mapping table above, the unattended-mode override, and the audio-behaviour notes.

If you are the original author, or you know who is, please open an issue — I will add proper attribution or take the file down on request. No licence is asserted over `SKILL.md`, and none should be inferred from this repository.

The platform dialect mapping was cross-checked against [mqrox/seedance-2.0-prompt-skill](https://github.com/mqrox/seedance-2.0-prompt-skill), which documents the same per-platform variants.

## Acknowledgments

- **Seedance 2.0** by ByteDance — the video generation platform
- **Claude Code** by Anthropic — the skill system

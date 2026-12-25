# blocky-story-shorts

Make vertical "In this town…" story Shorts in a blocky 3D game look, with Claude. It is all code: no Roblox Studio, no Blender, no editing app and no paid voice.

![A blocky 3D kid and a dog on a street at night](images/preview.jpg)

A free Claude skill from [RenderRiches](https://www.youtube.com/@RenderRiches) on YouTube.

## Install

**Claude Code: one command**

Mac, Linux or Git Bash:

```bash
git clone https://github.com/yupsumit11/blocky-story-shorts ~/.claude/skills/blocky-story-shorts
```

Windows PowerShell:

```powershell
git clone https://github.com/yupsumit11/blocky-story-shorts "$env:USERPROFILE\.claude\skills\blocky-story-shorts"
```

**No git? Use the zip**

1. **[Download blocky-story-shorts.zip](https://github.com/yupsumit11/blocky-story-shorts/releases/latest/download/blocky-story-shorts.zip)**. Don't use the green Code button: its zip has the wrong folder name.
2. Add it to Claude:
   - **Claude Code:** unzip it into `~/.claude/skills/`. On Windows that is `%USERPROFILE%\.claude\skills\`.
   - **Claude app:** click **Plugins** in the sidebar, then **Add → Upload plugin**, and choose the zip. If your sidebar still shows **Customize**, go to Customize → Skills → **+** → Create skill → Upload a skill.
3. To render films, use Claude Code (terminal, or the desktop app's Code tab), because they render on your own computer.

A skill can tell Claude to run programs on your computer, so look inside before you install one, including this one. Start with [SKILL.md](SKILL.md).

## Use it

Open Claude Code in an empty folder and say: **"make me an In this town story"**

You approve three things, and Claude does the rest:

1. **The idea.** Claude checks YouTube first and tells you how crowded each idea is.
2. **The script.**
3. **The storyboard.** You get one still per shot. Say "shot 12, camera lower" to change one.

A 95-second story renders in about 5 minutes on a laptop with built-in graphics.

## You need (all free)

- Node.js 18 or newer, and Python 3.10 or newer
- FFmpeg on your PATH
- Google Chrome or Microsoft Edge

Claude does the rest of the setup. An ordinary laptop with built-in graphics is enough.

## What's inside

| Path | What it is |
|---|---|
| `SKILL.md` | The workflow Claude follows |
| `scaffold/` | The project template: 3D kit, render, voice and sound tools, and a starter story |
| `examples/town-lifts-at-midnight/` | The full 50-shot demo from the video |
| `reference/` | Kit guide, camera checklist and the idea-check method |

## More free skills

- [motion-picker](https://github.com/yupsumit11/motion-picker): Picks the right animation repo for your job, and tests it before you commit.
- [doc3d](https://github.com/yupsumit11/doc3d): True-story 3D documentaries, with two sources for every fact. The full Mona Lisa film is inside.
- [whatif-toon](https://github.com/yupsumit11/whatif-toon): "What If" cartoons, with a check that your idea isn't already taken. The full Moon film is inside.

## Licence

[MIT](LICENSE): free to use, change and share, also for videos you monetise.

Not affiliated with Roblox Corporation or Anthropic.

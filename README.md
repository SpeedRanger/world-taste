<p align="center">
  <a href="https://starknightt.github.io/golden-line/"><img src="assets/showcase/golden-line.jpg" alt="The Golden Line: a steam train crossing golden fields at sunset, built entirely in three.js code with world-taste" width="100%"></a>
</p>

<h1 align="center">world-taste</h1>

<p align="center"><b>Your coding agent builds 3D worlds. This skill gives it taste.</b></p>

<p align="center">
  <a href="https://skills.sh/StarKnightt/world-taste"><img src="https://skills.sh/b/StarKnightt/world-taste" alt="skills.sh"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-e9b96b" alt="MIT license"></a>
  <a href="https://github.com/StarKnightt/world-taste/stargazers"><img src="https://img.shields.io/github/stars/StarKnightt/world-taste?style=flat&color=e9b96b" alt="GitHub stars"></a>
</p>

<p align="center"><i>Above: <b>The Golden Line</b>, an endless steam train ride built by Claude in Claude Code with world-taste. No images, no 3D models, all code.</i></p>
<p align="center"><a href="https://starknightt.github.io/golden-line/"><b>Ride it live</b></a> · <a href="https://github.com/StarKnightt/golden-line"><b>See the code</b></a></p>

---

Ask Claude Code, Cursor or Codex for a 3D world and you usually get the same thing: flat light, one green, plastic water, a camera floating in the sky.

world-taste fixes that with a **process, not a list of tips**. The agent picks an art direction, collects real reference photos, builds one system at a time, then **opens the world in a real browser, screenshots it from fixed cameras and compares it with the references** before it's allowed to call anything done.

<p align="center"><a href="https://buymeacoffee.com/prasenx"><img src="assets/support/bmc-button.png" alt="Buy me a coffee" height="44"></a>&nbsp;&nbsp;<a href="https://github.com/sponsors/StarKnightt"><img src="assets/support/github-sponsor.svg" alt="Sponsor on GitHub" height="44"></a></p>

## Install

```bash
npx skills add StarKnightt/world-taste
```

Works with Claude Code, Cursor, Codex, Gemini CLI, Copilot and any agent the [skills CLI](https://github.com/vercel-labs/skills) supports. Then just ask for a world:

> build a walkable misty pine valley at sunrise

<details>
<summary>Manual install</summary>

Copy `skills/world-taste` into your agent's skills folder, for example `~/.claude/skills/world-taste` for Claude Code, or `.cursor/skills/world-taste` in a project for Cursor.
</details>

## Built with world-taste

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://starknightt.github.io/golden-line/"><img src="assets/showcase/golden-line-window.jpg" alt="The Golden Line: window seat in the dining car"></a>
      <p><b>The Golden Line</b></p>
      <p>Endless cinematic train ride: dining car, steam, viaducts, tunnels, golden hour to dusk.</p>
      <p><a href="https://starknightt.github.io/golden-line/">Live</a> · <a href="https://github.com/StarKnightt/golden-line">Code</a></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://starknightt.github.io/paper-snow/"><img src="assets/showcase/paper-snow.jpg" alt="Paper Snow: a kid next to a snowman in a papercraft winter town"></a>
      <p><b>Paper Snow</b></p>
      <p>Papercraft winter town where you build a snowman. One HTML file.</p>
      <p><a href="https://starknightt.github.io/paper-snow/">Live</a> · <a href="https://github.com/StarKnightt/paper-snow">Code</a></p>
    </td>
  </tr>
</table>

Built something with it? Open a PR and add it here.

## How it works

1. **Declare.** The agent writes down the place, the time of day, the one hero shot people will remember, and three dials: `REALISM`, `DENSITY`, `LIFE`.
2. **Pick a look.** One of [20 art directions](skills/world-taste/references/art-directions.md), each with real numbers: sun angle, sun color, fog, exposure, palette, and the one detail that sells it.
3. **Collect references.** 4 to 6 real photos of that kind of place, saved in `refs/` with credits, plus notes on what they show ("shadows are blue, not grey"). They guide the build and never ship in it.
4. **Build in order.** Terrain, sky and light, water, grass, trees, props, characters, audio. One system at a time, from [tested recipes](skills/world-taste/references/systems.md).
5. **Check in a real browser.** After every system, `world-check` takes the same shots, measures them and lays them next to the references. The agent fixes the biggest gap and checks again: two rounds per system, then it moves on or changes approach.
6. **Ship.** A `?hud=0` recording mode, a hero spawn, README and credits.

It isn't done until there's proof: the final contact sheet, the hero shot next to its reference, and a slow-motion strip if anything moves.

## The browser check

<p align="center"><img src="assets/contact-sheet.png" alt="world-check contact sheet: flags at the top, then the world's camera shots with brightness, contrast and saturation under each, then a slow-motion strip" width="100%"></p>

```bash
node skills/world-taste/scripts/world-check.mjs --url http://localhost:5173
```

One script, one dependency (Playwright). It flags what makes AI 3D look broken:

| Catches | |
|---|---|
| Broken renders | blank frames, crashes, missing assets, rendering below full resolution |
| Bad cameras | camera under the terrain, empty ground under the camera |
| Bad light | flat lighting, blown-out whites, crushed blacks |
| Slop | one uniform green on every plant, oversaturation, far off from the references |
| Bad motion | animation that freezes or falls apart at 0.25x speed |

The numbers catch broken renders. The contact sheet lets the agent's eyes catch the rest: wrong shadow color, plastic water, bad scale. More in [check.md](skills/world-taste/references/check.md).

<p align="center"><img src="assets/before-after.png" alt="Round 1: grass growing underwater, milky water and wave stripes. Round 2 after the browser check: grass stops at the shore, see-through shallows, no stripes." width="100%"></p>

<p align="center"><i>A real catch while building this repo: round 1 had grass growing underwater, milky water and stripy waves. The browser check flagged all three and round 2 fixed them.</i></p>

## The dials

| Dial | 1 | 10 | Default |
|---|---|---|---|
| `REALISM` | flat toon, painted sky | photographic light and materials | 6 |
| `DENSITY` | sparse and open | lush and layered | 7 |
| `LIFE` | still diorama | wind, water, birds, people, everything moves | 6 |

Say it in plain words: *"realism 3, make it denser"*.

## What's inside

```
skills/world-taste/
├── SKILL.md                 the process, the rules, the slop list
├── references/
│   ├── art-directions.md    20 looks with sun, fog, exposure and palette numbers
│   ├── systems.md           tested three.js code: render, sky, terrain, water, grass, audio
│   ├── motion.md            characters, animals, riders, the slow-motion test
│   ├── check.md             how to wire and read the browser check
│   └── ship.md              recording, README and licenses
└── scripts/
    ├── world-check.mjs      the browser check
    └── world-taste-hook.js  drop-in fixed cameras for repeatable shots
examples/meadow-lake/        a small world built from the recipes
```

Try the example: `npx serve examples/meadow-lake`, then open `/?cam=shore`.

## Where the rules come from

Twenty-plus browser worlds shipped in public before this skill existed: a [Ghibli-style cycling road](https://starknightt.github.io/summer-cycle/), a [seaside boat ride](https://starknightt.github.io/bay-ride/), a [fishing river](https://starknightt.github.io/river-morning/), a [tropical island](https://starknightt.github.io/island/), a [summer festival](https://starknightt.github.io/summer-festival/), a [valley horse ride](https://starknightt.github.io/valley-ride/) and more. Most rules in the slop list are mistakes that made it into one of them first.

## Credits

- The builder-and-critic loop behind the browser check is [Matt Shumer](https://x.com/mattshumer_)'s gauntlet loop.
- The brief → direction → verify structure was inspired by [Leon Lin](https://github.com/Leonxlnx)'s [Taste Skill](https://github.com/Leonxlnx/taste-skill) for frontend design. world-taste brings the idea to 3D worlds and adds a working visual check.
- Built by [Prasenjit Nayak](https://prasen.dev) ([@prasenx](https://x.com/prasenx)).

MIT licensed. Issues and pull requests welcome, especially new art directions with real reference photos.

<p align="center">
  <a href="https://buymeacoffee.com/prasenx"><img src="assets/support/bmc-button.png" alt="Buy me a coffee" height="40"></a>&nbsp;&nbsp;
  <a href="https://github.com/sponsors/StarKnightt"><img src="assets/support/github-sponsor.svg" alt="Sponsor on GitHub" height="40"></a>
</p>

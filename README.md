<p align="center">
  <img src="starters/studio_64/jp_urban_starter.png" width="96" alt="Nano Banana 3 Pixel Character Craft">
</p>

<h1 align="center">Nano Banana 3 Pixel Character Craft</h1>

<p align="center">
  Build a sprite sheet from a character reference and preview the walk cycle before importing it into your game.
</p>

<p align="center">
  <a href="https://github.com/imisshoenn/nb3-pixel-character-craft/releases/latest"><img src="https://img.shields.io/github/v/release/imisshoenn/nb3-pixel-character-craft?style=flat-square&amp;label=release" alt="Latest GitHub release"></a>
  <a href="tools/"><img src="https://img.shields.io/badge/Python-3-306998?style=flat-square" alt="Python 3"></a>
  <a href="#choose-a-perspective"><img src="https://img.shields.io/badge/views-2%20%C2%B7%204%20%C2%B7%208%20directions-6941a5?style=flat-square" alt="views 2 · 4 · 8 directions"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT%20%2B%20CC0-40754c?style=flat-square" alt="license MIT + CC0"></a>
</p>

<p align="center">
  <a href="https://imisshoenn.com/projects/nb3-pixel-character-craft/#demo">Play a walk cycle</a> &nbsp;·&nbsp;
  <a href="#assemble-a-sample">Try a sample</a> &nbsp;·&nbsp;
  <a href="SKILL.md">Agent guide</a> &nbsp;·&nbsp;
  <a href="references/prompt-templates.md">Prompts</a> &nbsp;·&nbsp;
  <a href="references/engine-import-guide.md">Engine import</a>
</p>

<p align="center">
  <img src="samples/gifs/demo_topdown4_playable.gif" width="640" alt="A top-down character turning and walking in the courtyard">
</p>

## Assemble a sample

The [sample](samples/topdown4/) includes three directions. The assembler mirrors the east-facing frames to make the fourth. Run this from the repository root with [uv](https://docs.astral.sh/uv/). No image model or API key is needed for this example.

```sh
uv run --with pillow --with numpy python3 tools/assemble_sheet.py \
  --perspective topdown4 \
  --archetype studio_64 \
  --input-dir samples/topdown4 \
  --prefix cn_wuxia_studio_64 \
  --output out/walk.png \
  --emit-meta
```

Open `out/walk.png`. The 512 × 256 sheet has eight 64 × 64 frames per row. Read the rows from top to bottom as south, east, north and west. Find timing and quality checks in `out/walk.meta.json`.

To explore the included examples, run the following command and open the [local viewer](http://127.0.0.1:8899/viewer/). Use WASD in the courtyard to check how a character turns.

```sh
python3 -m http.server 8899 --bind 127.0.0.1
```

## Choose a perspective

| View | Frames per direction | Directions to draw | Mirrored directions |
| --- | --- | --- | --- |
| Side-scrolling (`side2`) | 4 | R | L |
| Top-down (`topdown4`) | 8 | S, E, N | W |
| Isometric (`iso8`) | 8 | S, SE, E, NE, N | NW, W, SW |

Use `side_chibi_64` for the side view. The other two views support `chibi_32`, `cozy_48`, `studio_64` and `heroic_128`. Pick a [starter](starters/STARTER_CATALOG.json) at the intended cell size before drawing the first frame.

<p align="center">
  <img src="samples/gifs/demo_iso8_compass_walk.gif" width="580" alt="Eight isometric directions arranged around a compass">
</p>

## Make your own character

1. **Choose a reference.** Open the sprite gallery below or use your own character. Keep one approved image as the reference for every direction.
2. **Try one direction.** Pair the reference with a [pose card](mannequins/) and the matching [prompt](references/prompt-templates.md). Use a 1 × 4 card for side views or a 2 × 4 card for an eight-frame cycle.
3. **Check the loop.** Extract the strip and look for moving outlines, sliding feet or leftover magenta. Fix the first direction before spending time on the others.
4. **Assemble and import.** Check asymmetric details such as weapons and lettering after mirroring. The [import guide](references/engine-import-guide.md) covers Godot, Unity, Phaser and RPG Maker.

<p align="center">
  <img src="samples/gifs/demo_side2_trio_showcase.gif" width="680" alt="Three side-view characters sharing a walk cycle">
</p>

<details>
<summary>Extract and mirror a four-frame side view</summary>

### Side-view example

Save a generated right-facing walk card as `my_char/raw/hero_side2_walk_R_1x4.jpg`. Run these commands to extract the four frames and build both directions.

```sh
uv run --with pillow --with numpy python3 tools/extract_nb3_strip.py \
  --input my_char/raw/hero_side2_walk_R_1x4.jpg \
  --archetype side_chibi_64 \
  --output my_char/strips/hero_R.png

uv run --with pillow --with numpy python3 tools/assemble_sheet.py \
  --perspective side2 \
  --archetype side_chibi_64 \
  --input-dir my_char/strips \
  --prefix hero \
  --output my_char/out/hero_walk_side2.png \
  --emit-meta
```

The result is a 256 × 128 sheet. Compare it with the side-view breakdown in the sprite gallery. For additional poses, see the [idle, run and jump cards](mannequins/side_chibi_64/side2/cards/).

</details>

### Everyday actions

The [action catalogue](mannequins/actions/ACTIONS_CATALOG.json) includes 14 short loops for `studio_64`. Check `propScope` before drawing a prop. A tea cup moves with the hand, while the table belongs in the scene.

<p align="center">
  <img src="samples/gifs/demo_universal_actions.gif" width="650" alt="Gestures, conversations and seated actions">
</p>

<details>
<summary>Sprite gallery · Starters, frame breakdowns and finished animations</summary>

Compare the starter designs with the finished walk cycles, then use the frame breakdowns to check how the poses change.

### Starters and body sizes

<p align="center">
  <img src="starters/showcase_style_starters_4x3.png" width="820" alt="Four starter sizes in three art styles">
</p>

<p align="center">
  <img src="samples/gifs/demo_4_archetypes_ik_walk.gif" width="650" alt="Mannequins and finished walk cycles at four sizes">
</p>

### Side-view frames

<p align="center">
  <img src="samples/gifs/demo_side2_mannequin_cycles.gif" width="650" alt="Idle, walk, run and jump cycles for the side-view mannequin">
</p>

<p align="center">
  <img src="samples/side2/showcase_side2_trio.png" width="820" alt="Three side-view walks broken down frame by frame">
</p>

### Cyberpunk restyle

<p align="center">
  <img src="samples/restyle_case_cyberpunk/showcase_cyberpunk_restyle_story.png" width="820" alt="From the original starter to a cyberpunk character">
</p>

<p align="center">
  <img src="samples/gifs/demo_restyle_cyberpunk_walk.gif" width="650" alt="Finished cyberpunk walk cycle">
</p>

### Top-down sheets and Xianxia poses

<p align="center">
  <img src="samples/topdown4/showcase_topdown4_poster.png" width="820" alt="Four-direction walk sheets for the top-down examples">
</p>

<p align="center">
  <img src="samples/xianxia_showcase/showcase_xianxia_studio64_display.png" width="820" alt="Xianxia character poses and action examples">
</p>

</details>

## Install as an agent skill

For a project that reads skills from `.agents/skills/`, run this from the project root.

```sh
git clone --depth 1 https://github.com/imisshoenn/nb3-pixel-character-craft.git .agents/skills/nb3-pixel-character-craft
```

Follow [SKILL.md](SKILL.md) for the automated and manual workflows. Start with a single direction.

> Use nb3-pixel-character-craft to make a right-facing walk cycle from my character. Show me the four frames before mirroring them.

> 用 nb3-pixel-character-craft 把我的角色做成向右走的四幀動畫。先讓我確認步伐，再鏡像生成向左的版本。

## Licence

The [licence](LICENSE) covers the mannequins and samples under CC0 1.0 and the tools, viewer and documentation under MIT. The [starter catalogue](starters/STARTER_CATALOG.json) identifies the starters as CC0 1.0.

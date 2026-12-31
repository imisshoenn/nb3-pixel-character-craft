<p align="center">
  <img src="starters/studio_64/jp_urban_starter.png" width="96" alt="Nano Banana 3 Pixel Character Craft">
</p>

<h1 align="center">Nano Banana 3 Pixel Character Craft</h1>

<p align="center">
  Turn a character reference into a directional sprite sheet with pose cards, Python tools and a browser preview.
</p>

<p align="center">
  <a href="#assemble-a-sample">Try a sample</a> &nbsp;·&nbsp;
  <a href="SKILL.md">Agent guide</a> &nbsp;·&nbsp;
  <a href="references/prompt-templates.md">Prompts</a> &nbsp;·&nbsp;
  <a href="references/engine-import-guide.md">Engine import</a>
</p>

<p align="center">
  <img src="samples/gifs/demo_side2_trio_showcase.gif" width="680" alt="Three characters walking in place with the same side-view gait">
</p>

## Assemble a sample

Start with the [bundled walk cycle](samples/topdown4/). You can assemble it locally without an image model or API key. From the repository root, use [uv](https://docs.astral.sh/uv/) to run the Python tool.

```sh
uv run --with pillow --with numpy python3 tools/assemble_sheet.py \
  --perspective topdown4 \
  --archetype studio_64 \
  --input-dir samples/topdown4 \
  --prefix cn_wuxia_studio_64 \
  --output out/walk.png \
  --emit-meta
```

Open `out/walk.png`. The 512 × 256 sheet has eight 64 × 64 frames per row. Read the rows from top to bottom as south, east, north and west. The assembler mirrors east to make west and writes timing and quality checks to `out/walk.meta.json`.

To explore the included examples, run the following command and open the [local viewer](http://127.0.0.1:8899/viewer/). Use WASD in the courtyard to check how a character turns.

```sh
python3 -m http.server 8899 --bind 127.0.0.1
```

<p align="center">
  <img src="samples/gifs/demo_topdown4_playable.gif" width="640" alt="Top-down character walking through the courtyard">
</p>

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

1. **Choose a reference.** Browse the [starter gallery](starters/showcase_style_starters_4x3.png) or use your own character. Keep one approved image as the reference for every direction.
2. **Try one direction.** Pair the reference with a [pose card](mannequins/) and the matching [prompt](references/prompt-templates.md). Use a 1 × 4 card for side views or a 2 × 4 card for an eight-frame cycle.
3. **Check the loop.** Extract the strip and look for moving outlines, sliding feet or leftover magenta. Fix the first direction before spending time on the others.
4. **Assemble and import.** Check asymmetric details such as weapons and lettering after mirroring. The [import guide](references/engine-import-guide.md) covers Godot, Unity, Phaser and RPG Maker.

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

The result is a 256 × 128 sheet. Compare it with the [side-view breakdown](samples/side2/showcase_side2_trio.png). For additional poses, see the [idle, run and jump cards](mannequins/side_chibi_64/side2/cards/).

### Everyday actions

The [action catalogue](mannequins/actions/ACTIONS_CATALOG.json) includes 14 short loops for `studio_64`. Check `propScope` before drawing a prop. A tea cup moves with the hand, while the table belongs in the scene.

<p align="center">
  <img src="samples/gifs/demo_universal_actions.gif" width="650" alt="Examples of gestures, conversation and seated actions">
</p>

<details>
<summary>More examples and frame breakdowns</summary>

- [Compare the four body sizes](samples/gifs/demo_4_archetypes_ik_walk.gif)
- [Inspect the side-view poses](samples/gifs/demo_side2_mannequin_cycles.gif)
- [Follow a cyberpunk restyle](samples/restyle_case_cyberpunk/showcase_cyberpunk_restyle_story.png) and [watch the finished loop](samples/gifs/demo_restyle_cyberpunk_walk.gif)
- [Compare top-down sheets](samples/topdown4/showcase_topdown4_poster.png)
- [See the Xianxia action poses](samples/xianxia_showcase/showcase_xianxia_studio64_display.png)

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

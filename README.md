# Editable PPTX Skill

Generate layered, editable PowerPoint decks from structured JSON specs or PNG slide references. The goal is native PowerPoint objects: text boxes, shapes, tables, charts, and image layers instead of a single baked raster image.

This repository is both:

- a portable Codex / Claude skill directory with `SKILL.md`
- a small Node.js CLI toolkit under `scripts/editable-pptx/`

## What It Does

- Creates `.pptx` files with editable native text and shapes.
- Rebuilds PNG slide screenshots into approximate editable slides.
- Keeps complex photos, screenshots, and chart bodies as separate image layers.
- Produces `manifest.json` and preview images for inspection.
- Validates generated `.pptx` files by checking the internal PowerPoint XML.

## Install

```bash
git clone https://github.com/Liuguanyi2125/editable-pptx-skill.git
cd editable-pptx-skill
npm install
```

Requirements:

- Node.js 20 or newer
- npm

## Quick Demo

```bash
npm run demo
```

This generates and validates:

```text
outputs/pptx/editable-pptx-demo/
  deck.pptx
  manifest.json
  preview-slide-01.png
```

## CLI Usage

Generate from a JSON spec:

```bash
node scripts/editable-pptx/generate-editable-pptx.mjs \
  scripts/editable-pptx/examples/editable-demo.json \
  --output outputs/pptx/editable-pptx-demo
```

Validate a deck:

```bash
node scripts/editable-pptx/validate-editable-pptx.mjs \
  outputs/pptx/editable-pptx-demo/deck.pptx \
  outputs/pptx/editable-pptx-demo/manifest.json
```

Create a quick editable rebuild from a PNG:

```bash
node scripts/editable-pptx/reconstruct-png-slide.mjs /absolute/path/to/source.png \
  --project png-rebuild-demo \
  --title "PNG rebuild"
```

## Skill Usage

To install as a Codex or Claude skill, copy this whole repository folder into your local skills directory. Keep the folder intact because `SKILL.md` expects the bundled scripts at:

```text
scripts/editable-pptx/
```

The skill instructions live in `SKILL.md`. The design and reconstruction references live in `references/`.

## JSON Spec

The generator currently supports:

- `cover`
- `principle`
- `workflow`
- `custom`
- `png-rebuild`

See:

```text
scripts/editable-pptx/examples/editable-demo.json
scripts/editable-pptx/examples/aesthetic-demo.json
```

## Limits

- PNG rebuild is visual reconstruction, not recovery of original layers.
- Complex chart bodies are best rendered as separate image layers, with titles and notes kept as native text.
- The validator checks object structure in PPTX XML; it does not replace human visual review.
- AI image generation is not connected to an external image API in this version.

## License

MIT

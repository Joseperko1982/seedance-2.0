# Seedance 2.0 — Marp Presentation

A [Marp](https://github.com/marp-team/marp) presentation covering the Seedance 2.0 quad-modal AI filmmaking engine: its two workflows, cognitive architecture, 22 modular skills, multilingual vocabulary, and 10-platform compatibility.

## File

- [`seedance-2.0.md`](seedance-2.0.md) — the slide deck (Marp-flavored Markdown)

## Preview & build

### VS Code (easiest)
1. Install the [Marp for VS Code](https://marketplace.visualstudio.com/items?itemName=marp-team.marp-vscode) extension.
2. Open `seedance-2.0.md` — a live preview appears in the side panel.
3. Use the command palette → **Marp: Export slide deck...** to export.

### Marp CLI
```bash
# Install (one-time)
npm install -g @marp-team/marp-cli

# Export to HTML
marp presentation/seedance-2.0.md -o presentation/seedance-2.0.html

# Export to PDF
marp presentation/seedance-2.0.md --pdf -o presentation/seedance-2.0.pdf

# Export to PPTX
marp presentation/seedance-2.0.md --pptx -o presentation/seedance-2.0.pptx

# Live preview server
marp -s presentation/
```

### Docker (no install)
```bash
docker run --rm --init -v "$PWD:/home/marp/app" -e LANG=$LANG \
  marpteam/marp-cli presentation/seedance-2.0.md --pdf
```

## Theme

The deck ships with a custom inline theme matching the repo's cyberpunk aesthetic (cyan `#00f0ff` · purple `#b000ff` · pink `#ff006e` · yellow `#ffbe0b` on a dark `#0d1117` background). All styling lives in the front-matter `style:` block — no external CSS required.

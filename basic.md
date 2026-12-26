# Steps — How to Use LaTeX Formula Viewer

A short, practical guide. Follow the steps in order.

---

## Step 1 — Open the tool

Double-click `simplelatex.html`, or drag it into any browser window.

**Recommended browsers**

- Chrome 60+ / Edge 60+
- Firefox 20+
- Safari 6+

Works completely offline. No install, no network, no CDN.

---

## Step 2 — Enter your LaTeX text

The **Input** box on the left accepts plain text with mixed LaTeX:

```
## Optional Markdown heading
Some inline math $a^2 + b^2 = c^2$ inside a sentence.

$$x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}$$
```

Rules:

- `$...$` → inline formula (stays in the paragraph)
- `$$...$$` → display formula (own block, centered, exportable)
- `## heading` → heading
- `---` → horizontal rule
- Everything else is treated as normal text

**Shortcuts**

- Press **Ctrl/Cmd + Enter** to force a render.
- Auto-render is **on** by default (250 ms debounce).
- Click **Load Sample** to restore the built-in demo.

---

## Step 3 — Check the preview

The **Preview** panel on the right updates automatically.

What you should see:

- Headings styled
- Inline formulas woven into paragraphs
- Display formulas centered on their own line
- Two small buttons (**PNG**, **JPG**) at the top-right of every display formula

If the preview is empty, press **Render** manually.

---

## Step 4 — Export a formula as an image

1. Find the `$$...$$` formula you want to export.
2. Click **PNG** (or **JPG**) in the top-right corner of its block.
3. **An image preview appears directly below the formula.**
   - You'll see a caption like `✓ PNG ready (400×120px)`.
   - Two buttons appear: **↓ Download PNG** and **✕ Close**.

---

## Step 5 — Save the image

You have **two ways**. Use whichever works on your browser.

### Option A — Download button (modern browsers)

Click **↓ Download PNG** (or **↓ Download JPG**).

The file is saved directly to your Downloads folder as `formula-<timestamp>.png`.

> Works when the browser supports `a.download` — Chrome 14+, Firefox 20+, Safari 5.1+, Edge 14+.

### Option B — Right-click / long-press (works everywhere)

1. **Desktop**: right-click the preview image → **Save image as…** → choose a location.
2. **Touch**: long-press the preview image → **Save image**.

This method bypasses every browser restriction and always works — even in privacy mode, even in very old browsers.

**You can use Option B even if Option A works** — sometimes right-click is faster.

---

## Step 6 — Organize your images

Recommended layout:

```
your-project/
├── simplelatex.html          ← the tool
├── README.md                 ← your documentation
├── steps.md                  ← this file
└── formulas/                 ← exported images
    ├── 01-u-formula.png
    ├── 02-v-squared.png
    ├── 03-v-expanded.png
    └── …
```

Naming tips:

- Number the files to keep them in the same order as your content: `01-`, `02-`, …
- Use lowercase letters and hyphens: `03-quadratic-formula.png`
- Use **`.png`** for formulas — sharper edges than JPG, transparent background if needed

---

## Step 7 — Reference images in Markdown

In `README.md` or any other Markdown file:

```markdown
![Distance to the axis](formulas/01-u-formula.png)
```

Or with the LaTeX source next to it:

```markdown
**LaTeX source:**
\`\`\`latex
x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}
\`\`\`

![Quadratic formula](formulas/06-quadratic.png)
```

**Important:** use **relative paths** (`formulas/xx.png`), not base64 data URLs — GitHub rejects `data:` images.

---

## Step 8 — Publish to GitHub (optional)

```bash
cd your-project
git init
git add simplelatex.html README.md steps.md formulas/
git commit -m "Add LaTeX Formula Viewer with sample formulas"
git remote add origin <your-repo-url>
git push -u origin main
```

Open the repo on GitHub → the `README.md` renders with every formula image visible.

---

## Quick reference

| I want to… | Do this |
|---|---|
| Render a new formula | Paste `$$...$$` in the Input box → wait, or press **Ctrl+Enter** |
| Save a formula as an image | Click **PNG** or **JPG** → right-click the preview → **Save image as…** |
| Fix my LaTeX escapes | Click **Unescape** (`\\` → `\`) |
| Use a simplified syntax | Write `sqrt(x^2+1)` → click **Simple → LaTeX** |
| Start over | Click **Clear** |
| Restore the demo | Click **Load Sample** |
| Check the renderer works | Click **Test Canvas** (opens a test page) |

---

## Common issues and fixes

### The formula shows as raw text instead of rendered

- Press **Render** again.
- Make sure the formula is wrapped in `$$...$$` (display) or `$...$` (inline).
- Check for a stray `$` inside the formula — escape it as `\$`.

### The PNG button does nothing

- The image preview **still appears** below the formula — use **right-click → Save image as…**.
- Some browsers block `<a download>` in private mode. Right-click always works.

### The exported image is blank

- Very old browser: upgrade to Chrome 60+ / Firefox 20+.
- Formula too large (over ~8000 px wide): split it into smaller pieces.

### Brackets do not stretch

- Brackets are stretched using `transform: scaleY()`.
- Requires `\left( … \right)` — plain `( … )` stays normal size.

### Matrix shows only the first row

- Fixed in the current version. If you see this, refresh the page (`Ctrl+F5`).

### Some LaTeX command renders as literal text

- The command may not be supported yet. See the **Supported LaTeX syntax** table in `README.md`.
- Unknown commands are shown as-is so you can spot and fix them.

---

## Tips for clean output

1. **Prefer PNG for formulas.** Higher quality, no JPEG artifacts.
2. **Keep `$$...$$` on its own line.** Multi-line display formulas can be written across several lines, but the opening `$$` should start the line.
3. **One formula per block.** If two formulas need to be exported separately, put them in two `$$...$$` blocks.
4. **Name your files before uploading.** Rename `formula-1717...png` to `06-quadratic.png` right after saving.
5. **Re-export only what changed.** If you edit one formula, only that image needs replacing.

---

## Minimal example — 30 seconds

1. Open `simplelatex.html`.
2. Click **Clear**.
3. Type:
   ```
   $$e^{i\pi}+1=0$$
   ```
4. Click **PNG**.
5. Right-click the preview → **Save image as…** → `euler.png`.
6. Done. You now have a 400×120 PNG of Euler's identity.

---

## File checklist before publishing

- [ ] `simplelatex.html` works when opened by double-click
- [ ] Every formula in `README.md` has a matching file under `formulas/`
- [ ] Image filenames use lowercase and hyphens (`01-quadratic.png`, not `Formula 1.PNG`)
- [ ] `README.md` uses relative paths (`formulas/xx.png`)
- [ ] No `data:` URIs in `README.md`
- [ ] Quick test: open the repo in a fresh browser → all images render

---

## Where to go next

- **Add more formulas** → edit `SAMPLE` in `simplelatex.html` (the `var SAMPLE = [...]` array), then reload.
- **Change colors / fonts** → edit the `<style>` block at the top of the HTML.
- **Increase image resolution** → find `var scale = 2;` in `renderFormulaToCanvas` and change to `3` or `4`.
- **Batch export** → not built in; use **Load Sample** + click each PNG button once.

Happy rendering.

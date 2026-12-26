# Function Reference — How LaTeX Formula Viewer Works

This document explains the internal design of `simplelatex.html`: the data structures,
the parsing pipeline, and every function involved in turning LaTeX source into
rendered HTML and exported PNG/JPG images.

---

## 1. High-level architecture

The tool is one self-contained HTML file with an embedded `<script>`. It has
**five stages**, each implemented as a set of plain JavaScript functions.

```
                     ┌─────────────────────────┐
   LaTeX source ──▶  │  Stage 1: Parse         │  LatexParser class
                     │  LaTeX → AST            │  parse(), parseExpr(), …
                     └────────────┬────────────┘
                                  │
                    ┌─────────────┴─────────────┐
                    │                           │
                    ▼                           ▼
       ┌────────────────────────┐   ┌────────────────────────┐
       │  Stage 2: HTML Render  │   │  Stage 3: Canvas Render│
       │  AST → <span>…</span>  │   │  AST → 2D pixel buffer │
       │  renderNode()          │   │  cmeasure() + cdraw()  │
       └────────────┬───────────┘   └────────────┬───────────┘
                    │                            │
                    ▼                            ▼
       ┌────────────────────────┐   ┌────────────────────────┐
       │  Screen preview        │   │  Stage 4: Export       │
       │  (#preview element)    │   │  toDataURL → <img>     │
       └────────────────────────┘   │  → download / right-click
                                    └────────────────────────┘

       ┌────────────────────────────────────────────────────┐
       │  Stage 5: Mixed text  $…$ / $$…$$ / ## heading       │
       │  renderMixed() dispatches to the two renderers     │
       └────────────────────────────────────────────────────┘
```

Every function is synchronous. There is **no framework**, no `fetch`, no
`import`, no Promise chains, and no build step. Just plain ES5/ES6 JavaScript
running in a single `<script>` block.

---

## 2. Data structures

### 2.1 AST node types

The parser produces a tree of plain JavaScript objects. Every node has a `type`
string that identifies it. The full set of node types:

| `type` | Shape | Produced by |
|---|---|---|
| `row` | `{ type:'row', items:Node[] }` | `parseExpr` |
| `token` | `{ type:'token', kind:'mi'\|'mn'\|'mo', value:'x', func?:true }` | `classifyChar`, `parseNamedCommand` |
| `mtext` | `{ type:'mtext', value:'text', cssClass:'m-text' }` | `\text`, `\textbf`, … |
| `space` | `{ type:'space', width:'0.25em' }` | `\,`, `\;`, `\quad` |
| `newline` | `{ type:'newline' }` | `\\` |
| `frac` | `{ type:'frac', num:Node, den:Node }` | `\frac`, `\dfrac`, `\tfrac` |
| `sqrt` | `{ type:'sqrt', index:Node\|null, body:Node }` | `\sqrt`, `\sqrt[n]{}` |
| `supsub` | `{ type:'supsub', base:Node, sub:Node\|null, sup:Node\|null }` | `^`, `_`, `'` |
| `fenced` | `{ type:'fenced', open:'(', close:')', inner:Node }` | `\left … \right` |
| `matrix` | `{ type:'matrix', env:'pmatrix', rows:Node[][] }` | `\begin{pmatrix}` |
| `binom` | `{ type:'binom', top:Node, bottom:Node }` | `\binom{n}{k}` |
| `boxed` | `{ type:'boxed', body:Node }` | `\boxed{}` |
| `styled` | `{ type:'styled', cssClass:'m-bold', body:Node }` | `\mathbf{}` |
| `accent` | `{ type:'accent', accent:'hat', body:Node }` | `\hat{}` |
| `over` | `{ type:'over', cssClass:'m-overline', body:Node }` | `\overline{}`, `\overrightarrow{}` |
| `overset` | `{ type:'overset', over:Node, base:Node }` | `\overset{}{}` |
| `underset` | `{ type:'underset', under:Node, base:Node }` | `\underset{}{}` |
| `largeop` | `{ type:'largeop', value:'∑' }` | `\sum`, `\prod`, `\int` |
| `empty` | `{ type:'empty' }` | `\displaystyle`, `\limits`, `\!`, … |

### 2.2 Lookup tables

Six static objects map command names to behavior. They are read by
`parseNamedCommand`.

```javascript
var SYMBOLS       = { 'alpha':'α', 'times':'×', … };   // name → Unicode char
var FUNC_NAMES    = { 'sin':1, 'cos':1, … };           // upright function names
var LARGE_OPS     = { 'sum':1, 'int':1, … };           // big operators
var ACCENTS       = { 'hat':'hat', 'tilde':'tilde', … }; // accents → CSS class
var STRETCH_OVER  = { 'overline':'m-overline', … };    // stretchy overlines/arrows
var FONT_CMDS     = { 'mathbf':'m-bold', 'mathbb':'m-blackboard', … };
```

### 2.3 Layout measurement record

`cmeasure()` returns a plain object describing how much space a node needs:

```javascript
{
  width:   Number,   // total horizontal extent in pixels
  height:  Number,   // ascent + descent
  ascent:  Number,   // distance from baseline up to top
  descent: Number    // distance from baseline down to bottom
}
```

These four numbers are the *only* thing `cdraw()` needs in order to place a node
correctly. This separation between *measure* and *draw* is the classic
two-pass layout approach used by text engines.

---

## 3. Stage 1 — The parser

The parser lives in a constructor function `LatexParser` with methods attached
to its prototype. It reads the source string character by character and builds
an AST.

### 3.1 Constructor and helpers

```javascript
function LatexParser(src) { this.src = src; this.pos = 0; }

LatexParser.prototype.eof        = function () { return this.pos >= this.src.length; };
LatexParser.prototype.peek       = function () { return this.src[this.pos]; };
LatexParser.prototype.skipSpaces = function () { while (!this.eof() && /\s/.test(this.src[this.pos])) this.pos++; };
```

State is one integer `pos`. Every method advances `pos` forward only — no
backtracking beyond one character lookahead.

### 3.2 Entry point — `parse()`

```javascript
LatexParser.prototype.parse = function () { return this.parseExpr([]); };
```

`parseExpr([])` with an empty stop list means "read until end of input".

### 3.3 `parseExpr(stopTokens)` — sequence of atoms

Reads atoms until it hits one of the stop tokens (`}`, `\right`, `\end`, …) or
end of input. Returns a `row` node.

```javascript
LatexParser.prototype.parseExpr = function (stopTokens) {
  var items = [];
  while (!this.eof()) {
    this.skipSpaces();
    if (this.eof()) break;
    var rest = this.src.slice(this.pos);
    var stop = false;
    for (var i = 0; i < stopTokens.length; i++) {
      if (rest.indexOf(stopTokens[i]) === 0) { stop = true; break; }
    }
    if (stop) break;
    var atom = this.parseScriptedAtom();
    if (!atom) break;
    if (atom.type === 'empty') continue;
    items.push(atom);
  }
  return { type: 'row', items: items };
};
```

**Why this design**: `stopTokens` is passed down instead of using a class-level
"mode" flag, which keeps the parser stateless across recursion.

### 3.4 `parseScriptedAtom()` — attach `^` / `_` / `'`

Parses one atom, then greedily reads any trailing `^…`, `_…`, or `'` (prime).
Combines them into a `supsub` node when present.

```javascript
LatexParser.prototype.parseScriptedAtom = function () {
  var base = this.parseAtom();
  if (!base) return null;
  if (base.type === 'empty' || base.type === 'space' || base.type === 'newline') return base;

  var sub = null, sup = null;
  while (!this.eof()) {
    this.skipSpaces();
    var c = this.peek();
    if (c === '^' && !sup) { this.pos++; sup = this.parseArg(); }
    else if (c === '_' && !sub) { this.pos++; sub = this.parseArg(); }
    else if (c === "'") { /* count primes, build sup with ′ character */ }
    else break;
  }
  if (sub || sup) return { type: 'supsub', base: base, sub: sub, sup: sup };
  return base;
};
```

**Prime handling** — a run of `'` becomes a single superscript containing
Unicode prime marks (`\u2032` repeated). This means `x''` becomes
`supsub{base:x, sup:token{value:'″'}}`.

### 3.5 `parseAtom()` — a single atom

Handles `\`, `{ … }`, `^`, `_`, `&`, and ordinary characters. Everything else is
dispatched through `classifyChar`.

### 3.6 `classifyChar(c)` — character → token kind

Maps a character to one of three token kinds. This is what MathML calls
`mi` (identifier), `mn` (number), `mo` (operator):

| Character class | `kind` | CSS |
|---|---|---|
| `[0-9]` | `mn` | upright |
| `[a-zA-Z]` | `mi` | italic |
| operator / punctuation | `mo` | upright |

Special-case: `-` is replaced by `−` (U+2212 minus) for better spacing,
`*` by `∗`.

### 3.7 `parseArg()` — one argument

Reads either `{ … }` (balanced), a single `\command`, or a single character.
Used everywhere an argument is required (`\frac` numerator, `^` superscript,
`\sqrt` body, …).

### 3.8 `parseCommand()` — the `\` dispatcher

After `\`, look at the next character:

- **Letter** → read a run of letters (`\frac`, `\sqrt`, `\mathbf`, …) and
  dispatch to `parseNamedCommand(name)`.
- **Non-letter** → dispatch to `parseSpecialCommand(c)` (e.g. `\,`, `\\`, `\{`).

### 3.9 `parseSpecialCommand(c)` — single-character commands

```javascript
var spaceMap = { ',':'0.17em', ';':'0.28em', ':':'0.22em', '>':'0.22em', ' ':'0.25em' };
```

- Spaces (`\,` …) → `space` node
- `!` → `empty` node (negative space)
- `\\` → `newline` node
- `{`, `}`, `|`, `$`, `%`, `&`, `#`, `_`, `^` → literal token

### 3.10 `parseNamedCommand(name)` — the big switch

Reads arguments as needed, then returns one AST node. Structure:

```javascript
LatexParser.prototype.parseNamedCommand = function (name) {
  if (FONT_CMDS[name])     return { type:'styled',  cssClass:FONT_CMDS[name], body:this.parseArg() };
  if (ACCENTS[name])       return { type:'accent',  accent:ACCENTS[name],     body:this.parseArg() };
  if (STRETCH_OVER[name])  return { type:'over',    cssClass:STRETCH_OVER[name], body:this.parseArg() };

  switch (name) {
    case 'frac': return { type:'frac', num:this.parseArg(), den:this.parseArg() };
    case 'sqrt': /* optional [index], then body */ ;
    case 'left': /* read delimiter, parseExpr(['\\right']), read closing delimiter */ ;
    case 'begin': /* read env name, parseEnvRows() */ ;
    /* … */
  }
};
```

The switch handles:

- **Structural commands**: `\frac`, `\sqrt`, `\binom`, `\boxed`, `\overset`,
  `\underset`, `\text`, `\left`, `\right`, `\begin`, `\end`
- **Spacing**: `\quad`, `\qquad`
- **Ignored**: `\displaystyle`, `\limits`, `\big`, `\Big`, `\middle`, …
  (parsed to `empty`, no visual effect in this simple engine)
- **Fallback**: lookup in `SYMBOLS` / `LARGE_OPS` / `FUNC_NAMES`. Unknown names
  become an upright identifier token so they are visible for debugging.

### 3.11 `readDelimiter()` — for `\left` / `\right`

Reads one delimiter: `.` means "no delimiter" (returns `''`), `\` followed by
letters reads `\langle`, `\lfloor`, `\vert`, `\Vert`, … via a small map,
otherwise returns the single character.

### 3.12 `parseEnvRows()` — table rows for matrix / aligned / cases

```javascript
LatexParser.prototype.parseEnvRows = function () {
  var rows = [], currentRow = [], currentCell = { type:'row', items:[] };
  while (!this.eof()) {
    /* … */
    if (rest.indexOf('\\end') === 0) { /* consume, break */ }
    if (rest.indexOf('\\\\')  === 0) { /* new row */ }
    if (this.peek() === '&')        { /* new cell */ }
    /* else: parse one scripted atom and append to currentCell.items */
  }
  return rows;   // Array of Array of row-nodes
};
```

Each `\\` ends a row, each `&` ends a cell. Return value is passed to a
`matrix` node.

### 3.13 Quick trace

Input: `$$x=\frac{-b\pm\sqrt{b^2-4ac}}{2a}$$`

AST (abridged):

```
row
├── token mi  "x"
├── token mo  "="
└── frac
    ├── num  row [ token mo "−", token mi "b", token mo "±",
    │              sqrt ( row [ token mi "b", supsub{sup:"2"}, mo "−",
    │                              token mn "4", token mi "a", token mi "c" ] ) ]
    └── den  row [ token mn "2", token mi "a" ]
```

---

## 4. Stage 2 — HTML rendering

`renderNode(node)` walks the AST and returns a **string of HTML**. One function,
one switch, no side effects.

### 4.1 Function shape

```javascript
function renderNode(node) {
  if (!node) return '';
  switch (node.type) {
    case 'char':   /* … */ ;
    case 'token':  if (node.kind === 'mi') return '<i class="m-mi">' + escapeXml(node.value) + '</i>';
                   return escapeXml(node.value);
    case 'frac':   return '<span class="m-frac">' +
                           '<span class="m-num">' + renderNode(node.num) + '</span>' +
                           '<span class="m-line"></span>' +
                           '<span class="m-den">' + renderNode(node.den) + '</span>' +
                         '</span>';
    /* … */
  }
}
```

### 4.2 Key CSS classes

The HTML output targets these classes, all defined in the `<style>` block:

| Class | Role |
|---|---|
| `.m-math` | Root container, `white-space: nowrap`, serif font stack |
| `.m-frac`, `.m-num`, `.m-line`, `.m-den` | Fraction — three vertically stacked `<span>`s |
| `.m-sqrt`, `.m-sqrt-sign`, `.m-sqrt-line`, `.m-sqrt-body` | Square root — `√` glyph + horizontal bar |
| `.m-supsub`, `.m-sup`, `.m-sub`, `.m-supsub-stack` | Superscript / subscript |
| `.m-fence-pair`, `.m-fence-open`, `.m-fence-close`, `.m-fence-content` | Brackets — stretched via `transform: scaleY()` |
| `.m-aligned`, `.m-aligned-row`, `.m-aligned-cell` | Aligned environment (`display: table`) |
| `.m-matrix`, `.m-matrix-row`, `.m-matrix-cell` | Matrix (`display: table`) |
| `.m-boxed` | `1px solid` border |
| `.m-overrightarrow`, `.m-overline`, `.m-accent` | Decoration above or below the body |

### 4.3 Why `background-color` for the fraction bar?

Instead of `border-bottom` (which some older browsers skip when combined with
`overflow`), the fraction bar and square-root bar are **empty `<span>` elements
with a `background-color: #000`**. This renders reliably everywhere:

```css
.m-frac .m-line { display: block; height: 1.5px; background-color: #000; }
.m-sqrt .m-sqrt-line { display: block; height: 1.5px; background-color: #000; }
```

### 4.4 Brackets stretch — the two-step trick

1. In HTML, the bracket is a plain `.m-fence-open` span with
   `transform-origin: center center`.
2. After the DOM is inserted, a small function walks the tree and applies
   `scaleY()` based on measured content height. (This is not shown in the HTML
   pipeline above because the HTML path uses `transform` directly.)

In CSS the `transform: scaleY()` scales around the vertical center, so the
bracket visually wraps the content. In the Canvas path, `drawStretchedChar()`
does an equivalent computation with exact baseline math (see §5.4).

---

## 5. Stage 3 — Canvas rendering

The Canvas renderer has **two functions**, mirroring HTML’s one:

- `cmeasure(node, size)` → `{width, height, ascent, descent}`
- `cdraw(node, x, baselineY, size)` → `width`

They are called in a strict **measure-then-draw** pattern:
`renderFormulaToCanvas()` measures the whole AST first, allocates a canvas
of that size, then calls `cdraw()` once.

### 5.1 Global 2D context

```javascript
var CANVAS_FONT = '"Cambria Math", "Times New Roman", "STIX Two Math", serif';
var cctx = null;   // active 2D context, set by renderFormulaToCanvas
```

Only one 2D context is active at a time; `renderFormulaToCanvas` sets `cctx`
before measuring, leaves it set for drawing, then resets it to `null`.

### 5.2 `cfont(kind, func, size)` — font string

Returns `'italic <size>px ' + CANVAS_FONT` for identifiers (`mi`) that are not
function names, otherwise `'<size>px ' + CANVAS_FONT`. This mimics LaTeX’s
`letters are italic, digits and operators are upright` convention.

### 5.3 `cmeasure(node, size)` — layout record

Each node type has a dedicated `case`. The important ones:

**`frac`** — two sub-measurements plus a gap and a 1-px line:

```javascript
case 'frac': {
  var subSize = size * 0.75;
  var num = cmeasure(node.num, subSize);
  var den = cmeasure(node.den, subSize);
  var gap = Math.max(3, size * 0.12);
  var lineW = Math.max(num.width, den.width) + 4;
  return {
    width:  lineW,
    height: num.height + den.height + gap * 2 + 1,
    ascent: num.height + gap + 1,   // baseline sits just below the bar
    descent: den.height + gap
  };
}
```

**`matrix`** — **this is where the first big bug lived**. The correct rule is
`ascent = height of the first row only`; everything below is *descent*:

```javascript
case 'matrix': {
  /* measure each cell, compute colWidths[c], rowA[r], rowD[r], rowH[r] */
  var totalH = 0;
  for (var r = 0; r < nRows; r++) totalH += rowH[r];
  totalH += (nRows - 1) * rowGap;

  // FIXED: ascent is just the first row's ascent; the rest is descent
  var matrixAscent  = rowA[0] || size * 0.7;
  var matrixDescent = totalH - matrixAscent;
  return { width: totalW, height: totalH,
           ascent: matrixAscent, descent: matrixDescent };
}
```

Before the fix, the code did `totalAscent += rowA[r-1] + rowD[r-1] + rowGap`
for every row, which inflated `ascent` to `nRows × rowHeight`. Since the
baseline position is `pad + ascent`, the second and third rows were drawn
*below* the canvas edge and got clipped — hence "only the first row shows".

**`supsub`** — **the second big bug**. The `ascent`/`descent` formulas in
`cmeasure` must match the y-offsets used in `cdraw`:

```javascript
case 'supsub': {
  var b = cmeasure(node.base, size);
  var sSize = size * 0.7;
  var sub = node.sub ? cmeasure(node.sub, sSize) : { width:0, ascent:0, descent:0 };
  var sup = node.sup ? cmeasure(node.sup, sSize) : { width:0, ascent:0, descent:0 };

  // FIXED: use the same constants as cdraw
  var supShift = node.sup ? Math.max(size * 0.4, sup.ascent * 0.7) : 0;
  var subShift = node.sub ? Math.max(size * 0.15, sub.descent * 0.7) : 0;

  var ascent  = Math.max(b.ascent,  supShift + sup.ascent);
  var descent = Math.max(b.descent, subShift + sub.descent);
  return { width: b.width + Math.max(sub.width, sup.width) + 1,
           height: ascent + descent, ascent: ascent, descent: descent };
}
```

Before the fix, `cmeasure` used `b.ascent * 0.4` while `cdraw` used
`size * 0.4`. On the sample formula, this made `ascent` come out 40 % larger
than the actual draw height, so the square-root bar above the multi-line
expression landed far above the content (the "√ and content separated" symptom).

### 5.4 `cdraw(node, x, baselineY, size)` — painting

Each node type is drawn relative to `(x, baselineY)`. Baseline `y` is the
horizontal line where letters sit. Ascent goes *up* (subtract from `y`), descent
goes *down* (add to `y`).

**Fraction** — draw numerator above, denominator below, stroke a bar at
`baselineY`:

```javascript
case 'frac': {
  cdraw(node.num, x + (w - num.width) / 2, baselineY - gap - num.descent, subSize);
  cctx.beginPath();
  cctx.moveTo(x + 2, baselineY);
  cctx.lineTo(x + w - 2, baselineY);
  cctx.stroke();
  cdraw(node.den, x + (w - den.width) / 2, baselineY + gap + den.ascent, subSize);
  return w;
}
```

**Square root** — the `√` glyph is drawn once at the given font size; if the
body is multi-line, its `ctx.scale(1, scaleSignY)` stretches the glyph to cover
the entire body height before drawing the top bar:

```javascript
case 'sqrt': {
  var sqrtTotalH = body.ascent + body.descent;
  if (sqrtTotalH > size * 1.15) {
    var scaleSignY = sqrtTotalH / size;
    cctx.save();
    cctx.translate(x, baselineY - body.ascent + size * 0.75 * scaleSignY);
    cctx.scale(1, scaleSignY);
    cctx.fillText('√', 0, 0);
    cctx.restore();
  } else {
    cctx.fillText('√', x, baselineY);
  }
  // top bar
  cctx.beginPath();
  cctx.moveTo(x + signW - 2, baselineY - body.ascent - 2);
  cctx.lineTo(x + signW + body.width + 2, baselineY - body.ascent - 2);
  cctx.stroke();
  cdraw(node.body, x + signW, baselineY, subSize);
  return signW + body.width + 4;
}
```

**Brackets** — delegated to `drawStretchedChar()` for exact vertical alignment:

```javascript
function drawStretchedChar(ch, x, baselineY, innerAscent, innerDescent, fontSize) {
  cctx.font = fontSize + 'px ' + CANVAS_FONT;
  var m = cctx.measureText(ch);

  // actualBoundingBox* is available in Chrome 77+; fall back to 0.75×fontSize
  var A = (typeof m.actualBoundingBoxAscent === 'number' && m.actualBoundingBoxAscent > 0)
            ? m.actualBoundingBoxAscent : fontSize * 0.75;
  var D = (typeof m.actualBoundingBoxDescent === 'number' && m.actualBoundingBoxDescent > 0)
            ? m.actualBoundingBoxDescent : fontSize * 0.25;

  var targetH  = innerAscent + innerDescent;
  var scaleY   = targetH > 0 ? Math.max(1, targetH / (A + D)) : 1;
  var baseY    = baselineY - innerAscent + A * scaleY;   // where the glyph sits

  cctx.save();
  cctx.translate(x, baseY);
  cctx.scale(1, scaleY);
  cctx.textAlign      = 'left';
  cctx.textBaseline   = 'alphabetic';
  cctx.fillText(ch, 0, 0);
  cctx.restore();
  return m.width;
}
```

The formula for `baseY` is the key:

- Before `scaleY`, glyph’s top = `A` above the current baseline.
- After scaling, glyph’s top = `A × scaleY` above the current baseline.
- We want the glyph’s top at `baselineY - innerAscent`.
- Therefore `baseY = baselineY - innerAscent + A × scaleY`.

**Matrix** — each row’s cell baseline is `curY + rowA[r]` where `curY` advances
by `rowH[r] + rowGap`. First-row baseline equals the caller’s `baselineY`
because `curY` starts at `baselineY - rowA[0]`:

```javascript
var curY = baselineY - rowA[0];
for (var r = 0; r < nRows; r++) {
  var curX = tableX;
  for (var c = 0; c < rows[r].length; c++) {
    var cellY = curY + rowA[r];
    cdraw(rows[r][c], cellX, cellY, size);
    curX += colWidths[c] + colGap;
  }
  curY += rowH[r] + rowGap;
}
```

The bracket pair for `pmatrix`, `bmatrix`, `Bmatrix`, `vmatrix`, `Vmatrix`,
`cases` is drawn with two `drawStretchedChar()` calls, using the matrix’s
`(ascent, descent)` pair.

### 5.5 `renderFormulaToCanvas(latex, baseSize)` — the orchestration

```javascript
function renderFormulaToCanvas(latex, baseSize) {
  baseSize = baseSize || 24;

  // 1. Parse
  var ast = new LatexParser(latex).parse();

  // 2. Measure — set up a scratch context
  cctx = document.createElement('canvas').getContext('2d');
  var size = cmeasure(ast, baseSize);

  // 3. Allocate output canvas with padding and 2× scale
  var pad = 16, scale = 2;
  var finalW = Math.ceil((size.width  + pad * 2) * scale);
  var finalH = Math.ceil((size.height + pad * 2) * scale);

  // 4. Clamp to 8000 px to avoid OOM on huge formulas
  var maxDim = 8000;
  if (finalW > maxDim) scale = maxDim / (size.width  + pad * 2);
  if (finalH > maxDim) scale = maxDim / (size.height + pad * 2);
  finalW = Math.ceil((size.width  + pad * 2) * scale);
  finalH = Math.ceil((size.height + pad * 2) * scale);

  var canvas = document.createElement('canvas');
  canvas.width  = finalW;
  canvas.height = finalH;
  cctx = canvas.getContext('2d');

  // 5. White background
  cctx.fillStyle = '#ffffff';
  cctx.fillRect(0, 0, finalW, finalH);

  // 6. Apply scale and set up drawing state
  cctx.scale(scale, scale);
  cctx.fillStyle   = '#000000';
  cctx.strokeStyle = '#000000';
  cctx.lineWidth   = 1;

  // 7. Draw once
  var baselineY = pad + size.ascent;
  cdraw(ast, pad, baselineY, baseSize);

  cctx = null;
  return canvas;
}
```

Two-pass layout (measure then draw) means the output canvas is always exactly
the right size; there is no wasted space and nothing is clipped.

---

## 6. Stage 4 — Export pipeline

`exportFormula()` is the entry point invoked when the user clicks a
**PNG** or **JPG** button.

```javascript
function exportFormula(latex, format, blockEl) {
  // 1. Canvas render
  var canvas;
  try { canvas = renderFormulaToCanvas(latex, 24); }
  catch (e) { showExportError(blockEl, 'Canvas rendering failed: ' + e.message); return; }
  if (!canvas || canvas.width === 0 || canvas.height === 0) {
    showExportError(blockEl, 'Empty canvas'); return;
  }

  // 2. toDataURL — the only export API we rely on (IE9+)
  var mime = format === 'jpg' ? 'image/jpeg' : 'image/png';
  var dataUrl;
  try { dataUrl = canvas.toDataURL(mime, 0.92); }
  catch (e) { showExportError(blockEl, 'toDataURL failed: ' + e.message); return; }

  // 3. Show the image inline (right-click / long-press save)
  showExportPreview(blockEl, dataUrl, format, canvas.width, canvas.height);

  // 4. Best-effort auto-download (silently fails on old browsers)
  tryAutoDownload(dataUrl, format);
}
```

### 6.1 Why `toDataURL` and not `toBlob`?

`toBlob` is *asynchronous* and its callback can be starved or dropped by some
browsers when combined with `URL.createObjectURL`. In practice, an old
browser can accept `canvas.toBlob(cb)` and then **never invoke `cb`** — the
download is silently lost.

`canvas.toDataURL()` is **synchronous**, available since IE 9, and cannot be
"dropped". It gives us a data URL that we can:

1. Put into an `<img src="…">` so the user can *see* it — no download needed.
2. Give to an `<a download href="…">` for one-click save in modern browsers.
3. Ask the user to right-click → **Save image as…** on any browser.

This single-path design guarantees the image is **always visible**, even if the
download mechanisms fail.

### 6.2 `showExportPreview(blockEl, dataUrl, format, w, h)`

Builds and inserts a `.formula-export-preview` block **immediately after the
`.m-display` div** inside the formula block. Its structure:

```html
<div class="formula-export-preview">
  <img alt="Exported formula (PNG)" src="data:image/png;base64,…">
  <div class="formula-export-hint">
    ✓ PNG ready (400×120px)
    Right-click the image → Save image as…
    On touch devices: long-press the image → Save image
  </div>
  <div class="formula-export-controls">
    <a class="formula-export-dl" download="formula-<ts>.png"
       href="data:image/png;base64,…">↓ Download PNG</a>
    <button class="formula-export-close">✕ Close</button>
  </div>
</div>
```

Any previous preview inside the same `blockEl` is removed first so clicking
**PNG** then **JPG** replaces the old image rather than stacking.

### 6.3 `tryAutoDownload(dataUrl, format)`

Only tries the `<a download>` mechanism. If `a.download` is not supported
(Safari 5.0, old IE), the function **returns without error**. The user can
still right-click the visible preview image.

### 6.4 `showExportError(blockEl, msg)`

Inserts a red `.formula-export-error` banner into the block. It is auto-removed
after 10 seconds. This replaces `alert()` — `alert` is often blocked or
invisible in embedded browser windows.

---

## 7. Stage 5 — Mixed text rendering

The Input text can contain a mixture of Markdown-like structure and math. Two
functions dispatch the text:

- `renderMixed(text)` — top level, splits by lines
- `renderInline(text)` — within a line, splits by `$`

### 7.1 `renderMixed(text)` — line-oriented dispatcher

```javascript
function renderMixed(text) {
  var lines = text.split('\n');
  var html = '';
  var i = 0;
  while (i < lines.length) {
    var line = lines[i];
    var trimmed = line.replace(/^\s+/, '');

    if (trimmed.indexOf('$$') === 0) { /* multi-line $$…$$ block */ i++; continue; }
    if (/^### /.test(line)) { html += '<h4 class="md-h4">…</h4>'; i++; continue; }
    if (/^## /.test(line))  { html += '<h3 class="md-h3">…</h3>'; i++; continue; }
    if (/^# /.test(line))   { html += '<h2 class="md-h2">…</h2>'; i++; continue; }
    if (/^\s*---\s*$/.test(line)) { html += '<hr class="md-hr">'; i++; continue; }
    if (line.trim() === '')  { html += '<div style="height:0.5em;"></div>'; i++; continue; }

    html += '<div class="md-p">' + renderInline(line) + '</div>';
    i++;
  }
  return html;
}
```

**Why line-oriented?** Earlier versions split on `$` globally, which tore
inline formulas out of headings (`## Distance $v$` produced `<h3>Distance </h3>`
followed by a bare `v`). Processing line by line means the heading keeps its
inline formula intact.

**Multi-line `$$` block handling:** when a line begins with `$$` and does not
contain the closing `$$`, the parser keeps consuming subsequent lines until it
finds one. `\begin{aligned}` blocks in the sample data span 4 lines this way.

### 7.2 `renderInline(text)` — inline splitter

Within one line, split on `$`:

```javascript
function renderInline(text) {
  var html = '', i = 0;
  while (i < text.length) {
    if (text[i] === '$' && text[i + 1] === '$') { /* display inside line */ }
    else if (text[i] === '$') {
      var end = text.indexOf('$', i + 1);
      if (end === -1) { html += escapeXml(text.slice(i)); break; }
      html += latexToHtml(text.slice(i + 1, end), false);
      i = end + 1;
    } else {
      var j = text.indexOf('$', i); if (j === -1) j = text.length;
      html += escapeXml(text.slice(i, j));
      i = j;
    }
  }
  return html;
}
```

### 7.3 `latexToHtml(latex, display)` — the crossover

```javascript
function latexToHtml(latex, display) {
  try {
    var ast = new LatexParser(latex).parse();
    var inner = renderNode(ast);
    if (display) {
      return '<div class="formula-block" data-latex="' + escapeXml(latex) + '">' +
               '<div class="m-display m-math">' + inner + '</div>' +
               '<div class="formula-actions">' +
                 '<button class="formula-save-btn" data-format="png">PNG</button>' +
                 '<button class="formula-save-btn" data-format="jpg">JPG</button>' +
               '</div>' +
             '</div>';
    }
    return '<span class="m-math m-inline">' + inner + '</span>';
  } catch (err) {
    /* render an inline error badge with the message */
  }
}
```

The `data-latex` attribute on the wrapper stores the **original source**, not
the HTML. When the user later clicks **PNG**, `exportFormula` reads that
attribute and re-parses it through the Canvas path — one source of truth for
the formula.

---

## 8. Event binding

### 8.1 `bindSaveButtons()` — attach onclick directly

```javascript
function bindSaveButtons() {
  var blocks = previewEl.getElementsByClassName('formula-block');
  for (var i = 0; i < blocks.length; i++) {
    (function (block) {
      var latex = block.getAttribute('data-latex') || '';
      var btns = block.getElementsByClassName('formula-save-btn');
      for (var j = 0; j < btns.length; j++) {
        (function (btn) {
          var fmt = btn.getAttribute('data-format') || 'png';
          btn.onclick = function () {
            exportFormula(latex, fmt, block);
            return false;
          };
        })(btns[j]);
      }
    })(blocks[i]);
  }
}
```

**Why direct `onclick` instead of event delegation?** Because on old browsers
(and on touch devices) delegated events via `e.target` occasionally miss the
button. Using `btn.onclick = function() { … }` inside an IIFE captures the
right `latex` and `block` by closure — no lookup at click time.

**Why `return false`?** Prevents default form submission if the button ever
ends up inside a `<form>` (it does not here, but the behavior is safer).

### 8.2 Bind timing

`bindSaveButtons()` is called at the end of `render()`, after
`previewEl.innerHTML = renderMixed(text)`. That ensures all buttons exist
before handlers are attached.

### 8.3 Top-level controls

```javascript
$('btnRender').onclick   = render;
$('btnUnescape').onclick = function () { srcEl.value = unescapeTex(srcEl.value); render(); };
$('btnSimple').onclick   = function () { srcEl.value = simpleToLatex(srcEl.value); render(); };
$('btnSample').onclick   = function () { srcEl.value = SAMPLE; render(); };
$('btnClear').onclick    = function () { srcEl.value = ''; previewEl.innerHTML = ''; srcEl.focus(); };
```

The `SAMPLE` array is joined with `'\n'` at startup and lives in a single
variable; the **Load Sample** button resets the input to that value.

### 8.4 Auto-render debounce

```javascript
var debounceTimer = null;
srcEl.addEventListener('input', function () {
  if (!optAuto.checked) return;
  clearTimeout(debounceTimer);
  debounceTimer = setTimeout(render, 300);
});
```

Every keystroke restarts a 300 ms timer. When the user pauses, one `render()`
fires. This prevents re-parsing on every character while keeping the preview
feeling responsive.

---

## 9. Utility functions

### 9.1 `escapeXml(s)`

```javascript
function escapeXml(s) {
  return String(s).replace(/[&<>"']/g, function (c) {
    return { '&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;' }[c];
  });
}
```

Every literal string that goes into HTML (from the user, or from the parser’s
`mtext` nodes) passes through this. The only places that *don’t* use it are
places where the string is *already* HTML from `renderNode`.

### 9.2 `unescapeTex(s)`

Converts escaped-Latex-backslashes back to single backslashes:

```
'\\frac{a}{b}'  →  '\frac{a}{b}'
```

The implementation uses a placeholder `\u0000` to avoid collapsing real
double-backslashes that appear in `\begin{aligned}…\end{aligned}`:

```javascript
function unescapeTex(s) {
  return String(s)
    .replace(/\\\\/g, '\u0000')          // protect every \\ pair
    .replace(/\u0000(?=[A-Za-z])/g, '\\') // \\ before a letter → \
    .replace(/\u0000/g, '\\\\')          // \\ elsewhere stays \\
    .replace(/\\n(?![A-Za-z])/g, '\n')
    .replace(/\\t(?![A-Za-z])/g, '\t')
    /* … */;
}
```

### 9.3 `simpleToLatex(input)`

Converts a simplified notation to LaTeX source. Rules applied in a loop until
no more changes:

| Pattern | Becomes |
|---|---|
| `sqrt(x^2+1)` | `\sqrt{x^2+1}` |
| `(a+b)/(c+d)` | `\frac{a+b}{c+d}` |
| `a/(b+c)` | `\frac{a}{b+c}` |
| `a/b` | `\frac{a}{b}` |
| `x^(n+1)` | `x^{n+1}` |
| `x_(i,j)` | `x_{i,j}` |
| `<=` `>=` `!=` `->` | `\le` `\ge` `\ne` `\to` |
| `alpha` `beta` `gamma` … | `\alpha` `\beta` `\gamma` … |
| `*` | `\cdot` |

The loop applies rules **inside-out** (innermost first) because each
simplification produces `\frac{…}{…}` braces that must be resolved before
outer rules run.

---

## 10. Master render pipeline

`render()` is the single entry point for all UI actions.

```javascript
function render() {
  var text = srcEl.value;

  // Optional: collapse escaped backslashes
  if (optUnesc.checked) text = unescapeTex(text);

  // Optional: wrap a bare formula in $$…$$ if no delimiters are present
  var hasDelim = /\$|\\\(|\\\[/.test(text);
  if (optWrap.checked && !hasDelim && text.trim()) text = '$$' + text + '$$';

  // Render — this is the only DOM mutation
  previewEl.innerHTML = renderMixed(text);

  // Rebind save buttons on the freshly built DOM
  bindSaveButtons();
}
```

`render()` is **synchronous** and idempotent. It replaces `#preview`’s content
wholesale; no incremental patching, no diffing.

---

## 11. Extension points

If you want to add a new LaTeX construct:

1. **Parse.** In `parseNamedCommand` (or `parseSpecialCommand` for
   single-char commands), add a `case` or a lookup table entry that returns a
   new AST node type.
2. **HTML render.** In `renderNode`, add a `case` that returns the HTML
   representation.
3. **Canvas measure.** In `cmeasure`, add a `case` that returns
   `{width, height, ascent, descent}`.
4. **Canvas draw.** In `cdraw`, add a `case` that draws the same thing,
   returning the width it consumed.
5. **Symbol table.** If the command maps to a Unicode char, add an entry to
   `SYMBOLS`.

No other file or function needs to change. The two renderers are completely
decoupled by the AST — you can implement HTML but not Canvas (the preview works
but export shows an empty formula) or vice versa.

### 11.1 Example — adding a `\color{red}{…}` command

```javascript
// 1. Parse
case 'color': {
  /* read the color argument, then the body */
  var colorName = this.parseArg();  // e.g. token{value:'red'}
  var body = this.parseArg();
  return { type:'colored', color:colorName, body:body };
}

// 2. HTML render
case 'colored': {
  var c = node.color && node.color.value ? node.color.value : 'black';
  return '<span style="color:' + c + '">' + renderNode(node.body) + '</span>';
}

// 3. Canvas measure (transparent to color)
case 'colored': return cmeasure(node.body, size);

// 4. Canvas draw
case 'colored': {
  cctx.save();
  cctx.fillStyle = node.color.value || '#000';
  cctx.strokeStyle = cctx.fillStyle;
  var w = cdraw(node.body, x, baselineY, size);
  cctx.restore();
  return w;
}
```

That is the entire change: 15 lines in one file.

---

## 12. Reference — function index

| Function | Stage | Purpose |
|---|---|---|
| `escapeXml(s)` | util | HTML-escape a string |
| `LatexParser` | 1 | Parser class (constructor) |
| `LatexParser.prototype.parse` | 1 | Entry point |
| `…parseExpr` | 1 | Sequence of atoms |
| `…parseScriptedAtom` | 1 | Atom + `^` / `_` / `'` |
| `…parseAtom` | 1 | One atom |
| `…classifyChar` | 1 | Char → token kind |
| `…parseArg` | 1 | One argument (`{}` or `\cmd` or char) |
| `…parseCommand` | 1 | `\` dispatcher |
| `…parseSpecialCommand` | 1 | `\,`, `\\`, `\{` … |
| `…parseNamedCommand` | 1 | `\frac`, `\sqrt`, `\mathbf` … |
| `…readDelimiter` | 1 | `\left(` / `\right)` |
| `…parseEnvRows` | 1 | Matrix / aligned rows |
| `renderNode(node)` | 2 | AST → HTML string |
| `cfont(kind, func, size)` | 3 | Font selection for Canvas |
| `cmeasure(node, size)` | 3 | Layout record |
| `cdraw(node, x, baselineY, size)` | 3 | Paint onto Canvas |
| `drawStretchedChar(...)` | 3 | Stretched bracket drawing |
| `renderFormulaToCanvas(latex, baseSize)` | 3 | Measure + allocate + draw |
| `exportFormula(latex, format, blockEl)` | 4 | Render → preview → download |
| `showExportPreview(...)` | 4 | Insert the inline image |
| `showExportError(...)` | 4 | Insert an error banner |
| `tryAutoDownload(...)` | 4 | Best-effort `<a download>` |
| `renderMixed(text)` | 5 | Line-oriented dispatcher |
| `renderInline(text)` | 5 | `$…$` splitter |
| `latexToHtml(latex, display)` | 5 | Parse + `renderNode` + wrapper |
| `bindSaveButtons()` | 8 | Attach `onclick` to save buttons |
| `unescapeTex(s)` | 9 | `\\` → `\` |
| `simpleToLatex(input)` | 9 | Simplified syntax → LaTeX |
| `render()` | 10 | Master pipeline |

---

## 13. Reading order for new developers

If you are new to the code, read it in this order:

1. **Constants** (`SYMBOLS`, `FONT_CMDS`, …) — 20 lines
2. **`parseNamedCommand`** — see how a LaTeX command turns into an AST node
3. **`renderNode`** — see how an AST node turns into HTML
4. **`cmeasure` + `cdraw`** — see how layout is measured and painted
5. **`render()`** — see the pipeline tied together
6. **`bindSaveButtons` + `exportFormula`** — see the event loop that ties
   everything together

The file is about 2 200 lines total. Roughly:

- 400 lines parser
- 500 lines HTML renderer
- 600 lines Canvas renderer
- 400 lines export / UI
- 200 lines CSS
- 100 lines HTML shell

---

## 14. Design decisions worth knowing

**No framework.** No jQuery, no React, no Vue. Vanilla JS with ES5 syntax so
that even very old browsers run it. This also means the whole file can be
emailed, opened from a USB drive, or archived in a paper supplement.

**No MathML.** Chrome’s MathML Core only arrived in 2023. Chrome 60 (2018)
does not have it. MathML is therefore unusable for backward compatibility.

**No MathJax.** MathJax is a 1 MB dependency and needs a CDN. For an offline
single-file tool, embedding a rendering engine is the wrong trade-off.
Instead, ~1 000 lines of hand-written parser + renderer handle the common
LaTeX subset.

**Two renderers, one AST.** Having both an HTML path and a Canvas path is
redundant in principle, but in practice they serve different purposes:

- HTML preview is **cheap** — one DOM insertion
- Canvas rendering is **exact** — what you save is what you see, with no
  browser-specific CSS in the way

The AST is the shared contract. Adding a new command means updating both
renderers, which is exactly why the project is one file: the two must stay in
sync.

**`toDataURL` over `toBlob`.** See §6.1. The image is **shown**, not just
downloaded. That guarantees the user can always save it, regardless of browser
security policy.

**Measure-then-draw, not draw-then-measure.** Canvas does not auto-grow, so
you must allocate first. The two-pass approach costs one extra traversal of
the AST but eliminates edge cases where content is clipped.

---

## 15. Debugging tips

### 15.1 Inspect the AST

Open the browser console and run:

```javascript
var p = new LatexParser('x=\\frac{a}{b}');
console.log(JSON.stringify(p.parse(), null, 2));
```

`JSON.stringify` works because every AST node is plain JSON-serializable
objects — no `Map`, no `Set`, no cyclic references.

### 15.2 Check that a formula renders to the expected size

```javascript
cctx = document.createElement('canvas').getContext('2d');
var ast = new LatexParser('\\frac{a}{b}').parse();
console.log(cmeasure(ast, 24));
// → { width: 30, height: 36, ascent: 22, descent: 14 }
```

If `ascent` looks larger than `height`, there is a layout bug — one of the
node types is double-counting.

### 15.3 Reproduce an export failure

```javascript
var canvas = renderFormulaToCanvas('\\frac{a}{b}', 24);
console.log(canvas.width, canvas.height);
try {
  console.log(canvas.toDataURL('image/png').length);
} catch (e) {
  console.error('toDataURL failed', e);
}
```

- `canvas.width` and `canvas.height` should both be > 0. If either is 0, the
  formula failed to parse or the AST was empty.
- `toDataURL().length` should be several thousand characters for a real
  formula. If it throws, the browser is blocking canvas exports (privacy mode).

### 15.4 Trace a click

Put a breakpoint in `exportFormula`, or add:

```javascript
function exportFormula(latex, format, blockEl) {
  console.log('exportFormula called', { latex: latex, format: format });
  /* … */
}
```

If this line is never reached, the button click was not captured — check
`bindSaveButtons` timing and make sure the button element is not obscured by an
overlay.

---

## 16. Glossary

- **AST** — Abstract Syntax Tree. Here: an array of plain objects that mirrors
  the syntactic structure of a formula.
- **Baseline** — the horizontal line on which letters sit. Text and box tops
  are specified relative to it: `ascent` above, `descent` below.
- **Descent** — space below the baseline. The tail of a `g` or `y` uses it.
- **Ascent** — space above the baseline. A capital `X` uses it.
- **Box** — the bounding rectangle of a rendered element:
  `(width, height, ascent, descent)`.
- **Row** — a horizontal sequence of side-by-side atoms.
- **Fence** — a delimiter pair such as `( … )`. HTML: `.m-fence-*`.
  Canvas: `drawStretchedChar`.
- **Prime** — the `'` character. In LaTeX, `x'` is a shorthand for
  `x^{\prime}`.
- **`mi` / `mn` / `mo`** — MathML token kinds for *identifier*, *number*, and
  *operator*. Used here to decide italic vs. upright rendering.

---

That is the full reference. For usage, see `steps.md`. For the formula
gallery, see `README.md`.

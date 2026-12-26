# LaTeX Formula Viewer

A **single-file, offline** HTML tool that renders LaTeX-like formulas with HTML+CSS
(no MathML, no MathJax, no external dependencies) and lets you export any formula
as **PNG** or **JPG** directly in the browser.

---

## Quick start

1. Open `asmalllatexviewer.html` in any modern browser (Chrome 60+, Firefox 20+, Safari 6+).
2. Paste your LaTeX text (with `$...$` inline and `$$...$$` display delimiters).
3. Click **Render** (or just start typing — auto-render is on by default).
4. Hover any `$$...$$` block → click **PNG** / **JPG** → the image appears below the formula.
5. **Right-click the image → Save image as…** (or long-press on touch devices) to save it.

---

## Why this works on old browsers

| Feature | How it's done | Min browser |
|---|---|---|
| Formula layout | HTML `<span>` + CSS (`table`, `inline-block`) | Any |
| Fractions | Two stacked blocks + a `background-color` bar | Any |
| Square roots | `√` glyph + a `background-color` underline | Any |
| Bracket stretching | `transform: scaleY()` + `actualBoundingBoxAscent` | Chrome 77+ (falls back to `0.75×fontSize`) |
| PNG/JPG export | Canvas 2D `fillText` / `lineTo` / `strokeRect` | Chrome 20+ / Firefox 20+ |
| Download | `canvas.toDataURL()` + `<a download>` | IE 9+ (falls back to new window) |

No network requests. No CDN. No `foreignObject`. Works completely offline.

---

## Sample formulas

Below is the full gallery of formulas shipped in `simplelatex.html`.
Each entry has the **LaTeX source** and a **rendered image** (exported by the tool itself).

> **How to regenerate the images**: open `simplelatex.html`, click **Load Sample**,
> then for every formula click **PNG** → right-click the preview → **Save image as…**
> into `formulas/` with the exact filename shown in the caption.

---

### 1. Projection of a point onto an axis

**LaTeX source:**
```latex
u=\frac{l(x-x_0)+m(y-y_0)+n(z-z_0)}{\sqrt{l^2+m^2+n^2}}
```

![Distance to the axis](formulas/01-u-formula.png)

---

### 2. Distance to the axis (squared form)

**LaTeX source:**
```latex
v^2=\|\overrightarrow{M_0M}\|^2-u^2
```

![Distance squared](formulas/02-v-squared.png)

---

### 3. Distance to the axis (expanded)

**LaTeX source:**
```latex
v^2=(x-x_0)^2+(y-y_0)^2+(z-z_0)^2
  - \left(\frac{l(x-x_0)+m(y-y_0)+n(z-z_0)}{\sqrt{l^2+m^2+n^2}}\right)^2
```

![Distance expanded](formulas/03-v-expanded.png)

---

### 4. Cross-product form of the distance

**LaTeX source:**
```latex
v=\frac{|\overrightarrow{M_0M}\times\mathbf{s}|}{s}
 =\frac{\sqrt{\begin{aligned}[t]
   &[m(z-z_0)-n(y-y_0)]^2\\
  +&[n(x-x_0)-l(z-z_0)]^2\\
  +&[l(y-y_0)-m(x-x_0)]^2
 \end{aligned}}}{\sqrt{l^2+m^2+n^2}}
```

![Cross product](formulas/04-cross-product.png)

---

### 5. General surface of revolution

**LaTeX source:**
```latex
\boxed{
  f\!\left(
    \frac{l(x-x_0)+m(y-y_0)+n(z-z_0)}{\sqrt{l^2+m^2+n^2}},\;
    \sqrt{(x-x_0)^2+(y-y_0)^2+(z-z_0)^2
      - \left(\frac{l(x-x_0)+m(y-y_0)+n(z-z_0)}{\sqrt{l^2+m^2+n^2}}\right)^2}
  \right)=0
}\qquad (v\ge 0)
```

![Surface of revolution](formulas/05-surface-revolution.png)

---

## Classic formulas

### 6. Quadratic formula

**LaTeX source:**
```latex
x=\frac{-b\pm\sqrt{b^2-4ac}}{2a}
```

![Quadratic formula](formulas/06-quadratic.png)

---

### 7. Binomial theorem

**LaTeX source:**
```latex
(a+b)^n=\sum_{k=0}^{n}\binom{n}{k}a^{n-k}b^k
```

![Binomial theorem](formulas/07-binomial.png)

---

### 8. Taylor series

**LaTeX source:**
```latex
e^x = \sum_{n=0}^{\infty}\frac{x^n}{n!}
    = 1 + x + \frac{x^2}{2!} + \frac{x^3}{3!} + \cdots
```

![Taylor series](formulas/08-taylor.png)

---

### 9. Euler's identity

**LaTeX source:**
```latex
e^{i\pi}+1=0
```

![Euler's identity](formulas/09-euler.png)

---

### 10. Definite integral

**LaTeX source:**
```latex
\int_0^\infty e^{-x^2}\,dx = \frac{\sqrt{\pi}}{2}
```

![Definite integral](formulas/10-integral.png)

---

### 11. Limit

**LaTeX source:**
```latex
\lim_{x\to 0}\frac{\sin x}{x}=1
```

![Limit](formulas/11-limit.png)

---

### 12. Matrix (3×3)

**LaTeX source:**
```latex
A=\begin{pmatrix}
  a_{11} & a_{12} & a_{13}\\
  a_{21} & a_{22} & a_{23}\\
  a_{31} & a_{32} & a_{33}
\end{pmatrix}
```

![Matrix](formulas/12-matrix.png)

---

### 13. Determinant (2×2)

**LaTeX source:**
```latex
\det(A)=\begin{vmatrix}a & b\\ c & d\end{vmatrix}=ad-bc
```

![Determinant](formulas/13-determinant.png)

---

### 14. Piecewise function

**LaTeX source:**
```latex
f(x)=\begin{cases}
  x^2, & x\ge 0\\
  -x,  & x<0
\end{cases}
```

![Piecewise function](formulas/14-piecewise.png)

---

### 15. Vector dot product

**LaTeX source:**
```latex
\vec{a}\cdot\vec{b} = a_1b_1+a_2b_2+a_3b_3
```

![Dot product](formulas/15-dot-product.png)

---

### 16. Greek letters

**LaTeX source:**
```latex
\alpha,\beta,\gamma,\delta,\epsilon,\zeta,\eta,\theta,\iota,\kappa,
\lambda,\mu,\nu,\xi,\pi,\rho,\sigma,\tau,\phi,\chi,\psi,\omega
```

![Greek letters](formulas/16-greek.png)

---

### 17. Pythagorean identity

**LaTeX source:**
```latex
\sin^2\theta+\cos^2\theta=1
```

![Pythagorean identity](formulas/17-sin2-cos2.png)

---

### 18. Angle addition formula

**LaTeX source:**
```latex
\sin(\alpha+\beta)=\sin\alpha\cos\beta+\cos\alpha\sin\beta
```

![Angle addition](formulas/18-sin-sum.png)

---

### 19. Sum of natural numbers

**LaTeX source:**
```latex
\sum_{k=1}^{n} k = \frac{n(n+1)}{2}
```

![Sum of natural numbers](formulas/19-sum-natural.png)

---

### 20. Law of cosines (boxed)

**LaTeX source:**
```latex
\boxed{a^2 = b^2 + c^2 - 2bc\cos A}
```

![Law of cosines](formulas/20-boxed-cosine.png)

---

## Supported LaTeX syntax

| Category | Commands |
|---|---|
| Fractions | `\frac` `\dfrac` `\tfrac` |
| Roots | `\sqrt{x}` `\sqrt[n]{x}` |
| Sub/superscripts | `x^2` `x_i` `x_i^2` `x'` `x''` |
| Binomial | `\binom{n}{k}` |
| Delimiters | `\left( … \right)` `\left[ … \right]` `\left\{ … \right\}` `\left| … \right|` |
| Matrices | `pmatrix` `bmatrix` `Bmatrix` `vmatrix` `Vmatrix` |
| Aligned | `aligned` `align` `align*` |
| Cases | `cases` `rcases` |
| Fonts | `\mathbf` `\mathrm` `\mathit` `\mathbb` `\mathcal` `\mathsf` `\mathtt` `\text` |
| Accents | `\hat` `\tilde` `\bar` `\vec` `\dot` `\ddot` `\acute` `\grave` `\check` `\breve` |
| Over/under | `\overrightarrow` `\overleftarrow` `\overline` `\overbrace` `\underbrace` `\overset` `\underset` |
| Spacing | `\,` `\:` `\;` `\quad` `\qquad` `\!` |
| Greek | all lowercase + uppercase variants (α–ω, Γ–Ω) |
| Operators | `\times` `\cdot` `\pm` `\mp` `\le` `\ge` `\ne` `\approx` `\equiv` `\in` `\subset` `\to` `\Rightarrow` `\sum` `\prod` `\int` `\oint` `\lim` … |
| Functions | `\sin` `\cos` `\tan` `\log` `\ln` `\exp` `\max` `\min` `\det` `\gcd` … |

---

## Repository layout

```
.
├── README.md                 ← this file
├── asmalllatexviewer.html          ← the tool (open in any browser)
└── formulas/                 ← exported formula images
    ├── 01-u-formula.png
    ├── 02-v-squared.png
    ├── …
    └── 20-boxed-cosine.png
```

---

## Regenerating formula images

After editing the HTML (e.g. adding new sample formulas), re-export the images:

1. Open `asmalllatexviewer.html` in Chrome / Edge / Firefox.
2. Click **Load Sample**.
3. For each `$$...$$` block:
   - Click **PNG** (top-right button).
   - Preview appears below the formula.
   - **Right-click the preview image → Save image as…**
   - Save as `formulas/NN-name.png` matching the table above.
4. Commit the updated images.

> **Tip**: if you only change a couple of formulas, you only need to re-export those.

---

## License

MIT — do whatever you want.

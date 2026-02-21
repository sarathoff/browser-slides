# browser-slides — Style Presets Library v1.0

> **14 aesthetic themes across 3 categories.**
> Each preset is a complete design system: colors, typography, animation, and signature CSS effects.
> Reference this file when generating previews (Phase 2) and building presentations (Phase 3).

---

## How to Read This File

Each preset contains:
- **Feeling** — The emotional register and use case
- **Font Pairing** — Display (headings) and Body fonts
- **Google Fonts URL** — Drop directly into the HTML `<head>`
- **`:root` block** — All CSS custom properties for the preset
- **Signature CSS** — Special effects unique to this style (CRT scanlines, grain, etc.)
- **Animation** — The entrance animation signature (`--anim-from` + `--anim-ease`)

---

# DARK PRESETS

---

## 1. Abyss

> **Feeling:** Deep, contemplative. The kind of presentation you'd give in a dimly lit room where every word carries weight. Light blue accents feel like light through water.

**Category:** Dark
**Best for:** Design talks, research presentations, product deep-dives, poetry.

**Font Pairing:**
- Display: `DM Serif Display`
- Body: `DM Sans`

**Google Fonts URL:**
```
https://fonts.googleapis.com/css2?family=DM+Serif+Display:ital@0;1&family=DM+Sans:opsz,wght@9..40,300;400;500&display=swap
```

**`:root` block:**
```css
:root {
  /* Colors */
  --bg:       #080C10;
  --fg:       #DDE4EE;
  --accent:   #5BC4F5;
  --surface:  #0E1520;
  --border:   rgba(91, 196, 245, 0.15);
  --bg-gradient: radial-gradient(ellipse at 30% 20%, #0E1E33 0%, #080C10 60%);

  /* Typography */
  --font-display:     'DM Serif Display', Georgia, serif;
  --font-body:        'DM Sans', system-ui, sans-serif;
  --weight-display:   400;
  --tracking-display: 0em;

  /* Animation */
  --anim-from: translateY(28px);
  --anim-ease: cubic-bezier(0.16, 1, 0.3, 1);
}
```

**Signature CSS:**
```css
/* Subtle radial glow on title slides */
.slide::before {
  content: '';
  position: absolute;
  inset: 0;
  background: var(--bg-gradient);
  z-index: 0;
}
.slide > * { position: relative; z-index: 1; }

/* Accent line decoration */
.t-headline::after {
  content: '';
  display: block;
  width: clamp(32px, 4vw, 48px);
  height: 1px;
  background: var(--accent);
  margin-top: 1.2rem;
  opacity: 0.6;
}
```

**Preview thumbnail color:** `#080C10`

---

## 2. Obsidian

> **Feeling:** Polished luxury. Gold on near-black. The presentation equivalent of a Rolls-Royce interior. Authoritative, unhurried, premium.

**Category:** Dark
**Best for:** Investor decks, luxury brand pitches, annual reports, executive briefings.

**Font Pairing:**
- Display: `Playfair Display`
- Body: `Inter`

**Google Fonts URL:**
```
https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,700;1,400&family=Inter:wght@300;400;500&display=swap
```

**`:root` block:**
```css
:root {
  /* Colors */
  --bg:       #111111;
  --fg:       #F5F0E8;
  --accent:   #C9A84C;
  --surface:  #1C1C1C;
  --border:   rgba(201, 168, 76, 0.2);
  --bg-gradient: linear-gradient(160deg, #1A1A1A 0%, #111111 100%);

  /* Typography */
  --font-display:     'Playfair Display', Georgia, 'Times New Roman', serif;
  --font-body:        'Inter', system-ui, -apple-system, sans-serif;
  --weight-display:   700;
  --tracking-display: -0.01em;

  /* Animation */
  --anim-from: translateY(0px);
  --anim-ease: cubic-bezier(0.4, 0, 0.2, 1);
}
```

*(Note: Obsidian uses a pure opacity fade — no Y translation. The entrance is measured, not energetic.)*

**Signature CSS:**
```css
/* Thin gold rule above accent text */
.t-accent {
  color: var(--accent);
  position: relative;
}

/* Gold corner ornament on title slide */
.slide-title::before,
.slide-title::after {
  content: '';
  position: absolute;
  width: 40px;
  height: 40px;
  border-color: var(--accent);
  border-style: solid;
  opacity: 0.3;
}
.slide-title::before { top: 2rem; left: 2rem; border-width: 1px 0 0 1px; }
.slide-title::after  { bottom: 2rem; right: 2rem; border-width: 0 1px 1px 0; }
```

**Preview thumbnail color:** `#111111`

---

## 3. Midnight Blueprint

> **Feeling:** Technical mastery. Like an architect's blueprint or engineering diagram brought to life. Dense information made precise and beautiful.

**Category:** Dark
**Best for:** Engineering talks, architecture presentations, data-heavy decks, developer conference keynotes.

**Font Pairing:**
- Display: `Space Grotesk`
- Body: `Space Mono`

**Google Fonts URL:**
```
https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@400;500;700&family=Space+Mono:ital,wght@0,400;0,700;1,400&display=swap
```

**`:root` block:**
```css
:root {
  /* Colors */
  --bg:       #040D1A;
  --fg:       #A8D4E8;
  --accent:   #00E5FF;
  --surface:  #071829;
  --border:   rgba(0, 229, 255, 0.12);
  --bg-gradient: linear-gradient(180deg, #040D1A 0%, #061224 100%);

  /* Typography */
  --font-display:     'Space Grotesk', 'Courier New', monospace;
  --font-body:        'Space Mono', 'Courier New', monospace;
  --weight-display:   700;
  --tracking-display: -0.02em;

  /* Animation */
  --anim-from: translateX(-20px);
  --anim-ease: cubic-bezier(0.4, 0, 0.2, 1);
}
```

**Signature CSS:**
```css
/* Blueprint grid overlay */
body::before {
  content: '';
  position: fixed;
  inset: 0;
  background-image:
    linear-gradient(rgba(0, 229, 255, 0.04) 1px, transparent 1px),
    linear-gradient(90deg, rgba(0, 229, 255, 0.04) 1px, transparent 1px);
  background-size: 40px 40px;
  pointer-events: none;
  z-index: 0;
}
.slide { position: relative; z-index: 1; }

/* Monospace caption styling */
.t-caption { font-family: 'Space Mono', monospace; color: var(--accent); }

/* Technical bracket decoration */
.t-headline {
  padding-left: 1.2rem;
  border-left: 2px solid var(--accent);
}
```

**Preview thumbnail color:** `#040D1A`

---

## 4. Void Editorial

> **Feeling:** Typographic confrontation. Pure black, pure white, pure red. Editorial and uncompromising. For presentations that don't ask for attention — they command it.

**Category:** Dark
**Best for:** Creative direction reviews, brand manifestos, opinion pieces, cultural criticism.

**Font Pairing:**
- Display: `Bebas Neue`
- Body: `Inter`

**Google Fonts URL:**
```
https://fonts.googleapis.com/css2?family=Bebas+Neue&family=Inter:wght@300;400;500&display=swap
```

**`:root` block:**
```css
:root {
  /* Colors */
  --bg:       #000000;
  --fg:       #FFFFFF;
  --accent:   #FF3B30;
  --surface:  #111111;
  --border:   rgba(255, 255, 255, 0.08);
  --bg-gradient: #000000;

  /* Typography */
  --font-display:     'Bebas Neue', Impact, 'Arial Narrow', sans-serif;
  --font-body:        'Inter', system-ui, -apple-system, sans-serif;
  --weight-display:   400;
  --tracking-display: 0.02em;

  /* Animation */
  --anim-from: scale(0.96);
  --anim-ease: cubic-bezier(0.34, 1.56, 0.64, 1);
}
```

**Signature CSS:**
```css
/* Oversized display text — Bebas is condensed, let it breathe wide */
.t-display {
  font-size: clamp(5rem, 14vw, 16rem);
  line-height: 0.9;
  text-transform: uppercase;
}

/* Red accent = sharp rule, not subtle */
.t-accent { color: var(--accent); font-weight: 400; }

/* Bold horizontal separator */
.slide-rule {
  width: 100%;
  height: 1px;
  background: var(--fg);
  opacity: 0.15;
  margin: 1.5rem 0;
}
```

**Preview thumbnail color:** `#000000`

---

# LIGHT PRESETS

---

## 5. Ivory Edit

> **Feeling:** The quiet confidence of a well-edited long-form essay. Off-white, literary, respectable. This is what intelligence looks like before it starts performing.

**Category:** Light
**Best for:** Academic talks, essay-style decks, thought leadership, journalism.

**Font Pairing:**
- Display: `Libre Baskerville`
- Body: `Lato`

**Google Fonts URL:**
```
https://fonts.googleapis.com/css2?family=Libre+Baskerville:ital,wght@0,400;0,700;1,400&family=Lato:wght@300;400;700&display=swap
```

**`:root` block:**
```css
:root {
  /* Colors */
  --bg:       #F9F7F2;
  --fg:       #1A1A18;
  --accent:   #C85A1E;
  --surface:  #F0EDE4;
  --border:   rgba(26, 26, 24, 0.12);
  --bg-gradient: #F9F7F2;

  /* Typography */
  --font-display:     'Libre Baskerville', Georgia, 'Times New Roman', serif;
  --font-body:        'Lato', system-ui, sans-serif;
  --weight-display:   700;
  --tracking-display: -0.01em;

  /* Animation */
  --anim-from: translateY(20px);
  --anim-ease: cubic-bezier(0.25, 0.46, 0.45, 0.94);
}
```

**Signature CSS:**
```css
/* Thin bottom border on captions for editorial feel */
.t-caption {
  color: var(--accent);
  border-bottom: 1px solid var(--accent);
  display: inline-block;
  padding-bottom: 0.25rem;
}

/* Italic headline variant */
.t-headline-italic {
  font-style: italic;
  font-weight: 400;
}
```

**Preview thumbnail color:** `#F9F7F2`

---

## 6. Warm Paper

> **Feeling:** A letter written with intention. Earthy, sepia-toned, bookish. Academic rigour with human warmth. The aesthetic of a well-loved library.

**Category:** Light
**Best for:** Education, history, literature, environmental topics, storytelling.

**Font Pairing:**
- Display: `Cormorant Garamond`
- Body: `Source Serif 4`

**Google Fonts URL:**
```
https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,400;0,600;0,700;1,400;1,600&family=Source+Serif+4:ital,opsz,wght@0,8..60,300;0,8..60,400;1,8..60,300&display=swap
```

**`:root` block:**
```css
:root {
  /* Colors */
  --bg:       #F5EDD8;
  --fg:       #2C2416;
  --accent:   #8B5E3C;
  --surface:  #EDE3C4;
  --border:   rgba(44, 36, 22, 0.15);
  --bg-gradient: radial-gradient(ellipse at center, #F8F0E0 0%, #F0E4C8 100%);

  /* Typography */
  --font-display:     'Cormorant Garamond', Georgia, serif;
  --font-body:        'Source Serif 4', Georgia, serif;
  --weight-display:   600;
  --tracking-display: 0em;

  /* Animation */
  --anim-from: translateY(0px);
  --anim-ease: cubic-bezier(0.4, 0, 0.2, 1);
}
```

*(Warm Paper uses a slow opacity fade — 0.9s duration — override the default .reveal transition.)*

**Signature CSS:**
```css
/* Slower, more considered entrance */
.reveal {
  transition:
    opacity 0.9s cubic-bezier(0.4, 0, 0.2, 1),
    transform 0.9s cubic-bezier(0.4, 0, 0.2, 1);
}

/* Serif pull quotes with large opening mark */
blockquote .t-headline::before {
  content: '\201C';
  font-size: 5em;
  line-height: 0;
  vertical-align: -0.4em;
  color: var(--accent);
  opacity: 0.3;
  margin-right: 0.05em;
}
```

**Preview thumbnail color:** `#F5EDD8`

---

## 7. Arctic

> **Feeling:** Clinical precision. Bright, fast, ruthlessly minimal. White space as a design element. For products and technologies that are too good to need decoration.

**Category:** Light
**Best for:** Product launches, SaaS demos, startup pitches, UX reviews, health tech.

**Font Pairing:**
- Display: `Plus Jakarta Sans`
- Body: `Plus Jakarta Sans`

**Google Fonts URL:**
```
https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:ital,wght@0,300;0,400;0,500;0,700;0,800;1,300&display=swap
```

**`:root` block:**
```css
:root {
  /* Colors */
  --bg:       #FFFFFF;
  --fg:       #0A0A0A;
  --accent:   #0066FF;
  --surface:  #F5F7FA;
  --border:   rgba(10, 10, 10, 0.08);
  --bg-gradient: #FFFFFF;

  /* Typography */
  --font-display:     'Plus Jakarta Sans', system-ui, -apple-system, sans-serif;
  --font-body:        'Plus Jakarta Sans', system-ui, -apple-system, sans-serif;
  --weight-display:   800;
  --tracking-display: -0.04em;

  /* Animation — fast and sharp */
  --anim-from: translateY(16px);
  --anim-ease: cubic-bezier(0.16, 1, 0.3, 1);
}
```

**Signature CSS:**
```css
/* Faster entrance for Arctic — 0.4s instead of 0.7s */
.reveal {
  transition:
    opacity 0.4s var(--anim-ease),
    transform 0.4s var(--anim-ease);
}

/* Blue pill tags for categories/labels */
.tag {
  display: inline-block;
  padding: 0.2em 0.75em;
  background: var(--accent);
  color: #fff;
  border-radius: 999px;
  font-size: clamp(0.65rem, 1vw, 0.8rem);
  font-weight: 600;
  letter-spacing: 0.05em;
  text-transform: uppercase;
}

/* Accent line */
.accent-line {
  width: clamp(32px, 4vw, 48px);
  height: 3px;
  background: var(--accent);
  border-radius: 2px;
  margin: 1rem 0;
}
```

**Preview thumbnail color:** `#FFFFFF`

---

# SPECIALTY PRESETS

---

## 8. Swiss Modern

> **Feeling:** The International Typographic Style. Grid-based, rule-governed, timeless. Red, black, and white only. Typography as the sole decoration. The Helvetica of presentations.

**Category:** Specialty
**Best for:** Design history, typography talks, corporate identity, modernist aesthetics, architecture.

**Font Pairing:**
- Display: `Barlow Condensed`
- Body: `Barlow`

**Google Fonts URL:**
```
https://fonts.googleapis.com/css2?family=Barlow+Condensed:ital,wght@0,400;0,600;0,700;0,900;1,400&family=Barlow:wght@300;400;500&display=swap
```

**`:root` block:**
```css
:root {
  /* Colors — red, black, white. Nothing else. */
  --bg:       #EFEFEF;
  --fg:       #1A1A1A;
  --accent:   #E40012;
  --surface:  #FFFFFF;
  --border:   rgba(26, 26, 26, 0.2);
  --bg-gradient: #EFEFEF;

  /* Typography */
  --font-display:     'Barlow Condensed', 'Arial Narrow', Helvetica, sans-serif;
  --font-body:        'Barlow', Helvetica, Arial, sans-serif;
  --weight-display:   900;
  --tracking-display: 0em;

  /* Animation */
  --anim-from: translateX(-24px);
  --anim-ease: cubic-bezier(0.4, 0, 0.2, 1);
}
```

**Signature CSS:**
```css
/* Swiss grid: red rule across top of every slide */
.slide::before {
  content: '';
  position: absolute;
  top: 0; left: 0; right: 0;
  height: 4px;
  background: var(--accent);
}

/* Condensed uppercase display */
.t-display {
  text-transform: uppercase;
  font-size: clamp(4rem, 12vw, 14rem);
  line-height: 0.88;
}

/* Bold rule between header and content */
.swiss-rule {
  width: 100%;
  height: 1px;
  background: var(--fg);
  margin: 1.5rem 0;
}

/* Red block number labels */
.slide-number {
  display: inline-block;
  background: var(--accent);
  color: white;
  font-family: var(--font-display);
  font-weight: 900;
  font-size: clamp(0.75rem, 1.2vw, 1rem);
  padding: 0.2em 0.5em;
  letter-spacing: 0.05em;
}
```

**Preview thumbnail color:** `#EFEFEF`

---

## 9. Terminal Green

> **Feeling:** 1980s hacker aesthetic meets precision. Monochrome green on near-black. CRT scanlines. Every character feels intentional. For developers presenting to developers.

**Category:** Specialty
**Best for:** Developer talks, CLI tool launches, security research, retro-computing tributes, open source project presentations.

**Font Pairing:**
- Display: `Share Tech Mono`
- Body: `Share Tech Mono`

**Google Fonts URL:**
```
https://fonts.googleapis.com/css2?family=Share+Tech+Mono&display=swap
```

**`:root` block:**
```css
:root {
  /* Colors */
  --bg:       #0D1117;
  --fg:       #39D353;
  --accent:   #57FF6E;
  --surface:  #161B22;
  --border:   rgba(57, 211, 83, 0.2);
  --bg-gradient: #0D1117;

  /* Typography */
  --font-display:     'Share Tech Mono', 'Courier New', Courier, monospace;
  --font-body:        'Share Tech Mono', 'Courier New', Courier, monospace;
  --weight-display:   400;
  --tracking-display: 0.04em;

  /* Animation — no movement, print-like opacity only */
  --anim-from: translateY(0px);
  --anim-ease: steps(8, end);
}
```

**Signature CSS:**
```css
/* CRT scanline overlay */
body::after {
  content: '';
  position: fixed;
  inset: 0;
  background: repeating-linear-gradient(
    0deg,
    transparent,
    transparent 2px,
    rgba(0, 0, 0, 0.15) 2px,
    rgba(0, 0, 0, 0.15) 4px
  );
  pointer-events: none;
  z-index: 9999;
}

/* Faster stepped animation to simulate terminal printing */
.reveal {
  transition: opacity 0.5s steps(8, end);
}

/* Blinking cursor effect on titles */
.t-display::after {
  content: '_';
  animation: blink 1s step-end infinite;
}
@keyframes blink {
  0%, 100% { opacity: 1; }
  50%       { opacity: 0; }
}

/* Dim all text slightly, let accent be the bright element */
.t-body    { color: rgba(57, 211, 83, 0.8); }
.t-caption { color: rgba(57, 211, 83, 0.5); letter-spacing: 0.15em; }

/* No uppercase transforms — terminal text is lowercase */
.t-caption { text-transform: none; }

/* Green border on surfaces */
.slide-box {
  border: 1px solid var(--border);
  padding: clamp(1rem, 2.5vw, 2rem);
}

/* Prompt character prefix */
.prompt::before {
  content: '> ';
  color: var(--accent);
  opacity: 0.6;
}
```

**Preview thumbnail color:** `#0D1117`

---

## 10. Notebook Tabs

> **Feeling:** Handcrafted warmth. The best-organized notebook you've ever seen. Ruled lines, tabbed sections, pen-blue accents. Approachable, human, and oddly satisfying.

**Category:** Specialty
**Best for:** Educational content, workshop slides, learning material, personal projects, community talks.

**Font Pairing:**
- Display: `Patrick Hand`
- Body: `Kalam`

**Google Fonts URL:**
```
https://fonts.googleapis.com/css2?family=Patrick+Hand&family=Kalam:wght@300;400;700&display=swap
```

**`:root` block:**
```css
:root {
  /* Colors */
  --bg:       #FAFAF0;
  --fg:       #2D2D2D;
  --accent:   #4A90D9;
  --surface:  #F0F0E0;
  --border:   rgba(45, 45, 45, 0.15);
  --bg-gradient: #FAFAF0;
  --line-color: rgba(74, 144, 217, 0.18);
  --margin-color: rgba(255, 100, 100, 0.25);

  /* Typography */
  --font-display:     'Patrick Hand', 'Comic Sans MS', cursive;
  --font-body:        'Kalam', 'Comic Sans MS', cursive;
  --weight-display:   400;
  --tracking-display: 0.01em;

  /* Animation — slight bounce, warm and bouncy */
  --anim-from: translateY(20px);
  --anim-ease: cubic-bezier(0.34, 1.56, 0.64, 1);
}
```

**Signature CSS:**
```css
/* Ruled paper background */
.slide {
  background-image:
    /* Margin line (red, left side) */
    linear-gradient(90deg, transparent 72px, var(--margin-color) 72px, var(--margin-color) 74px, transparent 74px),
    /* Ruled lines */
    repeating-linear-gradient(
      transparent,
      transparent 39px,
      var(--line-color) 39px,
      var(--line-color) 40px
    );
}

/* Offset content to the right of the margin */
.slide > * { padding-left: clamp(0px, 5vw, 40px); }

/* Underline headings like a student would */
.t-headline {
  border-bottom: 2px solid var(--accent);
  padding-bottom: 0.3rem;
  display: inline-block;
}

/* Bulleted list with hand-drawn circle markers */
.t-body li::before {
  content: '○';
  color: var(--accent);
  margin-right: 0.5em;
}
```

**Preview thumbnail color:** `#FAFAF0`

---

## 11. Bauhaus Bold

> **Feeling:** The Bauhaus school: form follows function, primary colors as pure signal, geometric precision, radical simplicity. A visual manifesto in every slide.

**Category:** Specialty
**Best for:** Design education, art history, radical ideas, creative studio introductions, bold product statements.

**Font Pairing:**
- Display: `Anton`
- Body: `Barlow`

**Google Fonts URL:**
```
https://fonts.googleapis.com/css2?family=Anton&family=Barlow:ital,wght@0,300;0,400;0,500;1,300&display=swap
```

**`:root` block:**
```css
:root {
  /* Colors — Bauhaus primaries only */
  --bg:       #FAFAFA;
  --fg:       #0A0A0A;
  --accent:   #E30613;    /* Red */
  --accent-2: #F5C500;    /* Yellow */
  --accent-3: #0059B3;    /* Blue */
  --surface:  #F0F0F0;
  --border:   rgba(10, 10, 10, 0.15);
  --bg-gradient: #FAFAFA;

  /* Typography */
  --font-display:     'Anton', Impact, 'Arial Narrow', sans-serif;
  --font-body:        'Barlow', Helvetica, Arial, sans-serif;
  --weight-display:   400;
  --tracking-display: 0.02em;

  /* Animation */
  --anim-from: translateX(-32px);
  --anim-ease: cubic-bezier(0.4, 0, 0.2, 1);
}
```

**Signature CSS:**
```css
/* Thick black border as a design element */
.slide {
  border: 4px solid var(--fg);
}

/* Bold uppercase display */
.t-display {
  text-transform: uppercase;
  font-size: clamp(4.5rem, 12vw, 14rem);
  line-height: 0.9;
}

/* Primary color blocks */
.block-red    { background: var(--accent);   color: white; padding: 0.3em 0.6em; display: inline-block; }
.block-yellow { background: var(--accent-2); color: black; padding: 0.3em 0.6em; display: inline-block; }
.block-blue   { background: var(--accent-3); color: white; padding: 0.3em 0.6em; display: inline-block; }

/* Geometric circle decoration */
.bauhaus-circle {
  width: clamp(80px, 12vw, 160px);
  height: clamp(80px, 12vw, 160px);
  border-radius: 50%;
  background: var(--accent-3);
}

/* Heavy rule separator */
.bauhaus-rule {
  height: 4px;
  background: var(--fg);
  width: 100%;
  margin: 1.5rem 0;
}
```

**Preview thumbnail color:** `#FAFAFA`

---

## 12. Neon City

> **Feeling:** Tokyo at 3am. Electric, dangerous, alive. Neon pink and cyan on near-black. For anything that needs to feel like the future has already arrived and it's better than advertised.

**Category:** Specialty
**Best for:** Cybersecurity talks, gaming, web3, music, nightlife, electric vehicle brands, anything that should feel high-energy.

**Font Pairing:**
- Display: `Exo 2`
- Body: `Rajdhani`

**Google Fonts URL:**
```
https://fonts.googleapis.com/css2?family=Exo+2:ital,wght@0,400;0,600;0,800;1,400&family=Rajdhani:wght@400;500;600&display=swap
```

**`:root` block:**
```css
:root {
  /* Colors */
  --bg:       #07070F;
  --fg:       #E8E8F4;
  --accent:   #FF2D9B;    /* Neon pink */
  --accent-2: #00FFD1;    /* Cyan */
  --surface:  #0E0E1C;
  --border:   rgba(255, 45, 155, 0.2);
  --bg-gradient: radial-gradient(ellipse at 70% 30%, rgba(255, 45, 155, 0.08) 0%, #07070F 50%);

  /* Typography */
  --font-display:     'Exo 2', 'Segoe UI', system-ui, sans-serif;
  --font-body:        'Rajdhani', system-ui, sans-serif;
  --weight-display:   800;
  --tracking-display: -0.02em;

  /* Animation */
  --anim-from: translateY(20px);
  --anim-ease: cubic-bezier(0.16, 1, 0.3, 1);
}
```

**Signature CSS:**
```css
/* Neon glow on accent-colored elements */
.t-accent {
  color: var(--accent);
  text-shadow:
    0 0 8px var(--accent),
    0 0 20px rgba(255, 45, 155, 0.4);
}

/* Cyan secondary accent */
.t-accent-2 {
  color: var(--accent-2);
  text-shadow:
    0 0 8px var(--accent-2),
    0 0 20px rgba(0, 255, 209, 0.4);
}

/* Glowing border box */
.neon-box {
  border: 1px solid var(--accent);
  box-shadow:
    0 0 8px rgba(255, 45, 155, 0.3),
    inset 0 0 8px rgba(255, 45, 155, 0.05);
  padding: clamp(1rem, 2.5vw, 2rem);
}

/* Background gradient per slide */
.slide {
  background: var(--bg-gradient);
}

/* Body text — slightly larger and looser in Rajdhani */
.t-body {
  font-size: clamp(1.1rem, 2vw, 1.5rem);
  font-weight: 500;
  letter-spacing: 0.02em;
}
```

**Preview thumbnail color:** `#07070F`

---

## 13. Earth & Grain

> **Feeling:** Honest, grounded, unhurried. Ochre and terracotta, sage green accents. Organic materials brought to the screen. For projects that care about the world.

**Category:** Specialty
**Best for:** Sustainability, wellness, food & beverage, outdoor brands, non-profit impact reports, environmental science.

**Font Pairing:**
- Display: `Fraunces`
- Body: `Lato`

**Google Fonts URL:**
```
https://fonts.googleapis.com/css2?family=Fraunces:ital,opsz,wght@0,9..144,300;0,9..144,600;1,9..144,300;1,9..144,600&family=Lato:ital,wght@0,300;0,400;1,300&display=swap
```

**`:root` block:**
```css
:root {
  /* Colors */
  --bg:       #F0EAD6;
  --fg:       #2C1810;
  --accent:   #7D5A3C;    /* Terracotta-brown */
  --accent-2: #7A9E6E;    /* Sage green */
  --surface:  #E8DFCA;
  --border:   rgba(44, 24, 16, 0.15);
  --bg-gradient: radial-gradient(ellipse at center, #F5F0E0 0%, #EDE4CC 100%);

  /* Typography */
  --font-display:     'Fraunces', Georgia, 'Times New Roman', serif;
  --font-body:        'Lato', system-ui, sans-serif;
  --weight-display:   600;
  --tracking-display: -0.01em;

  /* Animation — slow and organic */
  --anim-from: translateY(24px);
  --anim-ease: cubic-bezier(0.25, 0.46, 0.45, 0.94);
}
```

**Signature CSS:**
```css
/* Slow, organic entrance */
.reveal {
  transition:
    opacity 0.9s var(--anim-ease),
    transform 0.9s var(--anim-ease);
}

/* Sage green accent variant */
.t-accent-2 { color: var(--accent-2); }

/* Organic circle element */
.earth-circle {
  width: clamp(150px, 25vw, 300px);
  height: clamp(150px, 25vw, 300px);
  border-radius: 50%;
  background: var(--accent-2);
  opacity: 0.2;
}

/* Fraunces italic for quotes */
.t-headline-italic {
  font-style: italic;
  font-weight: 300;
  font-size: clamp(2rem, 5vw, 5rem);
}
```

**Preview thumbnail color:** `#F0EAD6`

---

## 14. Risograph Print

> **Feeling:** Indie zine culture. Two-color Risograph print simulation with grain and warmth. Imperfect on purpose. For creative studios, cultural projects, art shows, and anything that should feel handmade at scale.

**Category:** Specialty
**Best for:** Creative studio profiles, art exhibitions, music releases, cultural events, independent publishing.

**Font Pairing:**
- Display: `BioRhyme`
- Body: `Karla`

**Google Fonts URL:**
```
https://fonts.googleapis.com/css2?family=BioRhyme:wght@300;400;700;800&family=Karla:ital,wght@0,300;0,400;0,500;1,300&display=swap
```

**`:root` block:**
```css
:root {
  /* Colors — two-ink Risograph palette */
  --bg:       #F5F0E8;
  --fg:       #1A1A1A;
  --accent:   #E8434B;    /* Red ink */
  --accent-2: #2D5A8E;    /* Indigo ink */
  --surface:  #EDE8DC;
  --border:   rgba(26, 26, 26, 0.15);
  --bg-gradient: #F5F0E8;

  /* Typography */
  --font-display:     'BioRhyme', Georgia, serif;
  --font-body:        'Karla', system-ui, sans-serif;
  --weight-display:   700;
  --tracking-display: -0.02em;

  /* Animation — flat, print-like */
  --anim-from: translateY(0px);
  --anim-ease: cubic-bezier(0.4, 0, 0.2, 1);
}
```

**Signature CSS:**
```css
/* Film grain texture via SVG filter */
body::before {
  content: '';
  position: fixed;
  inset: 0;
  background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 512 512' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noise'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.65' numOctaves='3' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noise)' opacity='0.04'/%3E%3C/svg%3E");
  opacity: 0.35;
  pointer-events: none;
  z-index: 9998;
}

/* Pure opacity fade, no movement */
.reveal {
  transition: opacity 0.6s cubic-bezier(0.4, 0, 0.2, 1);
}

/* Indigo ink accent */
.t-accent-2 { color: var(--accent-2); }

/* Duotone-inspired image treatment */
.riso-image {
  mix-blend-mode: multiply;
  filter: grayscale(1) contrast(1.2);
}

/* Overprint effect: stacked colored elements */
.overprint-box {
  position: relative;
}
.overprint-box::before {
  content: '';
  position: absolute;
  inset: 4px 0 -4px 4px;
  background: var(--accent-2);
  opacity: 0.3;
  z-index: -1;
}
```

**Preview thumbnail color:** `#F5F0E8`

---

## Quick Reference Table

| # | Name | Category | BG | Accent | Display Font | Feeling |
|---|---|---|---|---|---|---|
| 1 | Abyss | Dark | `#080C10` | `#5BC4F5` | DM Serif Display | Deep, contemplative |
| 2 | Obsidian | Dark | `#111111` | `#C9A84C` | Playfair Display | Luxury, authority |
| 3 | Midnight Blueprint | Dark | `#040D1A` | `#00E5FF` | Space Grotesk | Technical precision |
| 4 | Void Editorial | Dark | `#000000` | `#FF3B30` | Bebas Neue | Confrontational, editorial |
| 5 | Ivory Edit | Light | `#F9F7F2` | `#C85A1E` | Libre Baskerville | Literary, respectable |
| 6 | Warm Paper | Light | `#F5EDD8` | `#8B5E3C` | Cormorant Garamond | Earthy, bookish |
| 7 | Arctic | Light | `#FFFFFF` | `#0066FF` | Plus Jakarta Sans | Clinical, minimal |
| 8 | Swiss Modern | Specialty | `#EFEFEF` | `#E40012` | Barlow Condensed | Grid-based, timeless |
| 9 | Terminal Green | Specialty | `#0D1117` | `#57FF6E` | Share Tech Mono | Hacker, retro-CRT |
| 10 | Notebook Tabs | Specialty | `#FAFAF0` | `#4A90D9` | Patrick Hand | Handcrafted, warm |
| 11 | Bauhaus Bold | Specialty | `#FAFAFA` | `#E30613` | Anton | Primary colors, geometric |
| 12 | Neon City | Specialty | `#07070F` | `#FF2D9B` | Exo 2 | Electric, cyberpunk |
| 13 | Earth & Grain | Specialty | `#F0EAD6` | `#7D5A3C` | Fraunces | Organic, grounded |
| 14 | Risograph Print | Specialty | `#F5F0E8` | `#E8434B` | BioRhyme | Indie zine, handmade |

---

## Preset Selection Guide

When choosing 3 presets to show in Phase 2 (Visual Exploration), use this heuristic:

| User Tone Signal | Strong Candidates |
|---|---|
| "premium / luxury / investor" | Obsidian, Arctic, Ivory Edit |
| "bold / powerful / confrontational" | Void Editorial, Bauhaus Bold, Swiss Modern |
| "technical / developer / engineering" | Terminal Green, Midnight Blueprint, Arctic |
| "warm / human / educational" | Warm Paper, Notebook Tabs, Earth & Grain |
| "creative / artistic / indie" | Risograph Print, Neon City, Bauhaus Bold |
| "minimal / clean / product" | Arctic, Obsidian, Swiss Modern |
| "dark / dramatic / cinematic" | Abyss, Neon City, Void Editorial |
| "sustainability / nature / wellness" | Earth & Grain, Warm Paper, Ivory Edit |

Always include at least one dark and one light option in your 3 selections, unless the user has explicitly indicated a strong preference.

---

*browser-slides Style Presets v1.0 — 14 themes across 3 categories*

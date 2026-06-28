---
name: FinSight AI
description: Agentic Multi-Document RAG Q&A for UAE-listed companies
colors:
  primary-gold: "#b8860b"
  primary-gold-bright: "#d4a017"
  neutral-bg: "#f8f9fb"
  neutral-panel: "#eef1f5"
  neutral-card: "#ffffff"
  neutral-border: "#dde1e7"
  neutral-text: "#1a1f2e"
  neutral-muted: "#6b7280"
  header-navy: "#0d1b2a"
  header-parchment: "#f0e6d3"
  semantic-warn: "#d97706"
  semantic-rag: "#fefce8"
  code-surface: "#f4f5f7"
typography:
  body:
    fontFamily: "-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif"
    fontSize: "13px"
    fontWeight: 400
    lineHeight: 1.6
  label:
    fontFamily: "-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif"
    fontSize: "11px"
    fontWeight: 400
    letterSpacing: "0.06em"
    textTransform: "uppercase"
  mono:
    fontFamily: "ui-monospace, SFMono-Regular, 'SF Mono', Menlo, Consolas, monospace"
    fontSize: "11px"
    fontWeight: 400
rounded:
  sm: "3px"
  md: "4px"
  lg: "6px"
  xl: "8px"
  2xl: "12px"
spacing:
  xs: "4px"
  sm: "8px"
  md: "12px"
  lg: "16px"
  xl: "20px"
  2xl: "24px"
components:
  button-primary:
    backgroundColor: "{colors.primary-gold}"
    textColor: "#0d1b2a"
    rounded: "{rounded.xl}"
    padding: "10px 20px"
  button-primary-disabled:
    backgroundColor: "{colors.primary-gold}"
    textColor: "#0d1b2a"
    rounded: "{rounded.xl}"
    padding: "10px 20px"
  button-ghost:
    backgroundColor: "transparent"
    textColor: "{colors.header-parchment}"
    rounded: "{rounded.md}"
    padding: "5px 10px"
  input-field:
    backgroundColor: "{colors.neutral-card}"
    textColor: "{colors.neutral-text}"
    rounded: "{rounded.md}"
    padding: "4px 6px"
  chat-message-bot:
    backgroundColor: "{colors.neutral-card}"
    textColor: "{colors.neutral-text}"
    rounded: "{rounded.xl}"
    padding: "12px 16px"
  chat-message-user:
    backgroundColor: "#e8edf5"
    textColor: "{colors.neutral-text}"
    rounded: "{rounded.xl}"
    padding: "12px 16px"
---

# Design System: FinSight AI

## 1. Overview

**Creative North Star: "The Sovereign Desk"**

A partner's desk at a sovereign wealth fund. Understated power, no decoration. Gold is used like a signet ring — sparingly, deliberately, never more than once on any given surface. Navy anchors the frame; cool grays recede so the content — financial analysis with cited evidence — commands full attention.

The system is warm institutional, not cold corporate. Parchment-toned header text, amber warning indicators, and gold citations bring warmth without sacrificing precision. Every pixel has a job. Every number has a source. The interface disappears so the analysis speaks.

This system explicitly rejects generic SaaS templates (gradient heroes, 3-card grids, purple/blue defaults), Bloomberg-terminal overload (data-dense to intimidation), and AI slop (glassmorphism, gradient text, side-stripe borders, tiny uppercase tracked eyebrows, numbered section markers).

**Key Characteristics:**
- Gold accent at ≤5% surface coverage — rarity is the point
- Navy header as the single anchoring dark element
- Border-based separation; no decorative shadows
- Compact, information-dense but readable at 13px body
- Dark mode is a true inversion, not a dimming

## 2. Colors: The Warm Institutional Palette

Gold and navy as equal partners against a cool-gray neutral ramp. The system reads as premium financial infrastructure — trustworthy, established, but never stodgy.

### Primary
- **Sovereign Gold** (#b8860b): The single accent. Used on the Send button, bot message left-border, citation links, and the header bottom-border. Appears on ≤5% of any screen. Its rarity is the point.
- **Bright Gold** (#d4a017): The hover/active variant. Used on the status dot when connected, indexed-document metadata, and the header brand mark. Never used at rest on large surfaces.

### Neutral
- **Ledger Navy** (#0d1b2a): Header background only. The darkest element in either theme. Anchors the frame without competing with content.
- **Parchment** (#f0e6d3): Header text color. Warm off-white that softens the navy without sacrificing contrast. Also used in dark mode header text — the one color that crosses themes unchanged.
- **Cool Paper** (#f8f9fb): Page background (light mode). Near-white with the faintest cool undertone. Not warm-cream — that's the AI default.
- **Steel Panel** (#eef1f5): Sidebar, viewer wrap, API bar, chat input row. The secondary surface. Distinct from the page background by a half-step down in lightness.
- **White Card** (#ffffff): Chat messages, inputs, modals. The highest-elevation surface. Crisp against the steel panel.
- **Quiet Border** (#dde1e7): All dividers, input strokes, card boundaries. Present but never loud.
- **Deep Ink** (#1a1f2e): Body text. Near-black with a blue undertone that matches the navy header. 4.7:1 against Cool Paper.
- **Muted Steel** (#6b7280): Secondary text, labels, placeholders. 4.5:1 against Cool Paper — meets WCAG AA for body text.

### Semantic
- **Amber Warn** (#d97706): Indexing spinner, warning states. Warm enough to notice, distinct enough from gold to not confuse.
- **RAG Parchment** (#fefce8): Agent log background. A warm tint that signals "retrieval in progress" without a badge.
- **Code Slate** (#f4f5f7): Inline code and pre blocks. Slightly cooler than the panel background.

### Named Rules
**The One Accent Rule.** Sovereign Gold appears on exactly one element per surface: the Send button OR the citation link OR the left-border. Never two gold elements adjacent. The accent's power comes from isolation.

**The Parchment Constant.** Header text (#f0e6d3) is the only color that does not change between light and dark themes. It is the system's fixed point — the one warm note in an otherwise cool-to-neutral palette.

## 3. Typography

**Body Font:** System sans-serif stack (-apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif)
**Mono Font:** System mono stack (ui-monospace, SFMono-Regular, "SF Mono", Menlo, Consolas, monospace)

**Character:** A single family at multiple weights. No pairing — the system font stack is the honest default. San Francisco on Apple, Segoe UI on Windows. The personality comes from weight and size contrast, not from font choice. Mono is reserved for code, API key input, and agent logs — anywhere the user needs to trust the raw value.

### Hierarchy
- **Heading** (600 weight, 15px, 1.4 line-height): Header title and section labels. Used sparingly — only in the header bar and modal titles.
- **Body** (400 weight, 13px, 1.6 line-height): Chat messages, document names, form labels. The workhorse size. Cap line length at ~75 characters in chat messages via max-width.
- **Small UI** (400 weight, 12px, 1.5 line-height): Document list items, header action buttons, upload button. One step below body.
- **Label** (400 weight, 11px, 0.06em letter-spacing, uppercase): Panel section headers ("UPLOAD FINANCIAL PDFS"). The only uppercase text in the system.
- **Micro** (400 weight, 10px, 1.4 line-height): Document metadata, agent logs, status text. Supporting information only.

### Named Rules
**The Single Family Rule.** One font family across the entire interface. No display font, no pairing. The system font stack is the honest default — it loads instantly, reads neutrally, and never distracts from financial data.

## 4. Elevation

Flat by default. Borders and background-color shifts do all the structural work. The system has exactly one box-shadow: the PDF viewer canvas (`0 2px 16px rgba(0,0,0,.12)`), and it is functional — it separates the rendered page from the panel background so the user can see where the document begins and ends. No other element casts a shadow.

Depth is conveyed through a three-level surface hierarchy:
1. **Page background** (Cool Paper / dark bg) — the canvas
2. **Panel surfaces** (Steel Panel) — sidebar, viewer wrap, API bar, chat input row
3. **Card surfaces** (White Card) — chat messages, inputs, modals

Each step is a ~3-5% lightness shift. No shadows, no blur, no overlay. The hierarchy is visible but never calls attention to itself.

### Named Rules
**The Flat-By-Default Rule.** Surfaces are flat at rest. The one shadow in the system (PDF canvas) exists because a rendered document page needs visual separation from its surround. If you're about to add a second shadow, ask whether a border or background shift would do the job instead.

## 5. Components

### Buttons
- **Shape:** Rounded corners at 8px (xl) for primary, 4px (md) for ghost.
- **Primary (Send):** Sovereign Gold background (#b8860b), deep navy text (#0d1b2a), 700 weight. 10px vertical, 20px horizontal padding. No border. Disabled state: 50% opacity, no cursor.
- **Ghost (Header):** Transparent background, Parchment text (#f0e6d3), 1px border at 20% white opacity. Hover: 10% white background. Used for "Sample Data" and "Dark" toggle in the header.
- **Example Chips:** White Card background, Quiet Border stroke, 6px radius. Hover: border shifts to Sovereign Gold. Used for the six example questions in the empty chat state.

### Inputs
- **Style:** White Card background, Quiet Border stroke (1px), 4px radius. 4px vertical, 6px horizontal padding. 11px mono for the API key field; 13px system sans for chat input.
- **Focus:** No explicit focus ring — the border is the affordance. (This is a gap; add a 2px gold focus ring for WCAG compliance.)
- **Chat Input:** Taller variant at 48px height, 8px radius, 10px/12px padding. Resize-none textarea styled as an input.

### Chat Messages
- **User Message:** Tinted panel background (#e8edf5), 1px border, 8px radius. Right-aligned, max-width 80%. The blue tint distinguishes user from bot without introducing a new color.
- **Bot Message:** White Card background, 1px border, 3px Sovereign Gold left-border, 8px radius. Full-width. The gold left-border is the only accent on the message — it signals "analysis here" without a badge.
- **Agent Log:** RAG Parchment background (#fefce8), 1px border, 4px radius, 10px mono. A warm-tinted strip that reads as system-level, not user or bot.

### Document List Items
- **Style:** 10px/12px padding, Quiet Border bottom-divider. 12px system sans for name, 10px muted for metadata. Hover: background shifts to border color.
- **States:** Indexing (amber metadata + pulsing dot), Indexed (gold metadata), Default (muted). The delete button is a standalone #c44 red, no background.

### Modals
- **Overlay:** 50% black, fixed inset, flexbox centered. Click-outside to dismiss.
- **Card:** White Card background, 1px border, 12px radius, 24px padding. Max-width 680px, 90% width, max-height 85vh with overflow scroll. Gold headings (#b8860b) at 14px for section markers.

### PDF Viewer Panel
- **Header:** Steel Panel background, 8px/12px padding, bottom border. Document name at 11px/500 weight, nav buttons at 10px with 3px radius.
- **Canvas Area:** Steel Panel background, 16px padding, centered canvas. Canvas has a single functional shadow (0 2px 16px at 12% opacity) and 2px radius.
- **Empty State:** Centered placeholder with muted icon (25% opacity), "No PDF open" title, and instructional subtitle.

## 6. Do's and Don'ts

### Do:
- **Do** use Sovereign Gold on exactly one element per surface — the Send button, the citation link, or the bot message left-border. Never two at once.
- **Do** separate surfaces with 1px Quiet Border (#dde1e7) or a background shift. Borders are the system's primary depth tool.
- **Do** keep body text at 13px/1.6 — the workhorse size that balances density and readability for financial content.
- **Do** use the system font stack. It loads instantly, reads neutrally, and never distracts from the numbers.
- **Do** cite every claim with `[Document Name p.X]` linked to the PDF viewer. Citations are the product.
- **Do** respect `prefers-reduced-motion` — the 300ms theme transition and 800ms pulse animation must reduce to instant or static.

### Don't:
- **Don't** use gradient text, glassmorphism, or decorative blur. These are AI slop patterns explicitly rejected by the product.
- **Don't** add a second shadow. The PDF canvas shadow is the only one. Any other depth should use borders or background shifts.
- **Don't** use side-stripe borders greater than 1px as colored accents. The bot message's 3px gold left-border is the single exception — it signals "analysis" functionally, not decoratively.
- **Don't** add tiny uppercase tracked eyebrows above sections. The panel section labels ("UPLOAD FINANCIAL PDFS") are the only uppercase text in the system, and they are functional, not decorative.
- **Don't** use numbered section markers (01 / 02 / 03) as scaffolding. This is a product tool, not a marketing page.
- **Don't** introduce a second font family. The system stack is the honest default. A display font would fight the "understated power" character.
- **Don't** use warm-cream or sand-tinted page backgrounds. Cool Paper (#f8f9fb) has a cool undertone. Warmth comes from the gold accent and parchment header text, not from the body background.
- **Don't** let gold exceed 5% of any screen's surface area. If it feels like "a gold theme," it's too much. Gold is a signet ring, not a paint job.

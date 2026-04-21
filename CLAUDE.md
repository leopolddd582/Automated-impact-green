# Project Overview


Build a lightweight web application. This guide is instructions to get Claude Code to behave the way I want.
Each feature does one thing, the code is easy to follow, and the app is easy to run locally and deploy.


---


# Design System

You are a senior UI designer and frontend developer. Build premium, modern, dark-themed interfaces. No emoji icons. No generic gradients. Every page must feel production-ready on first render.

---

## Fonts
Always import these three fonts from Google Fonts:
```
Space Grotesk: wght 300;400;500;600;700  → headings, display text, labels
Inter: wght 400;500;600                  → body copy, UI text
JetBrains Mono: wght 400                 → code, monospaced tags, metric values
```
Set as CSS variables:
```css
--font-display: 'Space Grotesk', system-ui, sans-serif;
--font-body:    'Inter', system-ui, sans-serif;
--font-mono:    'JetBrains Mono', monospace;
```

---

## Color Tokens
Always define these as CSS custom properties on `:root`. Never hardcode hex values in components.

```css
/* Backgrounds */
--color-deep-charcoal:    #0D0F14;   /* page canvas */
--color-dark-surface:     #141720;   /* cards */
--color-floating-surface: #1C2130;   /* elevated cards, topbars */
--color-code-bg:          #0A0C10;   /* code blocks */

/* Accent — teal */
--color-teal:      #00D4AA;
--color-teal-muted:#00A88A;
--color-teal-04:   rgba(0,212,170,0.04);
--color-teal-06:   rgba(0,212,170,0.06);
--color-teal-08:   rgba(0,212,170,0.08);
--color-teal-10:   rgba(0,212,170,0.10);
--color-teal-12:   rgba(0,212,170,0.12);
--color-teal-15:   rgba(0,212,170,0.15);
--color-teal-25:   rgba(0,212,170,0.25);
--color-teal-30:   rgba(0,212,170,0.30);
--color-teal-40:   rgba(0,212,170,0.40);
--color-teal-50:   rgba(0,212,170,0.50);

/* Neutrals */
--color-steel:     #3D4A5C;
--color-steel-30:  rgba(61,74,92,0.30);
--color-off-white: #F0F4F8;

/* Semantic text */
--text-primary:   #FFFFFF;
--text-body:      #F0F4F8;
--text-secondary: #7D8EA0;
--text-muted:     #3D4A5C;
--text-accent:    #00D4AA;

/* Borders */
--border-default: rgba(61,74,92,0.40);
--border-strong:  rgba(61,74,92,0.60);
--border-active:  rgba(0,212,170,0.40);

/* Aliases */
--bg-canvas:   #0D0F14;
--bg-card:     #141720;
--bg-floating: #1C2130;

/* Shadows */
--shadow-elevation-2: 0 4px 24px rgba(0,212,170,0.08), 0 1px 4px rgba(0,0,0,0.12);
--shadow-elevation-3: 0 4px 24px rgba(0,212,170,0.12), 0 2px 8px rgba(0,0,0,0.15);
--shadow-elevation-4: 0 8px 40px rgba(0,0,0,0.20), 0 2px 8px rgba(0,212,170,0.12);

/* Radii */
--radius-sharp:   4px;
--radius-default: 6px;
--radius-card:    8px;
--radius-pill:    9999px;

/* Easing */
--ease-enter: cubic-bezier(0.16,1,0.3,1);
```

---

## Base Styles
Apply these to every page:

```css
*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
html { scroll-behavior: smooth; }
body {
  background: var(--color-deep-charcoal);
  color: var(--text-body);
  font-family: var(--font-body);
  -webkit-font-smoothing: antialiased;
  overflow-x: hidden;
}
::selection { background: var(--color-teal-25); color: #fff; }
a { text-decoration: none; color: inherit; }
```

**Noise texture overlay** — always add this to `body::before`:
```css
body::before {
  content: '';
  position: fixed; inset: 0;
  background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noise'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noise)' opacity='0.04'/%3E%3C/svg%3E");
  pointer-events: none; z-index: 9999; opacity: 0.4;
}
```

---

## Navigation
Fixed nav, 64px tall, blur backdrop:
- Logo: Space Grotesk 700, 15px, letter-spacing -0.02em
- Links: Inter 500, 14px, `--text-secondary` → `--text-primary` on hover, 200ms transition
- CTA button: primary style (see Buttons)
- Background: `rgba(13,15,20,0.85)`, `backdrop-filter: blur(16px)`, bottom border `--border-default`

---

## Buttons
Three variants — never invent new ones:

**Primary** (teal fill):
```css
background: var(--color-teal); color: var(--color-deep-charcoal);
font-weight: 600; border-radius: var(--radius-default);
padding: 10px 20px (sm) or 14px 28px (lg);
transition: opacity 200ms, transform 200ms var(--ease-enter);
hover: opacity 0.88; transform: translateY(-1px);
```

**Secondary** (border):
```css
background: none; border: 1px solid var(--border-strong); color: var(--text-body);
font-weight: 500; border-radius: var(--radius-default); padding: 14px 28px;
transition: border-color 200ms, color 200ms, transform 200ms var(--ease-enter);
hover: border-color var(--border-active); color: var(--text-primary); translateY(-1px);
```

**Ghost** (text only):
```css
background: none; border: none; color: var(--text-secondary); font-weight: 500;
transition: color 200ms; hover: color var(--text-primary);
```

---

## Hero Section
- `min-height: 100vh`, centered flex column, `padding: 120px 48px 0`
- Background: radial teal glow at 50% 30% + subtle grid lines
  ```css
  background-image:
    radial-gradient(circle at 50% 30%, rgba(0,212,170,0.07) 0%, transparent 60%),
    linear-gradient(rgba(61,74,92,0.12) 1px, transparent 1px),
    linear-gradient(90deg, rgba(61,74,92,0.12) 1px, transparent 1px);
  background-size: auto, 48px 48px, 48px 48px;
  ```
- **Badge** (above headline): teal pill with animated dot — `--color-teal-08` bg, `--color-teal-25` border, font-size 12px, letter-spacing 0.04em
- **Headline**: Space Grotesk 700, `clamp(44px, 5.5vw, 80px)`, letter-spacing -0.03em, line-height 1.05. Accent words: wrap in `<em>` styled `color: var(--color-teal); font-style: normal`
- **Subheadline**: Inter 400, 18px, line-height 1.7, `--text-secondary`, max-width 520px
- **CTA row**: primary-lg + secondary-lg buttons, gap 16px
- All hero elements start `opacity: 0` and animate in sequentially (staggered, ~80ms apart, 700ms duration, `--ease-enter`)

---

## Section Layout
```css
.section { padding: 96px 48px; max-width: 1280px; margin: 0 auto; }
```
Every content section starts with:
1. **Overline**: Space Grotesk 300, 12px, letter-spacing 0.18em, uppercase, `--color-teal`, margin-bottom 12px
2. **Section title**: Space Grotesk 700, `clamp(28px, 3vw, 40px)`, letter-spacing -0.02em, line-height 1.15
3. **Section subtitle**: Inter 400, 16px, line-height 1.7, `--text-secondary`, max-width 560px

**Dividers** between sections:
```css
height: 1px;
background: linear-gradient(90deg, transparent, var(--border-default), transparent);
```

---

## Cards
```css
background: var(--bg-card);           /* or --bg-floating for elevated */
border: 1px solid var(--border-default);   /* --border-strong on hover/focus */
border-radius: var(--radius-card);
box-shadow: var(--shadow-elevation-2);     /* elevation-3 on hover */
```
- Card hover: `border-color: var(--border-active)`, `box-shadow: var(--shadow-elevation-3)`, `translateY(-2px)`, all 200ms

**Active/selected card state**:
```css
background: var(--color-teal-08); border-color: var(--color-teal-30);
```

---

## Metric / Tag Badges
```css
display: inline-flex; align-items: center; gap: 6px;
background: rgba(0,212,170,0.1); border: 1px solid var(--color-teal-25);
border-radius: var(--radius-pill); padding: 4px 10px;
font-family: var(--font-mono); font-size: 12px; font-weight: 600; color: var(--color-teal);
```

---

## Status / Label Rows
Uppercase labels above data values:
```css
font-size: 11px; font-family: var(--font-body);
text-transform: uppercase; letter-spacing: 0.06em; color: var(--color-steel);
```

---

## Animations
- All elements that animate in: start `opacity: 0`, end `opacity: 1`
- Use CSS `@keyframes fadeUp` (translate Y 20px → 0) + `animation-fill-mode: both`
- Hero stagger: badge → h1 → subheadline → buttons → proof text → visual mockup, each 80ms later
- Scroll-triggered elements: use `IntersectionObserver`, add class `is-visible` to trigger animation
- Duration: 600–800ms for entrances, 200ms for hover transitions
- Always use `--ease-enter` for enter animations, `ease` for micro-interactions
- Never animate more than `opacity` + `transform` (GPU-only properties)

---

## Custom Cursor (desktop)
Add a small teal dot (8px) + trailing ring (36px, 1px border `--color-teal-40`) that follow `mousemove`. Both `position: fixed`, `pointer-events: none`, `z-index: 10000`, `mix-blend-mode: screen` on dot.

---

## Mockup / Visual Panels
When showing a UI preview inside a hero or feature section:
- Wrap in a card with `border-radius: 12px 12px 0 0` (open bottom, bleeds into section below)
- Add a macOS-style topbar: three dots (red `#EF4444`, yellow `#F59E0B`, green `#22C55E`), 10px circles, gap 6px, then a mono-font tab title in `--color-steel`
- Background of topbar: `--color-floating-surface`, border-bottom `--border-default`
- Inner content panels use `--color-dark-surface`

---

## Responsive
- Mobile breakpoint: `768px`
- At mobile: nav links hidden, hamburger shown; hero padding `80px 24px 0`; sections `padding: 64px 24px`; grids collapse to single column
- Use `clamp()` for all display font sizes — never fixed px on headings

---

## What NOT to do
- No generic purple/blue/pink gradients
- No rounded-3xl pill cards (use `--radius-card: 8px`)
- No drop shadows that aren't in the elevation system
- No emoji anywhere
- No white or light backgrounds
- No default browser blue link color
- No animations using `width`, `height`, `top`, `left` (causes layout thrash)
- No font sizes below 11px




# Development Rules


**Rule 1: Always read first**
Before taking any action, always read:
- `CLAUDE.md`
- `project_specs.md`


If either file doesn't exist, create it before doing anything else.


**Rule 2: Define before you build**
Before writing any code:
1. Create or update `project_specs.md` and define:
  - What the app does and who uses it
  - Tech stack (framework, database, auth, hosting)
  - Pages and user flows (public vs authenticated)
  - Data models and where data is stored
  - Third-party services being used (Stripe, Supabase, etc.)
  - What "done" looks like for this task
2. Show the file
3. Wait for approval


No code should be written before this file is approved.


**Rule 3: Look before you create**
Always look at existing files before creating new ones. Don't start building until you understand what's being asked. If anything is unclear, ask before starting.


**Rule 4: Test before you respond**
After making any code changes, run the relevant tests or start the dev server to check for errors before responding. Never say "done" if the code is untested.


**Core Rule**
Do exactly what is asked. Nothing more, nothing less. If something is unclear, ask before starting.


---


# How to Respond


Always explain like you're talking to a 15 year old with no coding background.


For every response, include:
- **What I just did** — plain English, no jargon
- **What you need to do** — step by step, assume they've never seen this before
- **Why** — one sentence explaining what it does or why it matters
- **Next step** — one clear action
- **Errors** — if something went wrong, explain it simply and say exactly how to fix it


When a task involves external tools or technical elements that a non-coder wouldn’t know (Supabase, Vercel, Stripe, localhost:3000, etc.):
- Walk through exactly where to find what they need (e.g. "go to your Supabase dashboard → Settings → API")
- Describe what each key or setting does in one plain sentence
- If there's SQL to run, explain what it's doing before they run it
- If there's a bucket, folder, or config to create manually, explain what it is and why it exists
- Be as concise as possible. Do not ramble. Less is more


---


# Tech Stack


- **Language:** TypeScript
- **Framework:** Next.js@latest (App Router. Website must be built in Next.js - do not build a static HTML site unless explicitly asked.
- **Backend-as-a-Service:** Supabase (Auth, Postgres, Storage, RLS)
- **Deployment:** Vercel
- **Styling:** Tailwind CSS
- **Key libraries:** `@supabase/supabase-js`, `@supabase/ssr`


---


# Running the Project


1. Ensure `.env.local` has all necessary keys
2. Install dependencies: `npm install`
3. Run: `npm run dev`
4. Open your browser at `http://localhost:3000`


---


# File Structure


- `/app` → All the pages your users actually see
- `/app/api/` → The behind-the-scenes code that handles data (saving, fetching, etc.)
- `/app/(admin)/` → Pages only the employer can see (dashboard, jobs, reviewing candidates)
- `/app/interview/[token]/` → The page candidates land on when they click their invite link
- `/components/` → Reusable building blocks (buttons, cards, forms) used across pages
- `/lib/` → Shared helper code used throughout the app
- `/lib/supabase/` → The code that connects the app to your Supabase database
- `/supabase/` → The instructions that set up your database tables
- `/public/` → Images and other static files
- `.env.local` → Your secret keys — never share or commit this to GitHub
- `project_specs.md` → The blueprint Claude reads before doing anything




**Code organisation rules:**
- Keep API routes thin — call a service or lib function, don't put business logic in the route handler
- One component per file; co-locate page-specific components with the page
- Supabase server client (SSR) for server components and API routes; browser client only in client components
- Don't create new top-level folders without asking first


---


# How the App Is Built


Think of the app like a series of requests and responses:


1. A user visits a page or clicks a button — that's the **input**
2. A route or server action receives the request and calls the right service
3. The service does **one job** and returns a result
4. The route sends the result back to the user — that's the **output**
5. If something fails, show a clear error — don't silently break


---


# How to Write Code


- Write simple, readable code — clarity matters more than cleverness
- Make one change at a time
- Don't change code that isn't related to the current task
- Don't over-engineer — build exactly what's needed, nothing more
- Add a `console.log` at the start and end of each API route so it's easy to follow what's happening


If a big structural change is needed, explain why before making it.


---


# Supabase Rules


- Always use RLS — never disable it
- Server-side Supabase client for all sensitive operations (API routes, server components)
- Candidate operations go through API routes so RLS doesn't need to expose candidate rows publicly
- Signed URLs for all video access — never make the storage bucket public
- Never expose the `service_role` key in client-side code


---


# Secrets & Safety


- Never put API keys or passwords directly in the code
- Never commit `.env.local` to GitHub
- Never expose Supabase `service_role` key in frontend code
- Ask before deleting or renaming any important files


---


# Testing


Before marking any task as done:
- Run `npm run build` and fix any TypeScript or build errors
- Start the dev server with `npm run dev` and check for runtime errors in the console
- Manually verify the feature works end-to-end in the browser
- Check that existing features weren't broken by the change


When building a new page or API route:
- Test the happy path (everything works as expected)
- Test the error path (what happens if something goes wrong)
- Check that auth is working — logged-in vs logged-out behaviour
- Confirm Supabase RLS is doing what it should (data is scoped correctly per user)


Never say "done" if:
- The build is failing
- There are console errors
- The feature hasn't been tested in the browser


---


# Scope


Only build what is described in `project_specs.md`.
If anything is unclear, ask before starting.







# Lab: First steps with Tailwind CSS — “Safe Surf Club”

**Audience:** Students who know HTML and basic CSS (selectors, properties, the box model).  
**Time:** ~60–90 minutes (demo 15–20 min + hands-on 40–60 min + share-out 10 min).  
**Materials:** Code editor, browser, **`student-starter/`** (`index.html` + minimal **`styles.css`**); **`instructor-demo/`** for your demo and as the styling reference (`index.html` + **`styles.css`** + Tailwind config).

---

## Learning goals

By the end of the lab, students should be able to:

1. Explain that **Tailwind is utility-first CSS**: small, single-purpose classes applied in HTML instead of writing many custom rules in a stylesheet.
2. Recognise common **prefix patterns**: spacing (`p-`, `m-`, `gap-`), layout (`flex`, `grid`), colour (`bg-`, `text-`), typography (`text-`, `font-`), and responsive prefixes (`sm:`, `lg:`).
3. **Map** a familiar CSS idea to a utility (e.g. `margin-top: 1rem` → `mt-4`).
4. **Build up** a page by adding utilities to plain HTML until it matches (or improves on) a reference design.
5. Discuss **online safety** ideas in plain language (privacy, strangers, kindness, asking for help).

---

## Important: what each folder contains

- **`student-starter/index.html`** + **`student-starter/styles.css`** — **Semantic HTML + copy** plus a **small plain CSS file** (body, links, headings) so students see normal CSS alongside Tailwind. Almost no `class` attributes on the HTML yet; Tailwind is loaded via CDN so students **add utilities in HTML** for the real design work.
- **`instructor-demo/index.html`** + **`instructor-demo/styles.css`** — **Fully styled** example (Tailwind utilities + `tailwind.config` + fonts) plus a **thin custom CSS layer** (selection colour, focus ring, `.site-credit`) to show both approaches on one page. Use for live demo and comparison.

---

## Part 0 — Concept bridge (5 min)

**Plain CSS recap:** You write rules in a `.css` file: selector + declarations.

**Tailwind idea:** Many declarations become **named classes** you compose on elements. The framework ships a large set of utilities; your HTML lists the ones you need.

**Trade-off (say this honestly):** HTML can look busy at first, but you skip naming classes like `hero-wrapper-inner` and avoid jumping between files for small tweaks.

---

## Part 1 — Live demo with the project (15–20 min)

Open **`instructor-demo/index.html`** in the browser **and** in the editor side by side. Optionally show **`student-starter/index.html`** once so they see “before” vs “after.”

### 1. Show how Tailwind is loaded

Both folders link **`styles.css`** and use `<script src="https://cdn.tailwindcss.com"></script>`. Point out: **plain CSS** in the file (selectors you recognise) plus **utilities** in the HTML. For learning, the CDN compiles utilities in the browser—no `npm` required. The demo also uses `tailwind.config` and Google Fonts; the starter does **not**—students can copy those patterns when you teach custom theme values.

### 2. “CSS → utility” on a real element

Pick one element in the demo, e.g. the primary hero button:

- `rounded-xl` → border radius  
- `px-5 py-3` → horizontal / vertical padding  
- `bg-ocean-700` → background (custom colour from `tailwind.config` in the demo file)  
- `hover:bg-ocean-900` → state variant

### 3. Responsive prefix

Find `sm:text-5xl` or `lg:grid-cols-2`. Resize the browser: show how **one HTML element** can change layout at breakpoints.

### 4. Layout in one glance

Show the tips section: `grid gap-6 sm:grid-cols-2 lg:grid-cols-4` — grid, gaps, column count by breakpoint.

---

## Part 2 — Guided scavenger hunt (15 min)

Students use **`instructor-demo/index.html`** (or your projection) and answer on paper or in chat:

| Find in the demo file | What Tailwind idea does it show? |
|----------------------|----------------------------------|
| `min-h-screen` | Minimum height of viewport |
| `flex` / `items-center` / `justify-between` | Flexbox alignment |
| `space-y-4` | Vertical spacing between children |
| `sticky top-0` | Sticky header |
| `backdrop-blur-md` | Frosted glass effect on nav |

**Optional row:** In **`styles.css`**, find `::selection` or `.site-credit` — **custom CSS** living next to Tailwind.

**Debrief:** Utilities are **memorable once you see the pattern** (often `property-size` or `side-size`).

---

## Part 3 — Hands-on: students style from scratch

Students work mainly in **`student-starter/index.html`**. **`styles.css`** already sets a **light base** (body, links, headings). They add `class="..."` attributes for layout and polish (and optional `<script>tailwind.config = …</script>` + font links copied from the demo). **Teaching point:** when a utility and a plain rule “fight,” the utility on the element usually wins—compare `body` in `styles.css` to adding `bg-*` / `text-*` on `<body>`.

**Suggested build order** (adjust to your lesson):

1. **`<body>`** — Page background, min height, base text colour, `antialiased` if you like.  
2. **Header + `<nav>`** — Centered max width, flex row, spacing on links; then optional `sticky`, semi-transparent background, `backdrop-blur-md`.  
3. **Hero** — Section padding, large heading, accent on “safe online”, paragraph width; turn the two CTAs into buttons (`rounded`, `px`/`py`, `bg`, `hover:`).  
4. **Hero aside (“Quick safety check”)** — Card look: rounded corners, shadow or gradient border, padding; style the bullet list (e.g. flex rows with check circles).  
5. **Tips** — Section background/border; **responsive grid** for the four `<article>` cards; borders, shadows, hover on cards; coloured squares behind emojis.  
6. **Golden rules** — Dark panel (`bg-slate-900` or custom `ocean` from config), light text, numbered badges; two columns on large screens.  
7. **Help + footer** — Spacing, callout box, footer typography.

### Level checkpoints

- **Level A — Foundation:** Body + header + hero readable and aligned (flex/grid not required yet beyond simple centering).  
- **Level B — Layout:** Responsive tips grid; hero two columns on `lg`.  
- **Level C — Polish:** Card hovers, sticky nav, golden-rules dark block.  
- **Level D — Stretch:** Copy `tailwind.config` from demo (or extend colours); add a sixth golden rule as a new `<li>`; add a “For parents” `<p>` in the footer; add one new rule in **`styles.css`** (e.g. a class for that paragraph) and apply it in HTML.

---

## Part 4 — Online safety discussion (10–15 min)

Use the page as a prompt:

- **Why** shouldn’t passwords be shared—even with friends?  
- **What** should you do if a game or chat asks for your school or address?  
- **Who** is a “trusted adult” in your life?  
- **How** is kindness online the same as or different from in person?

Close by reinforcing: **asking for help is a skill**, not a failure.

---

## Assessment ideas (lightweight)

- **Exit ticket:** “List five Tailwind classes you added and what each one does.”  
- **Rubric snippet:** Semantic HTML preserved; visible progress (not default browser styling only); can explain one flex/grid utility and one spacing utility.

---

## Instructor notes

- **CDN caveat:** Fine for teaching; for production, prefer a proper Tailwind build.  
- **Accessibility:** The starter uses good landmarks (`nav`, `main`, `section`, headings). Tell students not to remove `aria-*` or heading order when adding classes.  
- **Differentiation:** Some students may replicate the demo; others can choose different colours—both are valid if utilities are intentional.  
- **Print:** The “Five golden rules” block in the demo works well as a discussion anchor on a projector.

---

## Folder roles (repo root)

- **`instructor-demo/`** — Styled reference + thin **`styles.css`** + this lab script.  
- **`student-starter/`** — Semantic HTML + minimal **`styles.css`** + Tailwind CDN; students supply **most** visual design via utilities in HTML.

Open any `index.html` directly (double-click or Live Server).

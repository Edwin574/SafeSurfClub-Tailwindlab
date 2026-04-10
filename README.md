# Safe Surf Club — Tailwind lab (do it on your own)

This folder is a **small website** about staying safe online. The **starter** includes a tiny **`styles.css`** file (normal CSS: selectors and properties you already know) **and** **Tailwind** loaded from the CDN. Your main job is to add **Tailwind `class` names** in **`index.html`** so the page looks as good as the instructor demo. **Both** a stylesheet and utilities can live on the same page—that is how many real sites work.

**Teachers:** For timing, demos, and full lesson notes, see [`instructor-demo/LAB.md`](instructor-demo/LAB.md).

---

## What you need

- A **computer** with **internet** (Tailwind loads from the web).
- A **code editor** (for example VS Code or Cursor).
- The **`student-starter`** folder on your machine (see Step 1).

---

## Step 1 — Get the starter on your computer

**Goal:** You have your **own copy** of the project to edit.

**Do this:**

1. If you got a **ZIP** from your teacher: unzip it somewhere you remember (for example `Documents` or `Desktop`).
2. If you use **Git / GitHub**: clone or download the repo, then find the folder named **`student-starter`** inside it.

**Check:** Open **`student-starter`** and confirm you see **`index.html`** and **`styles.css`** (keep them in the **same folder** so the link works).

**Your activity:** Write down (or tell someone) the **full path** to your `student-starter` folder so you can find it again.

---

## Step 2 — Open the project in your editor

**Goal:** Your editor shows the starter file so you can change it safely.

**Do this:**

1. Open your code editor.
2. Use **File → Open Folder** (or **Open…**) and pick the **`student-starter`** folder—not only the file, the whole folder if you can.

**Check:** In the file list you should see **`index.html`** and **`styles.css`**. Open **`index.html`** first.

**Your activity:** Open **`styles.css`** and read the comments at the top. Change **one** value (for example the `background-color` on `body`), **save**, refresh the browser, and see the change. Put it back if you like—this proves the **`.css` file** is connected.

---

## Step 3 — Open the page in your browser

**Goal:** See the page while you work (it will look plain at first).

**Do this (pick one):**

- **Simple:** Double-click **`index.html`** in your file explorer. It should open in your browser.
- **Better while coding:** If your editor has **Live Server** (or similar), start it on **`index.html`** so the page **refreshes** when you save.

**Check:** You see the “Safe Surf Club” content. It should already look a **little** nicer than raw browser defaults, because **`styles.css`** sets the page background, text colour, and links.

**Your activity:** Keep the browser window **next to** your editor. After each small change, **save** the file and **refresh** the browser (if you are not using Live Server).

---

## Step 4 — Two ways to style (how they fit together)

| Where you work | What it is good for |
|----------------|---------------------|
| **`styles.css`** | Rules like `body { … }` or `a:hover { … }`. Familiar from earlier lessons. |
| **`class="..."` on tags** | **Tailwind utilities**: quick layout, spacing, colours, responsive tweaks. |

**Rule of thumb:** If you put a Tailwind class on an element for something (for example `bg-slate-100` on `<body>`), that class usually **wins** over a broad rule like `body { background-color: … }` in **`styles.css`**, because the class is **more specific** for that job. You can still use **`styles.css`** for small global touches (your teacher may ask you to add one custom rule at the end).

---

## Step 5 — What is Tailwind? (one minute)

**Tailwind** gives you **ready-made class names** for common CSS jobs.

| You want… | You might add a class like… |
|-----------|-----------------------------|
| Padding | `p-4`, `px-6`, `py-3` |
| Margin / space | `mt-4`, `mb-2`, `gap-4` |
| Colours | `bg-blue-500`, `text-slate-800` |
| Layout | `flex`, `items-center`, `grid` |
| Rounded corners | `rounded-lg` |
| Bigger text | `text-2xl`, `font-bold` |

The starter file **already loads Tailwind** at the top with this line (do **not** remove it):

```html
<link rel="stylesheet" href="styles.css" />
<script src="https://cdn.tailwindcss.com"></script>
```

Do **not** remove **`styles.css`** or the **script** unless your teacher asks you to.

**Your activity:** In the browser, open the **Tailwind docs** if you need ideas: [https://tailwindcss.com/docs](https://tailwindcss.com/docs).

---

## Step 6 — Use the demo as your “picture on the box”

**Goal:** Know what “finished” can look like.

**Do this:**

1. Open **`instructor-demo/index.html`** in your browser (same way as the starter—double-click or Live Server).
2. **Resize** the window narrow ↔ wide and watch the layout change (that is **responsive** design).

**Your activity:** Pick **one thing** you like on the demo (for example the nav bar, a button, or a card). You will try to make something similar on your starter later.

**Note:** Your page does **not** have to match exactly. What matters is that **you** choose classes on purpose and the page gets **clearer and nicer** to read.

---

## Step 7 — Style your page in order (hands-on)

Work mainly in **`student-starter/index.html`**. Add Tailwind classes inside `class="..."` on each tag. Use **`styles.css`** only for small extras your teacher assigns (most layout and colour should be **Tailwind**). Start small, save often, refresh the browser.

### 7a — Whole page (`<body>`)

**What to do:** Give the page a background colour, comfortable text colour, and at least **minimum height** so it doesn’t look cut off.

**Example ideas:** `min-h-screen`, `bg-slate-50`, `text-slate-800`, `antialiased`.

**Your activity:** Change **only** `<body>` first. Save and refresh until the **whole page** feels like “yours.”

---

### 7b — Header and navigation

**What to do:** Turn the header into a **bar** with the logo/title on one side and links on the other (hint: `flex`, `justify-between`, `items-center`). Add spacing (`gap-*`, `px-*`). Make links look like **links** (`text-*`, `hover:*`).

**Stretch:** Try `sticky`, `top-0`, and a light background with `backdrop-blur-md` like the demo.

**Your activity:** Click the **in-page links** (#tips, #rules, #help). They should still jump to the right section after you add classes.

---

### 7c — Hero (big title area)

**What to do:** Add **padding** to the section (`py-*`, `px-*`). Make the **main heading** big (`text-4xl` or larger). Style the line “**safe online**” with a **different colour** (`text-*`) on the `<span>`.

**What to do — buttons:** The two `<a>` links in the hero can look like buttons: `rounded-*`, `px-*`, `py-*`, `bg-*`, `font-semibold`, `hover:bg-*`.

**Your activity:** Read the hero text out loud. If it is **hard to read**, increase contrast or size.

---

### 7d — “Quick safety check” card (`<aside>`)

**What to do:** Wrap the aside content so it looks like a **card**: `rounded-xl`, shadow or border, `p-*`. Style the **bullet list** so lines are easy to scan (maybe `space-y-*` or flex rows).

**Your activity:** Ask a friend: “Does this box **feel** like a tip card?” If not, add more spacing or a border.

---

### 7e — Tips section (four cards)

**What to do:** Put the four `<article>` blocks in a **grid** that **wraps** on small screens and shows **more columns** on wide screens. For example: `grid`, `gap-*`, `sm:grid-cols-2`, `lg:grid-cols-4` (numbers can vary).

**What to do — each card:** Borders, padding, hover effect (`hover:shadow-*` or `hover:-translate-y-1`). Make the emoji area fun (background square `rounded-lg` + `text-2xl`).

**Your activity:** On a **phone width** (narrow browser), cards should **stack**. On a **wide** screen, they should sit in a **row of columns**.

---

### 7f — Golden rules (dark block)

**What to do:** Give this section a **dark background** and **light text** (`bg-slate-900`, `text-slate-100`, etc.). Style the **numbered** list so each rule is easy to spot. On large screens, **two columns** can work (`lg:grid`, `lg:grid-cols-2`).

**Your activity:** Count the rules. Every rule should still be **readable** without squinting.

---

### 7g — Help area and footer

**What to do:** Add spacing (`py-*`, `space-y-*`). Make the “get help” area feel like a **callout** (border or soft background). Make the footer **smaller text** (`text-sm`, `text-slate-500`).

**Your activity:** Read the footer. If it blends into the section above, add a **border-top** or extra margin.

---

## Step 8 — Compare and improve

**Goal:** Learn from the reference without copying every letter.

**Do this:**

1. Open **your** `student-starter/index.html` and **`instructor-demo/index.html`** side by side in the browser.
2. Pick **one section** where your page is weaker. Open **both** `index.html` files in the editor and **compare** the `class` lists on similar tags.
3. Open **`instructor-demo/styles.css`** and notice **custom CSS** mixed with all the Tailwind in the HTML (for example text selection colour or `.site-credit`).

**Your activity:** Write **five** Tailwind class names you used and **in your own words** what each one does (example: “`rounded-lg` = round corners”).

---

## If something goes wrong

- **Page looks unchanged:** Did you **save** the file? Did you **refresh** the browser?
- **Tailwind seems dead:** Check **internet**. Check that the `<script src="https://cdn.tailwindcss.com"></script>` line is still in `<head>`.
- **styles.css seems ignored:** Check that **`index.html`** and **`styles.css`** sit in the **same folder** and the `<link rel="stylesheet" href="styles.css" />` line is still in `<head>`.
- **Layout looks messy:** Add **fewer** classes at a time. Fix **one** section, then move to the next.

---

## Folder reminder

| Folder | For you |
|--------|---------|
| **`student-starter/`** | **You edit** `index.html` here; **`styles.css`** is a small base you may tweak if asked. |
| **`instructor-demo/`** | **Look** at `index.html` + **`styles.css`** (or copy **patterns** like `tailwind.config` when your teacher says it is okay). |

---

## Quick links

- [Student starter — `index.html`](student-starter/index.html) · [`styles.css`](student-starter/styles.css)
- [Instructor demo (reference) — `index.html`](instructor-demo/index.html) · [`styles.css`](instructor-demo/styles.css)
- [Full teacher lab script — `LAB.md`](instructor-demo/LAB.md)
- [Tailwind documentation](https://tailwindcss.com/docs)

---

Educational use. Page content is for the classroom. Follow your school and family rules for devices and accounts.

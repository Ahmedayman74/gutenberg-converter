# Gutenberg Converter

Turn a raw article (plain text with simple labels) into WordPress Gutenberg block markup that you can paste straight into the block editor.

**Live tool:** https://converter.palmstudiolabs.com

It runs entirely in your browser: nothing you paste is uploaded or stored.

---

## Quick start

1. Open https://converter.palmstudiolabs.com
2. Paste your article into the **Raw Article** panel (left, or top on phones).
3. Click **⚡ Convert**.
4. Check the result:
   - **Code** tab: the Gutenberg block markup.
   - **Preview** tab: how the article will look, including image suggestions.
5. Click **📋 Copy** (or **⬇ Download** to save `article-gutenberg.html`).
6. In WordPress, open the post, switch to the **Code editor**
   (⋮ menu → *Code editor*, or `Ctrl+Shift+Alt+M`), paste, then switch back to the *Visual editor*.

> The Copy button needs the site to be opened over `https://` (it is by default).

---

## Writing the raw article

Every non-empty line becomes its own paragraph, unless it starts with one of the labels below.
Labels are case-insensitive and accept French or English. Put the text after the colon on the same line.

### Headings

| Write this | You get |
| --- | --- |
| `Titre H1 : My title` or `pb_bloc1_title_H1 : My title` | H1 heading |
| `Titre H2 : …` / `Sur-titre H2 : …` / `pb_bloc2_title_H2 : …` / `pb_bloc2_subtitle_H2 : …` | H2 heading |
| `Titre <span> : …` / `pb_bloc3_title_span : …` | H2 heading (e.g. FAQ title) |
| `Question H3 : …` / `pb_bloc3_question1_H3 : …` | H3 heading |

### Content

| Write this | You get |
| --- | --- |
| `Answer : …` / `Réponse : …` / `pb_bloc3_answer1_span : …` | Paragraph(s). The following lines are included until a blank line or the next label. |
| `Contenu : …` / `Content : …` / `Intro : …` / `pb_bloc1_intro_span : …` | The label is dropped; the text after it becomes a paragraph. |
| `CTA sentence : …` / `pb_bloc4_cta_sentence : …` | **Bold** paragraph(s), until a blank line or the next label. |
| A line starting with `Conseil pratique :` | Paragraph with "Conseil pratique :" in bold. |

### Structure and notes

| Write this | You get |
| --- | --- |
| `BLOC 1`, `BLOC 2`, … | A separator line between blocks (none before the first block). |
| `Idée photo : …` / `Photo suggestion : …` / `Image suggestion : …` | A placeholder in the **Preview** only, labelled with its BLOC number. It is **not** included in the copied code. |
| A line starting with `[INSÉRER` | Skipped. |

### Lists

- **Bullet list:** lines starting with `-`, `*` or `•`.
- **Numbered list:** lines starting with `1.`, `2.`, `3.` …
- **Automatic list:** a line ending with `:` followed by short lines becomes a bold intro plus a bullet list. The list stops at a blank line, a label, or a line ending in `.`, `!`, `?` or `:`.
- A line ending with `:` with nothing list-like after it becomes a bold sub-title.
- **Switch list type:** in the **Preview** tab, hover a list (on phones the button is always visible) and click the small button to switch between bullets and numbers. The code updates too.

### Example

```text
BLOC 1
Titre H1 : How to care for indoor plants
Intro : Indoor plants are easier than you think.
Idée photo : A sunny windowsill with three potted plants

BLOC 2
Titre H2 : What you need
Before you start, gather:
A watering can
Potting soil
A pot with drainage holes

Conseil pratique : Water in the morning.

BLOC 3
Titre <span> : FAQ
Question H3 : How often should I water?
Réponse : Once a week for most plants.
CTA sentence : Ready to start? Visit our shop.
```

---

## Limitations

- Text is inserted as plain text: HTML or Markdown in the article (links, `**bold**`, etc.) is not converted and will appear literally.
- Image suggestions are reminders for the editor only; add the actual images in WordPress.

---

## For developers

The whole app is a single file, `index.html` (HTML, CSS and JavaScript, no build step). To work on it locally, open `index.html` in a browser.

### Deploying

The live site deploys automatically from the `main` branch of
[PalmStudioLLC/gutenberg-converter](https://github.com/PalmStudioLLC/gutenberg-converter):

1. Edit and **save** `index.html`.
2. Check the change is picked up: `git status` should list `modified: index.html`.
3. Commit: `git commit -am "Describe your change"`
4. Push: `git push palm main`
5. About 20–30 seconds later the change is live (hard refresh with `Ctrl+F5` if needed).

How it works: a GitHub webhook notifies Hostinger on every push to `main`. Hostinger then pulls the repo into the `converter` folder of the palmstudiolabs.com hosting account, using a read-only deploy key.

- Don't edit files on the server (hPanel File Manager): every deploy resets the folder to what's on GitHub.
- Deployment logs: hPanel → **Websites → palmstudiolabs.com → Advanced → Git**.
- Webhook deliveries: GitHub repo → **Settings → Webhooks → Recent Deliveries**.
- `.htaccess` hides the `.git` and `.hostinger` folders from visitors; `.hostinger/site.json` records the deploy target.

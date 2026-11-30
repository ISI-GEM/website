# Seminar Series Website

A single-page static site listing our upcoming and past seminar talks. There is no build step and no backend. The page reads `talks.json` in the visitor's browser and draws the talk list from it.

**To keep the site running, you almost always only need to edit `talks.json`.**

> **Made with Claude.** This website (`index.html`, `talks.json`) and this README were created with Claude.

## Files

| File / folder | What it is |
|---|---|
| `index.html` | The page itself (layout, styling and the code that reads the JSON). Rarely needs changes. |
| `talks.json` | All the content: site title, organiser contacts and every talk. This is the file you edit. |
| `notes/` | Slides, PDFs and other files attached to talks. Create this folder when you add the first one. |
| `README.md` | This guide. |

## Hosting on GitHub Pages

1. Keep `index.html`, `talks.json` and `notes/` at the **root** of the repository.
2. In the repository, go to **Settings → Pages**, choose the branch to deploy (usually `main`) and the `/ (root)` folder, then save.
3. The site is live at `https://<username>.github.io/<repository>/`. After each push it can take a minute or two to update.

### Previewing locally

Opening `index.html` by double-click will **not** work, because browsers block a page from loading `talks.json` from a plain file. Run a local server instead:

```bash
python3 -m http.server
```

Then open <http://localhost:8000>.

## How the page behaves

- **Upcoming vs past is automatic.** A talk counts as upcoming until its `end` time has passed, according to the visitor's clock. Never move talks between sections by hand.
- **Order is automatic.** Upcoming talks are listed soonest first. Past talks are listed most recent first. The order of entries in the JSON does not matter.
- **Search** looks through the title, speaker, affiliation, venue, abstract and tags.
- **Topic chips** are built from the tags in the JSON (see below).
- **Add to calendar** buttons (Google Calendar link and a downloadable `.ics` file) appear on upcoming talks only.

## Editing `talks.json`

The file has two parts: `site` (page-wide settings) and `talks` (the list).

### Site settings

```json
"site": {
  "title": "Seminar Series",
  "subtitle": "Talks from researchers across the department. Everyone is welcome.",
  "utcOffset": "+05:30",
  "contacts": [
    { "name": "Dr. Meera Rao", "email": "meera.rao@example.edu" }
  ]
}
```

- `title` is the page heading and browser tab title.
- `subtitle` is the line under the heading.
- `utcOffset` is the time zone all talk times are in, written as `+05:30` for IST. It is used to work out whether a talk has finished and to create calendar entries. **There is one offset for the whole site.** If your region changes its clocks for daylight saving, update this value when it changes.
- `contacts` is the list of organisers shown in the footer. `name` is optional. Remove the key entirely to hide the footer.

### A talk

```json
{
  "id": "2026-12-11-rao",
  "title": "Learning Representations from Sparse Signals",
  "speaker": "Dr. Meera Rao",
  "email": "meera.rao@example.edu",
  "affiliation": "Example Institute of Technology",
  "date": "2026-12-11",
  "start": "16:00",
  "end": "17:00",
  "venue": "Seminar Hall 2, Main Building",
  "abstract": "Plain text, or LaTeX math in $...$.",
  "tags": ["machine learning", "signal processing"],
  "notes": [
    { "label": "Slides (PDF)", "url": "notes/rao-slides.pdf" }
  ]
}
```

| Field | Required | Notes |
|---|---|---|
| `id` | Yes | Must be **unique** across all talks. Use `date-surname`, e.g. `2026-12-11-rao`. Used to identify the talk when creating calendar files. |
| `title` | Yes | Supports math (see below). |
| `speaker` | Yes | Include the title (Dr., Prof.) if you want it shown. |
| `email` | No | Shown as a clickable link under the speaker's name. Leave it out to show nothing. |
| `affiliation` | No | Shown in italics after the speaker's name. |
| `date` | Yes | `YYYY-MM-DD`. |
| `start`, `end` | Yes | 24-hour `HH:MM`, e.g. `16:00`. Displayed as "4:00 pm". |
| `venue` | No | If omitted, the page says "Venue to be announced". |
| `abstract` | No | If omitted, no Abstract toggle appears. |
| `tags` | No | See the Tags section. |
| `notes` | No | See the Notes section. |

### Adding a new talk

1. Copy an existing talk block in `talks.json`.
2. Paste it into the `talks` list and edit the values. Give it a new, unique `id`.
3. Check the JSON is valid (see "Avoiding common mistakes").
4. Commit and push. The page updates by itself.

## Tags

Tags are short topic labels, such as `"quantum"` or `"machine learning"`. They have two uses:

1. They appear as small labels on each talk.
2. They become the **filter buttons** at the top of the page. Visitors click a topic to show only the talks with that tag, and click it again to clear the filter.

How tags work in practice:

- **You do not set up the filter buttons anywhere.** The page collects every tag used by any talk and makes one button per distinct tag, sorted alphabetically. Using a new tag in a talk creates a new button automatically, and removing the last talk that uses a tag removes its button.
- **Tags must match exactly.** `"machine learning"`, `"Machine Learning"` and `"machine-learning"` are three different tags and would create three buttons. Pick a style and stick to it. We use **lowercase, with spaces** (`"machine learning"`).
- **Only one tag can be active at a time.** Choosing a second tag replaces the first.
- **Tags are also searchable** through the search box.
- A talk can have any number of tags, but 1 to 3 works best. Too many tags makes the button row crowded.
- If a talk has no tags, use `"tags": []` or leave the key out. The talk still appears, but it will vanish when a visitor selects any tag.

Before inventing a new tag, check the ones already in use so you reuse a spelling that exists.

## Notes (slides, PDFs and recordings)

"Notes" are links to material connected to a talk: slides, handouts, reading lists, recordings. Each note is one object with a `label` (the text visitors see) and a `url` (where the link goes). A talk can have several:

```json
"notes": [
  { "label": "Slides (PDF)", "url": "notes/rao-slides.pdf" },
  { "label": "Reading list", "url": "notes/rao-reading.pdf" },
  { "label": "Recording", "url": "https://www.youtube.com/watch?v=XXXXXXXXXXX" }
]
```

How they work:

- Notes appear as links at the bottom of the talk, and open in a new tab.
- `"notes": []`, or leaving out the key, means no links are shown. That is normal for upcoming talks and for any talk without material.
- Notes can be added at any time. The usual routine is to add them **after** the talk once the speaker shares their slides.
- Notes are shown on both upcoming and past talks, so you can also share pre-reading beforehand.

### Hosting a file in this repository

1. Put the file in the `notes/` folder. A good name is `surname-slides.pdf`.
2. Add a note with `"url": "notes/surname-slides.pdf"`. The path is **relative to `index.html`**, so do not start it with a `/`.
3. Commit and push both the file and the JSON change.

File names are **case-sensitive** on GitHub Pages, so `Rao-Slides.pdf` and `rao-slides.pdf` are different files. Use lowercase, with no spaces. GitHub rejects files over 100 MB, so compress large slide decks or host them elsewhere.

### Linking to something hosted elsewhere

Use the full address starting with `https://`. This is the best option for video recordings and for large files stored on a drive or institutional server. Make sure the link is publicly viewable, since visitors will not be signed in.

## Maths in titles and abstracts

Titles and abstracts accept LaTeX through [KaTeX](https://katex.org/):

- `$...$` is inline math.
- `$$...$$` is a display equation on its own line.
- **Double every backslash**, because JSON treats a single one as a special character. Write `\\int` and `\\frac{1}{2}`, not `\int` and `\frac{1}{2}`.
- A bare `$` in plain text (for example a price) will be read as the start of math. Write `\\$` for a literal dollar sign.
- Math that cannot be parsed appears in red instead of breaking the page, which is a sign to check your syntax.

Example:

```json
"abstract": "We bound $\\sum_{n=1}^{\\infty} \\frac{1}{n^2}$ by $$\\frac{\\pi^2}{6}.$$"
```

Calendar entries copy the abstract as plain text, so math in them shows as raw LaTeX.

## Avoiding common mistakes

If the page shows "Could not load talks.json" or the list is empty, the JSON is almost always invalid. The usual causes:

- A **trailing comma** after the last item in a list or object. JSON does not allow it.
- A **missing comma** between two talks.
- **Straight double quotes `"` are required.** Curly quotes copied from a word processor break the file.
- An unescaped `"` inside a text field. Write `\"` instead.
- A **single backslash** in LaTeX (see above).

Check the file before committing with:

```bash
python3 -m json.tool talks.json > /dev/null && echo "JSON is valid"
```

Or paste it into any online JSON validator. If nothing shows up after a push, wait a couple of minutes, then hard-refresh the browser (Ctrl or Cmd + Shift + R).

Two quieter problems to watch for:

- **Duplicate `id` values** break calendar downloads for those talks.
- **Wrong `utcOffset`** makes talks flip to "past" at the wrong time and gives calendar entries the wrong hour.

## Privacy

Everything in `talks.json` is public, including speaker and organiser email addresses. Confirm that people are happy to have theirs shown, and leave out the `email` field for anyone who prefers not to.

## Third-party resources

The page loads these from the internet:

- Fonts from Google Fonts. If they fail to load, the page falls back to Georgia and the system sans-serif font.
- KaTeX (version 0.16.11) from cdnjs. If it fails to load, math appears as raw LaTeX and everything else still works.

## Changing the look

All colours and fonts are defined as variables at the top of the `<style>` block in `index.html`:

```css
--ink:#1b2430;     /* main text */
--accent:#1f4e8c;  /* links, dates, active filter */
--tint:#eef3f9;    /* tag background */
```

Changing these values restyles the whole page.

## Checklist for a new semester

- [ ] Confirm `utcOffset` is still correct.
- [ ] Update the organisers in `contacts`.
- [ ] Add the new talks.
- [ ] Reuse existing tag spellings.
- [ ] Validate the JSON, preview locally, then push.
- [ ] After each talk, add its slides or recording to `notes`.

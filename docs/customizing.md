# Customising the Questionnaire

The form ships with **generic, organisation-agnostic** questions. To tailor it to your stack, team, and historical context, edit `index.html` directly. Everything is contained in one file — no build, no bundler, no config layer.

## Where the questions live

All questions are defined in the `SECTIONS` array inside the `<script>` tag, starting around line 200. The form ships with a curated ~27-question set, but the array is the single source of truth — add or remove entries freely. Each section looks like:

```javascript
{ id: 's1', title: '1. Mission & non-goals',
  purpose: 'Defines what this document does and does not decide…',
  questions: [
    { id: 'q1_1', text: '…', type: 'textarea',
      placeholder: '…',
      rationale: '…',
      tradeoffs: [
        { label: '…', pros: '…', cons: '…' }
      ]
    },
    // …
  ]
},
```

## Common customisations

### Add a question

Insert a new object into the relevant section's `questions` array. Give it a unique `id` (used for localStorage key) and follow the shape above. The form re-renders the moment you reload.

### Remove a question

Delete the object from the array. Existing localStorage answers for the deleted id will be ignored.

### Change question text / rationale / trade-offs

Edit the strings in place. No build step — just save and reload.

### Pre-populate organisation-specific defaults

For each question with a fixed answer at your org, change the `placeholder` to the actual default. Example:

```javascript
// Before (generic)
{ id: 'q1_3', text: 'Doc owner of record (one named person)', type: 'text',
  placeholder: 'e.g. CTO / VP Engineering / Engineering Lead', … }

// After (your-org default)
{ id: 'q1_3', text: 'Doc owner of record (one named person)', type: 'text',
  placeholder: 'Jane Smith (CTO)', … }
```

Placeholders are not pre-filled values — they're suggestions in greyed-out text. To pre-fill an actual value, see "Pre-filling for a fresh form" below.

### Add a new section

Add a new entry to the `SECTIONS` array:

```javascript
{ id: 's14', title: '14. Security review',
  purpose: 'How we handle sensitive code paths and auth changes.',
  questions: [
    { id: 'q14_1', text: '…', type: 'radio', options: ['…','…'], rationale: '…',
      tradeoffs: [/* … */] }
  ]
},
```

Make sure the `id` is unique (`s14`, `s15`, etc.). The sidebar nav, progress counter, and Markdown export will pick it up automatically.

### Change the brand colour

The accent green (`#37bd7e`) is used for:
- Progress bar fill
- Question-number labels
- "Answered" indicator borders
- Focused input borders
- Section-complete checkmarks
- Primary button background

Search-and-replace `#37bd7e` with your brand colour. There's also `rgba(55,189,126,0.15)` and `rgba(55,189,126,0.05)` for focus rings and selected-radio backgrounds — convert your hex to RGB if you want those to match.

### Change the title

Two places to update:
1. `<title>SDLC Discovery</title>` — browser tab
2. `<h1>SDLC Discovery</h1>` and `<p class="subtitle">v1.0</p>` — sidebar header

### Change the localStorage key

If you maintain multiple variants of the form (e.g. one per client or per org), give each a unique storage key so they don't overwrite each other:

```javascript
const STORAGE_KEY = 'sdlc-discovery-answers-acme-corp-v1';
const META_KEY = 'sdlc-discovery-meta-acme-corp-v1';
```

## Pre-filling for a fresh form

To ship a copy with default answers already populated (e.g. for a new project that should start from your org's standard answers), seed localStorage on first load:

```javascript
// Add near the bottom of <script>, before populateForm()
if (Object.keys(getAnswers()).length === 0) {
  saveAnswers({
    q1_3: 'Jane Smith (CTO)',
    q1_4: 'Quarterly',
    q3_3: 'Yes — always staging',
    q3_4: 'Squash',
    // … add any q_id with its default value
  });
}
```

For radio questions, the value is the exact option string. For checkbox questions, the value is an array of selected option strings.

## Input types reference

| `type` | Input shape | Value type stored |
|---|---|---|
| `textarea` | Multi-line text | string |
| `text` | Single-line text | string |
| `number` | Number field | string (coerce on read) |
| `select` | Dropdown | string |
| `radio` | One-of choices | string |
| `checkbox` | Many-of choices | array of strings |

## Reordering questions or sections

Drag-and-drop in the array. Order in code = order on screen. The `id` field stays the same so existing answers persist.

## Removing the rationale / trade-offs UI

If you want a barebones form without the collapsible explanation panels, remove the calls to `renderTradeoffs(q)` and the `<details class="rationale">` block in `renderQuestion()`. Roughly 30 lines simplification.

## Internationalisation

The form is English-only by design. For a localised version:

1. Move all user-facing strings (question text, rationale, trade-offs, UI labels) into a `LOCALE` object
2. Pick by a `lang` query param or browser locale
3. Replace `escapeHtml(q.text)` with `escapeHtml(LOCALE[q.id]?.text || q.text)` throughout the render code

Translating ~50,000 words of question content is non-trivial. If you build a translation, please share it back upstream.

## Hosting

### GitHub Pages (zero-config)

The repo ships with `.github/workflows/pages.yml` that auto-deploys `index.html` to GitHub Pages on every push to `main`. To enable:

1. Repo → Settings → Pages → Source: "GitHub Actions"
2. Push any commit to `main`
3. Form appears at `https://<your-username>.github.io/<repo-name>/`

### Netlify / Vercel / Cloudflare Pages

All three work out of the box — just point them at the repo. No build command needed. Output directory: `.` (root).

### Self-hosted / S3 / nginx

Single file. Drop it on any static host. Make sure the server sets `Content-Type: text/html; charset=utf-8`.

### Local file://

Works in all major browsers. Some browsers (esp. iOS Safari) have quirks with `localStorage` on `file://` URLs — if you hit issues, host on a tiny `python3 -m http.server` instead.

## Versioning the questions

Because all answers are keyed by `id` (not by position), reordering questions is safe. Renaming an `id` orphans the answer. If you do rename, bump the storage key version (e.g. `-v2`) so old localStorage entries are ignored cleanly.

For substantive changes (added/removed questions), document the change in your repo's `CHANGELOG.md`. People who exported JSON from the old version can re-import — unknown fields are kept silently.

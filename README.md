# Dr. Aman Sharma — Portfolio

A single-page portfolio for **Dr. Aman Sharma**, Associate Professor of Computer Science & Engineering at Jaypee University of Information Technology (JUIT), Waknaghat. It presents his CV (research, 62 publications, patents, teaching, mentorship and service) in a devotional design inspired by Shri Radha Rani, with the teachings of Pujya Shri Hit Premanand Govind Sharan Ji Maharaj woven through it.

The whole site is **one HTML file** with its fonts, photo, styles and scripts built in. There is nothing to install and nothing to build, and it works offline.

---

## Open it

1. Download `Dr Aman Sharma Portfolio.html`.
2. Double-click it to open it in Chrome, Edge, Firefox or Safari.

That's all. Before hosting it, rename the file to `index.html` (see [Deploy](#deploy)).

---

## What's on the page

**Loader.** A japa mala of 108 beads counts up with राधा at its centre, beneath Maharaj Ji's name. Choose **Enter with bhajan** to start the music, or **Enter quietly**. Esc skips the loader.

**Navigation.** On desktop, a vertical mala runs down the left edge: each bead is a chapter, the one you are reading glows gold, and hovering a bead shows its name. On phones, the **Menu** button opens the chapter list.

**Themes.** Nikunj (night, the default) and Barsana (dawn). The page remembers the visitor's choice.

### Chapters

| Bead | Chapter | What's inside |
|---|---|---|
| श्री | Home | Name, role, portrait in a temple-arch (jharokha) frame, key numbers, profile links |
| परिचय | About | Objective, milestones, strengths, tools, languages and hobbies |
| विद्या | Education | PhD down to matriculation, laid out as the ghats of Vrindavan |
| कर्म | Experience & teaching | Roles at JUIT and Thapar, with the courses taught in each |
| शोध | Research | Six interests as lotus petals, and how his research has grown |
| ग्रंथ | Publications | All 62 works, searchable and filterable |
| नवाचार | Patents | 12 patents, applications and a copyright, grouped by status |
| मार्गदर्शन | Mentorship & projects | PhD and M.Tech guidance, KFCL-funded projects, student startups |
| सेवा | Service & roles | Conferences organised, editorial work, reviewing, roles at JUIT, memberships |
| साधना | Lifelong learning | 38 trainings, workshops, FDPs and talks, plus certifications |
| अमृत वचन | Maharaj Ji's teachings | Ten teachings in Hindi and English, and a naam-jap mala |
| सम्पर्क | Contact | University email, profiles, department and referees |

Two short teachings also appear between chapters: after Education and after Experience.

### Interactive pieces

- **Publications explorer.** Filter by type (journal, conference, chapter, book), indexing (SCI or Scopus) and year, or search titles, co-authors and venues. Every title opens the paper on Google Scholar, and **Copy citation** copies a ready reference. Dr. Sharma's name is highlighted in each author list.
- **Research lotus.** Tap a petal, or an interest in the list, to read about it; **Show the related works** then filters the publications to that interest.
- **Naam jap.** Tap the bead marked राधा to chant. Beads light up one by one; at 108 a bell rings and a completed mala is counted. **Start over** resets the count.
- **Listen.** Reads a teaching aloud in the device's own voice: in Hindi if a Hindi voice is installed, otherwise the English translation.
- **Bhajan player.** The gold **Bhajan** button at the bottom right opens it (see below).

---

## The bhajan player

Five versions, all synthesised live in the browser with the Web Audio API, so there are no audio files to download:

| Version | What you hear |
|---|---|
| Bansuri by the Yamuna | Flute phrases in raag Bhupali over a tanpura drone |
| Mangala aarti at dawn | Conch, temple bells and tanpura |
| Kirtan | Dholak, manjira and harmonium in keherwa taal |
| Nikunj at night | A slow, quiet drone with distant bells and ghungroo |
| Teachings read aloud | The teachings, read one after another by the device's voice over a soft drone |

The player has previous and next, volume, a live visualiser, and a voice picker for the read-aloud version. A link at the bottom opens Maharaj Ji's own satsangs on the Bhajan Marg YouTube channel.

> Browsers only allow sound after a tap or click, which is why the loader offers **Enter with bhajan**.

### Add Maharaj Ji's recordings

You can add real recordings, ones you have the right to use, as extra versions:

1. Put the MP3 files in an `audio` folder next to the page.
2. In the page's code, find `const RECORDINGS = [];` and list them:

```js
const RECORDINGS = [
  { title: 'Ekantik Vartalaap', note: 'Satsang recording', src: 'audio/vartalaap-1.mp3' },
  { title: 'Naam Jap', note: 'Satsang recording', src: 'audio/naam-jap.mp3' },
];
```

They appear at the end of the player's list.

---

## Editing the content

Open the file in a code editor such as VS Code.

**Lists** live in the `<script>` block at the very end of the file. Search for these names:

| Name | What it holds |
|---|---|
| `RECORDINGS` | Extra audio versions for the player (empty by default) |
| `PUBS` | All 62 publications |
| `INTERESTS` | The six research interests (lotus petals); `re` decides which works count as related |
| `IP` | Patents and the copyright |
| `LEARNING` | Trainings, workshops, FDPs and talks |
| `TEACHINGS` | Maharaj Ji's teachings, in Hindi and English |

**Everything else** (hero, About, Education, Experience, research journey, Mentorship, Service, Contact) is ordinary HTML inside `<main>`.

### Add a publication

Add an object to `PUBS`:

```js
{ t:'j', y:2026, a:'Sharma A, Mohana R', ti:'Title of the paper', v:'Journal name', d:'2026; 12(3): 45–67', ix:'SCI' },
```

| Field | Meaning |
|---|---|
| `t` | `j` journal, `c` conference, `ch` book chapter, `b` book, `si` special issue |
| `y` | Year, or `'In press'` |
| `a` | Authors; `Sharma A` is highlighted automatically |
| `ti` | Title |
| `v` | Journal, conference or book |
| `d` | Volume, issue and pages |
| `ix` | `'SCI'`, `'Scopus'` or `''` |
| `isbn` | Optional, books only: the title then opens Google Books |

The tab counts, year filter, lotus counts and related-works filter update by themselves. A few sentences are written by hand, so update them too:

- the hero line *"In the classroom since 2013, with 25 journal articles…"*
- the Publications introduction *"Sixty-two works…"*
- the Patents introduction *"Five patents granted…"*
- the Lifelong learning introduction *"…38 trainings…"*

### Link a paper straight to its publisher

Titles open a Google Scholar search for the paper, because exact DOIs weren't looked up when the page was built. To link a paper directly:

1. Find `const pubLink = p => p.isbn ?` and change it to `const pubLink = p => p.url ? p.url : p.isbn ?`
2. Add a `url` to any paper, for example `url:'https://doi.org/10.xxxx/xxxxx'`.

Papers without a `url` keep their Google Scholar link.

### Teachings

Edit `TEACHINGS`, giving each entry an `hi` and an `en` line. The two interludes between chapters pick teachings by position, counting from 0: `data-vachan-hi="2"` and `data-vachan-en="2"` after Education, and `"1"` after Experience. Change both numbers to show a different teaching.

These lines give the essence of teachings Maharaj Ji often repeats, in paraphrase, and the page says so. Keep new ones in the same spirit rather than presenting them as exact quotes.

### Photo

The portrait is embedded in the hero's `<figure class="jharokha">` as `<image href="data:image/jpeg;base64,…">`. To replace it, put a photo next to the page and change the `href` to its file name, for example `href="photo.jpg"`. A square photo with the face in the centre fits the arch best.

### Colours

The theme colours are CSS variables near the top of the `<style>` block, right after the embedded fonts (search for `--bg:`):

- `:root` holds Nikunj (night)
- `[data-theme="dawn"]` holds Barsana (dawn)

The main ones are `--bg` (background), `--raised` (panels), `--ink` (text), `--muted` (secondary text), `--gold` (the main accent, Radha Rani's golden hue) and `--kamal` (lotus pink).

---

## Deploy

Rename the file to `index.html`, then use any static host:

- **GitHub Pages.** Push `index.html` and this README to a repository, then in the repository's *Settings → Pages*, choose to deploy from the main branch.
- **Netlify.** Drag the folder onto Netlify Drop (app.netlify.com/drop).
- **Any web server.** Upload `index.html`, plus the `audio` folder if you added one.

Suggested layout:

```
index.html     the whole site
README.md
audio/         optional recordings
```

---

## Under the hood

- Plain HTML, CSS and JavaScript: no framework, no dependencies, no build step.
- Fonts: **Eczar** (Rosetta) and **Mukta** (Ek Type), both under the SIL Open Font License, embedded for Latin and Devanagari.
- Browser features: the Web Audio API (music), the Web Speech API (read aloud), the Clipboard API (copy citation), and `localStorage` for small preferences that stay in the visitor's browser: theme, volume, voice, current teaching and mala count (keys start with `as-`).
- Respects the *reduce motion* setting, works with the keyboard, and fits screens from phone to desktop.
- About 570 KB in all, almost all of it the embedded fonts.

---

## Notes on the content

- Built from Dr. Sharma's CV, as of December 2026.
- Left out on purpose, because a public page can travel far: home address, phone number, personal email, date of birth, father's name and the referees' emails. Add them back only if Dr. Sharma wants them public.
- One typo from the CV is corrected: *Triapthi* → *Tripathi*.
- The Springer book's ISBN as given in the CV (978-3-031-90971-7) fails the ISBN check-digit test, so it is probably mistyped; worth confirming with Dr. Sharma.
- Patent titles link to Google Patents where a public record is likely. The Indian design patent, the two filed applications and the copyright have no link.

---

## Credits

Made with reverence by his students, as a tribute to Dr. Aman Sharma.

Teachings paraphrased from the satsangs of Pujya Shri Hit Premanand Govind Sharan Ji Maharaj, Vrindavan.

॥ राधे राधे ॥

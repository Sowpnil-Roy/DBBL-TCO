<div align="center">

# ৳ &nbsp;Counter

### Practice app for the Dutch-Bangla Bank Cash Officer exam

**482 questions. Every one with a worked explanation.**
Timed mock papers · OMR answer sheet · shortcut sheets · day and night modes

<br>

![Questions](https://img.shields.io/badge/questions-482-15714E?style=for-the-badge)
![Sections](https://img.shields.io/badge/sections-6-15714E?style=for-the-badge)
![Build](https://img.shields.io/badge/build_step-none-D8AC35?style=for-the-badge)
![Backend](https://img.shields.io/badge/backend-none-D8AC35?style=for-the-badge)
![Deploy](https://img.shields.io/badge/deploy-Netlify-00AD9F?style=for-the-badge&logo=netlify&logoColor=white)

<br>

![Home screen](docs/home-dark.png)

</div>

---

## What this is

A free, offline-capable practice app for the **Dutch-Bangla Bank PLC** recruitment
exam — Trainee Cash Officer, Assistant Officer and MTO all sit the same written paper.

It is a plain static website. No framework, no build step, no server, no account.
Open `index.html` and it works. Everything you do is saved in your own browser.

> **Why it is shaped this way.** DBBL does not set its own paper — it outsources to
> **IBA, University of Dhaka**, and occasionally BIBM or AUST. An IBA paper is
> aptitude-first, not memorisation-first, and sits closer to a GMAT than to a BCS
> preliminary. So the weighting here leans hard on Mathematics and English, and every
> question comes with the *method*, not just the answer.

---

## Quick start

```bash
git clone https://github.com/Sowpnil-Roy/DBBL-TCO.git
cd DBBL-TCO
open index.html          # macOS  ·  Windows: start index.html  ·  Linux: xdg-open index.html
```

That is the whole setup. If you would rather run a local server:

```bash
python3 -m http.server 8000     # then visit http://localhost:8000
```

---

## Deploy

<table>
<tr><td width="50%" valign="top">

**Drag and drop — 30 seconds**

1. Open <https://dbbl-tco-sowpnil.netlify.app/>
2. Drag this folder onto the page
3. You get a live URL immediately

Rename it under *Site configuration → Change site name*.

</td><td width="50%" valign="top">

**From Git — auto-deploys on every push**

1. Netlify → *Add new site → Import an existing project*
2. Pick this repository
3. Build command: **leave empty**
4. Publish directory: **`.`**

`netlify.toml` already handles the rest.

</td></tr>
</table>

Add a custom domain under *Domain management*. HTTPS is issued automatically —
the app needs it for offline caching to work.

---

## Screens

<table>
<tr>
<td width="50%"><img src="docs/practice.png" alt="Practice with instant explanation"><br><b>Practice</b><br><sub>Answer, and the explanation appears immediately. No waiting until the end.</sub></td>
<td width="50%"><img src="docs/mock.png" alt="Mock test with OMR answer sheet"><br><b>Mock test</b><br><sub>Live timer, OMR-style sheet. Green is answered, gold is marked for review.</sub></td>
</tr>
<tr>
<td width="50%"><img src="docs/result.png" alt="Result breakdown by section"><br><b>Result</b><br><sub>Score after negative marking, broken down by section, then a full review.</sub></td>
<td width="50%"><img src="docs/shortcuts.png" alt="Shortcut sheet"><br><b>Shortcuts</b><br><sub>One rule, one worked example. The format that survives exam pressure.</sub></td>
</tr>
<tr>
<td colspan="2" align="center"><img src="docs/home-light.png" alt="Day mode"><br><b>Day mode</b><br><sub>Follows your device setting, or switch it yourself. Reading at 2am and reading on a bus are different problems.</sub></td>
</tr>
</table>

<div align="center">
<img src="docs/mobile-home.png" width="270" alt="Mobile home">
&nbsp;&nbsp;
<img src="docs/mobile-practice.png" width="270" alt="Mobile practice">
<br><sub>Built for a phone first — that is where most of your practice will happen.</sub>
</div>

---

## The question bank

| Section | Questions | What it covers |
|---|---:|---|
| **Mathematics** | 132 | Percentage, profit & loss, interest, ratio, average, time & work, speed, algebra, geometry, probability, series |
| **English** | 98 | Synonyms, antonyms, grammar, prepositions, idioms, one-word substitution, analogy, spelling |
| **Banking & Cash** | 89 | Central bank & monetary policy, payment systems, negotiable instruments, cash department, AML, law |
| **General Knowledge** | 69 | Bangladesh, economy & institutions, international |
| **Reasoning** | 54 | Series, coding, blood relations, direction, ranking, syllogism, clocks & calendars |
| **Computer & ICT** | 40 | Fundamentals, data, networks, security |
| | **482** | |

Every question carries five options including **"None of these"** — the fifth option
is real in a DBBL paper, so it is real here.

---

## What it does

**Practice**
- By section, or drill a single topic
- Filters: *unseen only* and *my mistakes*
- Explanation appears the moment you answer
- Flag anything to your saved list
- Session summary, with a one-tap *redo just the ones I missed*

**Mock tests**
- **DBBL full paper** — 60 questions in 90 minutes, weighted like the real thing
- **Speed sprint** — 40 in 30 minutes, roughly 45 seconds a question
- **Quick drill** — 25 in 20 minutes, a daily warm-up
- Papers are drawn fresh every time, so nothing repeats
- 0.25 negative marking, toggleable
- OMR answer sheet: jump anywhere, mark for review, see what is still blank
- Timer warns at 5 minutes, turns red at 1, auto-submits at 0
- Result by section, then a full review of every question with explanations

**Study material**
- Shortcut sheets — around 85 cards, one rule and one worked example each
- Exam guide — paper structure, documented past papers, DBBL facts for the viva
- Written practice — word problems with full working, plus essay topics

**Everywhere**
- Search across all questions, options and explanations
- Day and night modes, following your device setting by default
- Works offline after the first visit
- Add it to your phone's home screen and it opens like an app

---

## Keyboard

| Key | Does |
|:--|:--|
| <kbd>1</kbd> – <kbd>5</kbd> | Choose an option |
| <kbd>Enter</kbd> / <kbd>→</kbd> | Next question |
| <kbd>←</kbd> | Previous question |
| <kbd>S</kbd> | Save the question (practice) |
| <kbd>F</kbd> | Mark for review (mock test) |

---

## Project structure

```
DBBL-TCO/
├── index.html          the shell — nav, top bar, bottom tabs
├── css/app.css         all styling, both colour modes
├── js/
│   ├── questions.js    the 482-question bank
│   ├── notes.js        shortcut sheets, written practice, essay topics
│   └── app.js          router, practice engine, mock engine, storage
├── sw.js               service worker — makes it work offline
├── manifest.json       add-to-home-screen support
├── netlify.toml        deploy config (no build, security headers, SPA redirect)
└── docs/               screenshots used by this README
```

Around 1,900 lines in total. Nothing to install, nothing to keep updated.

---

## Adding your own questions

`js/questions.js` is one array. Append an object and it appears in practice,
in search and in the mock pool immediately.

```js
{
  id: "q483",
  s:  "banking",                  // math | english | banking | gk | reasoning | ict
  t:  "Negotiable Instruments",   // any topic name — it becomes a filter by itself
  q:  "A cheque is normally valid for presentation for —",
  o:  ["1 month", "3 months", "6 months", "12 months", "None of these"],
  a:  2,                          // zero-based index of the correct option
  e:  "After six months from the date written on it a cheque is stale and the bank returns it."
}
```

Two rules worth remembering: `a` is **zero-based**, so `2` means the third option;
and `e` should teach the method rather than restate the answer. Bangla text works
anywhere — the Bengali font is already loaded.

---

## Design notes

The palette comes from the taka note and the bank counter the app is named after:
taka green, seal red and foil gold, on pale ledger paper or deep green-black.
Type is set in **Bricolage Grotesque** for the interface, **Source Serif 4** for
explanations — an explanation should read like a book, not like a form — and
**IBM Plex Mono** for timers, scores and question numbers.

The two signature elements are the **OMR bubble sheet** in the mock test, and the
**tally strip** on the home screen, which counts your progress through the bank in
five-bar gates the way notes are tallied at a counter.

---

## Your data

Everything lives in your browser's own `localStorage`. Nothing is uploaded, there
is no account, no analytics and no tracking of any kind.

That also means clearing your browser data clears your progress, and progress does
not follow you from your phone to your laptop.

---

## Before your exam

**No current affairs are included, on purpose.** Anything printed here would be
stale by the time you sit the paper. The Exam guide page lists exactly what to
track from a newspaper in the three months beforehand — Bangladesh Bank figures,
macro numbers, banking-sector figures, current office holders.

**Check the regulatory numbers.** The RTGS floor, the CTR threshold and the deposit
protection ceiling were correct when written, but they move by circular. Confirm
them against Bangladesh Bank's own publications before the exam.

**Apply on time.** Applications go through <https://app.dutchbanglabank.com/Online_Job>.
One post per candidate — duplicate applications cancel all of them.

---

<div align="center">
<sub>Built for anyone sitting the DBBL paper.<br>Fork it, add your own questions, share it with your batch.</sub>
</div>

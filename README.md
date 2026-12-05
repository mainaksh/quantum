# The Quantum Processor

### From Noisy Qubits to Fault-Tolerant Machines

**Mainaksh NP Singh**
M.Tech, National University of Singapore · B.Tech, National Institute of Technology, Hamirpur (HP)

A complete book on how a quantum processor is built, from today's noisy machines (NISQ) to fault-tolerant quantum computing (FTQC), and on what such machines will be used for. It is published as a website of 39 self-contained pages and is being prepared as a hardbound edition.

> **Copyright © 2026 Mainaksh NP Singh. All rights reserved.**
> This repository is **not** open source. See [Copyright and licence](#copyright-and-licence).

---

## Contents of this README

- [About the book](#about-the-book)
- [Read it](#read-it)
- [Table of contents](#table-of-contents)
- [The book in numbers](#the-book-in-numbers)
- [How each chapter is written](#how-each-chapter-is-written)
- [Repository layout](#repository-layout)
- [Building the site](#building-the-site)
- [Publishing the site](#publishing-the-site)
- [Copy deterrence, and its limits](#copy-deterrence-and-its-limits)
- [Accuracy and review status](#accuracy-and-review-status)
- [Reporting an error](#reporting-an-error)
- [How to cite](#how-to-cite)
- [Copyright and licence](#copyright-and-licence)
- [Contact](#contact)

---

## About the book

The book answers one question in order: **how do you build a machine that computes with quantum mechanics, and what is it for?**

It starts from the limits of classical computers and the rules of quantum mechanics, goes through every major kind of physical qubit, explains how today's noisy processors are assembled and measured, and then spends its central third on the subject that decides whether the technology works at all: quantum error correction and fault tolerance. The last part examines the applications, chapter by chapter, with the same question each time: what is proven, what is hoped for, and what it would cost.

It is written for two readers at once:

- **A general reader** with no physics or mathematics beyond school level. Every idea is first explained in plain words.
- **A technical reader** who wants the precise statement, the equations and the original sources. These are in clearly marked boxes that the general reader can skip.

The edition date is **November 2026**. Statements about the state of hardware are dated, and roadmaps are labelled as the intentions of the organisations that published them.

## Read it

| Where | Link |
|---|---|
| Online | `https://<your-domain-or-github-pages-address>/` |
| Start page | [`index.html`](index.html) |
| First chapter | [`chapter-01.html`](chapter-01.html) |

Replace the first link with the address of the published site.

Each page is a single HTML file with its styles, scripts and figures inside it. There are no external fonts, images, libraries or trackers, so a page works offline once loaded and makes no third-party requests.

## Table of contents

### Part I: Why a quantum computer

| # | Chapter | Words |
|---|---|---|
| 1 | The limits of the classical machine | 7,693 |
| 2 | The quantum rules | 9,334 |
| 3 | The qubit | 8,029 |
| 4 | Gates, circuits and computation | 10,484 |

### Part II: The physical qubit

| # | Chapter | Words |
|---|---|---|
| 5 | What makes a good qubit | 8,016 |
| 6 | Superconducting circuits | 9,411 |
| 7 | Trapped ions | 7,361 |
| 8 | Neutral atoms | 7,115 |
| 9 | Photons | 7,264 |
| 10 | Spins in solids | 10,327 |
| 11 | Topological qubits | 13,234 |
| 12 | The platforms compared | 12,691 |

### Part III: Building the NISQ processor

| # | Chapter | Words |
|---|---|---|
| 13 | Anatomy of a quantum computer | 15,080 |
| 14 | Measuring a noisy machine | 14,497 |
| 15 | The NISQ era | 15,246 |
| 16 | Algorithms without error correction | 14,728 |

### Part IV: Error correction

| # | Chapter | Words |
|---|---|---|
| 17 | How quantum errors can be corrected at all | 14,555 |
| 18 | The threshold theorem | 13,730 |
| 19 | The surface code | 13,247 |
| 20 | Beyond the surface code | 14,370 |
| 21 | Decoding in real time | 14,452 |

### Part V: The fault-tolerant machine

| # | Chapter | Words |
|---|---|---|
| 22 | Logical gates | 14,465 |
| 23 | Magic states | 13,616 |
| 24 | Architecture of a fault-tolerant computer | 13,357 |
| 25 | Counting the cost: resource estimation | 13,785 |
| 26 | From NISQ to FTQC: the transition | 14,168 |

### Part VI: Algorithms and real-world applications

| # | Chapter | Words |
|---|---|---|
| 27 | The algorithmic toolbox | 13,859 |
| 28 | Chemistry, materials and medicine | 14,341 |
| 29 | Cryptography and security | 14,276 |
| 30 | Optimisation, machine learning and finance | 14,123 |
| 31 | Physics, sensing and networks | 14,393 |

### Part VII: The road ahead

| # | Chapter | Words |
|---|---|---|
| 32 | What comes next | 14,686 |

### Back matter

| Page | Title | What it holds |
|---|---|---|
| [Appendix A](appendix-a.html) | Mathematics primer | Complex numbers, vectors, matrices, tensor products, probability, logarithms, modular arithmetic; nine worked examples |
| [Appendix B](appendix-b.html) | Dirac notation and the postulates | The four postulates of quantum mechanics with a worked example of each; no-cloning, Bell's inequality, density matrices, the Pauli algebra |
| [Appendix C](appendix-c.html) | Reference tables | Constants and scales, gates, noise, codes, logical operations, hardware parameters as of late 2026 |
| [Appendix D](appendix-d.html) | Timeline | 111 dated events from 1900 to November 2026, each linked to its chapter |
| [Glossary](glossary.html) | Every term, defined once | 325 terms and 30 abbreviations, each with the chapter that explains it |
| [References](references.html) | Sources by chapter | All 850 numbered source entries, numbered as in each chapter |

## The book in numbers

| | |
|---|---|
| Pages on the site | 39 (index, 32 chapters, 4 appendices, glossary, references) |
| Parts | 7 |
| Chapters | 32 |
| Numbered sections | 164 |
| Numbered sub-sections | 611 |
| Words in the chapters | about 396,000 |
| Figures in the chapters | 483, all drawn as inline SVG |
| Tables in the chapters | 642 |
| Numbered source entries | 850 (833 in the chapters, 17 in the appendices) |
| Glossary entries | 325 |
| Edition date | November 2026 |

## How each chapter is written

Every chapter follows the same plan, so a reader always knows where they are.

1. **An opening story**, then the question the chapter answers.
2. **Numbered sections and sub-sections**, written as continuous prose.
3. **Three layers of explanation**, visually distinct:
   - **In plain words**: the idea with no mathematics.
   - **The main text**: the precise statement.
   - **The mathematics**: the equations, for those who want them.
4. **Honest labels**: boxes that say what is established, what is claimed and what is only intended.
5. **Figures and tables**. Tables marked "Computed for this book" are generated by code when the page is built, with checks that fail the build if a number is wrong.
6. **A vocabulary table** (from Chapter 17 onward), **the chapter in brief**, and the problem the next chapter must solve.
7. **Sources**, numbered, with a small raised number in the text at each claim.
8. **The copyright notice** and the author's address.

## Repository layout

```
.
├── index.html                 Contents page (built)
├── chapter-01.html … chapter-32.html   The chapters (built)
├── appendix-a.html … appendix-d.html   The appendices (built)
├── glossary.html              Glossary (built)
├── references.html            Sources by chapter (built)
│
├── ch01.py … ch32.py          One source script per chapter: text, figures, computed tables, checks
├── appA.py … appD.py          Sources of the appendices
├── glossary.py                Builds the glossary from the chapters' vocabulary tables
├── references.py              Builds the references page from the chapters' source lists
├── build_index.py             Builds index.html by reading the headings of every chapter
├── index.template.html        Template for the contents page
│
├── site_shell.py              Shared page shell: layout, styles, navigation, footer
├── back_shell.py              The same shell adapted for the back matter
├── protect.py                 The copy-deterrent layer added to every page
│
├── robots.txt                 Crawler rules
├── _headers                   Security headers for Netlify and Cloudflare Pages
├── .htaccess                  The same headers for Apache
└── README.md
```

The `.html` files are generated. **Edit the `.py` sources, never the HTML**: the next build overwrites it.

## Building the site

### Requirements

- Python 3.10 or later
- NumPy

```bash
pip install numpy
```

Nothing else is needed. There is no build system, bundler or template engine.

### Build one page

```bash
python3 ch19.py          # writes chapter-19.html
```

Each script prints its word, figure and table counts and stops with an error if one of its built-in checks fails.

### Build everything

The order matters, because the back matter reads the built chapters.

```bash
# 1. the chapters
for n in $(seq -w 1 32); do python3 ch$n.py || break; done

# 2. the back matter (reads the chapter HTML)
python3 appA.py && python3 appB.py && python3 appC.py && python3 appD.py
python3 glossary.py
python3 references.py

# 3. the contents page (reads every chapter's headings)
python3 build_index.py
```

### What depends on what

| If you change… | Rebuild… |
|---|---|
| The text of one chapter | That chapter, then `appC.py`, `appD.py`, `glossary.py`, `references.py`, `build_index.py` |
| A heading or box title | The chapter, then `build_index.py` |
| A table that Appendix C or D borrows | The chapter, then `appC.py` or `appD.py` |
| A vocabulary table | The chapter, then `glossary.py` |
| A source entry | The chapter, then `references.py` |
| `site_shell.py` or `protect.py` | Everything |
| `ch20.py` | Everything: the other scripts take their figure helpers from it |

### Conventions in the sources

- British spelling; "per cent"; "stabilizer" and "randomized benchmarking" as in the literature.
- Figures are SVG strings built in Python, using the CSS variables of the shell so that they follow light and dark mode.
- Tables and figures are numbered automatically at build time from `{{T:key}}` and `{{F:key}}` placeholders.
- Every source entry must be cited at least once in the text.

## Publishing the site

The site is plain static files. Upload the `.html` files and the three server files to any static host.

| Host | Notes |
|---|---|
| **Netlify, Cloudflare Pages** | Reads `_headers`, so the security headers apply |
| **Apache hosting** | Reads `.htaccess` |
| **GitHub Pages** | Works, but ignores both `_headers` and `.htaccess`, so the framing and caching headers are not applied |

**Before making this repository public, read the next section.**

## Copy deterrence, and its limits

Every page carries a layer, defined once in `protect.py`, that blocks the ordinary ways of copying:

- text selection, copy and cut (the clipboard receives only the copyright notice);
- the right-click menu;
- the keyboard shortcuts for save, print, view-source and developer tools;
- printing and "Save as PDF", which produce a single page with the copyright notice;
- dragging figures out of the page;
- a faint repeating copyright watermark, so that screenshots carry the author's name.

`robots.txt` refuses AI-training and archiving crawlers while allowing ordinary search engines. `_headers` and `.htaccess` stop other sites embedding the pages in a frame.

**What this does not do.** These measures stop casual copying. They cannot stop a determined person: anything a browser can display can be captured by a screenshot, by the browser's own menus, by switching JavaScript off, or by fetching the file directly. `robots.txt` is a request that well-behaved crawlers honour, not a lock.

**A public repository cancels the deterrent.** Anyone can download a public GitHub repository in full, including these source scripts and every HTML file, without ever opening a protected page. If keeping the text from being copied matters:

- keep this repository **private**, and deploy from it to a static host; or
- publish a separate public repository that contains only what you are content to give away.

The real protection is legal: the copyright notice on every page and the dated record of publication.

To change or remove the layer, edit `protect.py` and rebuild everything.

## Accuracy and review status

The aim is a book that is accurate and says plainly where it is not certain. No book of this size on a field moving this fast can promise to be free of error, and this one does not.

**What has been done**

- Every factual claim about hardware and results carries a numbered source.
- Computed tables and figures are produced by code with built-in checks.
- An internal audit in November 2026 verified all 1,569 references to sections, tables and figures, compared repeated numbers and dates across chapters, and corrected 37 wrong chapter cross-references.
- The glossary, reference tables and references page are generated from the chapters, so they cannot disagree with them.

**What has not been done**

- **Independent specialist review is still pending.** The book has not yet been read by subject experts. Parts IV and V, on error correction and fault tolerance, need it most.
- Many results of 2025 and 2026 rest on preprints or company announcements that had not been peer-reviewed at the edition date. The chapters say which.
- Volume and page numbers in the source lists should be checked against publishers' records before the printed edition.
- The tables of hardware performance (Chapters 12, 26, 29 and 32, and Appendix C, sections C.6 and C.7) are a record of late 2026 and will age.

**Known inconsistency**

- Chapters 1 to 19 write "billion"; Chapters 20 to 32 write "thousand million". One convention will be chosen before print.

## Reporting an error

Corrections are welcome and will be acknowledged.

Write to **mainaksh@u.nus.edu** with:

1. the page and section number (for example, Chapter 19, section 19.3.2);
2. the sentence or table entry in question;
3. what you believe is correct, with a source if you have one.

If this repository is public, you may also open an issue with the same three items. Please do not open pull requests that reproduce passages of the book.

## How to cite

> Mainaksh NP Singh, *The Quantum Processor: From Noisy Qubits to Fault-Tolerant Machines* (edition of November 2026).

```bibtex
@book{singh2026quantumprocessor,
  author  = {Singh, Mainaksh NP},
  title   = {The Quantum Processor: From Noisy Qubits to Fault-Tolerant Machines},
  year    = {2026},
  edition = {Edition of November 2026},
  note    = {Online edition}
}
```

Add the address of the published site to the `note` field once it is live.

## Copyright and licence

**Copyright © 2026 Mainaksh NP Singh. All rights reserved.**

This is a copyrighted book. It is **not** released under an open-source or Creative Commons licence, and the presence of the files in a repository grants no licence to use them.

Without the author's written permission you may not:

- copy, reproduce, republish, translate or redistribute the text, figures or tables, in whole or in part;
- host a copy or mirror of the site;
- use the content to train, fine-tune or evaluate machine-learning models;
- sell or commercially exploit the content in any form.

You may read the book online for personal study, link to any page, and quote short passages with attribution for the purposes of review, criticism or scholarship, as the law of your country allows.

The source scripts (`*.py`) contain the full text of the book and are covered by the same copyright.

For permissions, write to the address below.

## Contact

**Mainaksh NP Singh**
Permissions, corrections and correspondence: **mainaksh@u.nus.edu**

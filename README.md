# GroupDNA — your WhatsApp group chat, decoded

**Spotify Wrapped, but for your friend group.** A behavioural analytics report built from a raw WhatsApp chat export, using nothing but Python fundamentals and NumPy.

*The Unlox Academy · Week 1 Industry-Graded Minor Project*
Ishtiaq Hussain · Roll No. 160924750066 · Unlox Data Analytics

---

## The output

<!-- Replace with your own screenshot. Put the image file in the repo (e.g. screenshots/report.png)
     and update the path below. This screenshot is the single most important thing in this README. -->

![GroupDNA report](screenshots/report.png)

---

## What it does

It reads a raw WhatsApp `.txt` export, parses every line, and prints a formatted analytics report about the group. No spreadsheet, no dashboard, no plotting library — just a terminal report that fits in one screenshot.

The report answers: who dominates the conversation, when the group is actually alive, what words it is collectively obsessed with, who replies fastest, who vanishes for weeks at a time, and what personality archetype each member has earned.

**Eight sections:**

| Section | What it surfaces |
|---|---|
| Chat parser | 3,174 real messages separated from system lines, media stubs, deleted placeholders and multi-line continuations |
| Group overview | Message counts per person, date range, average words per message |
| Busiest day & hour | The single loudest day, and the hour the group peaks |
| Activity heatmap | A 6×24 NumPy matrix rendered as text art, scaled per person |
| Top words | Group-wide favourites plus a top-5 per member |
| Response patterns | Average reply speed, fastest and slowest repliers |
| Silent streaks | Longest run of consecutive days each person went quiet |
| Personality archetypes | One exclusive archetype per member, from nine detection rules |

---

## The constraint

This is the point of the project. Everything above is built with **Python fundamentals and NumPy only**. There are exactly two imports in the notebook.

| Used | Deliberately not used |
|---|---|
| `open()` and file reading | **pandas** — the file is read with `open()` |
| Lists, tuples, sets, dictionaries | **matplotlib / seaborn / plotly** — every visual is text characters |
| Loops, conditionals, functions | **collections.Counter** — counting is a `dict.get()` loop |
| f-strings, `%` formatting, string methods | **collections.defaultdict** — plain dicts with `.get()` |
| `sorted(key=, reverse=)`, `max(key=)` | **re (regex)** — all pattern matching uses string methods |
| **NumPy** — the 6×24 activity matrix | any prebuilt WhatsApp analyzer library |
| `datetime.strptime`, `timedelta` | **scikit-learn / nltk** or any ML/NLP library |

Anyone can throw libraries at this problem. The interesting version is doing it with restraint — writing your own counter, your own tokenizer, your own date validator, and rendering charts out of block characters.

---

## A few things worth pointing out

**The heatmap is real NumPy.** `np.zeros((6, 24), dtype=int)`, incremented by integer indexing, with `np.concatenate` slicing used to pull out the 23:00–04:59 window for night-owl detection. The notebook prints a `grid.sum() == len(messages)` check so the matrix can be verified against the parsed count.

**Archetype scores are normalised before they are compared.** The raw metrics live on wildly different scales — a burst average of 4.5, an all-caps rate of 63%, a word average of 57. Picking "the archetype somebody scores highest on" is meaningless until every score is divided by its own threshold. That normalisation is also what produces an honest tie-break: one member genuinely clears both *Group Mom* and *Question Master*, and the normalised confidence decides which one she keeps. Assignment is exclusive on both sides — one archetype per person, one person per archetype.

**Reply times use a one-hour window.** Without it, the metric measures sleep schedules rather than responsiveness: the group's night owl looked like its slowest replier purely because his first message of the night lands hours after everyone else's last one. A gap longer than an hour is a new conversation starting, not somebody replying slowly.

**A ninth archetype.** *The Midnight Philosopher* — existential vocabulary, but only after 23:00. The Night Owl rule only asks *when* somebody is awake; this one asks what the hour does to them.

**A note on the dataset.** The project brief's sample output lists 14 April 2024 (84 messages) as the busiest day. Recomputed directly from `hostel_bois.txt`, the answer is 4 May 2024 (76 messages), and the peak hour bucket is 18:00 rather than 17:00. Every archetype assignment and per-person pattern matches the brief exactly, so this appears to be a stale sample rather than a parsing error. It is flagged in the notebook rather than quietly worked around.

---

## Running it

**In Google Colab (recommended)**

1. Open the notebook in Colab.
2. Click the folder icon in the left sidebar and upload `hostel_bois.txt`.
3. Set `DATA_FILE = "/content/hostel_bois.txt"` in the configuration cell.
4. `Runtime → Run all`.

**Locally**

```bash
git clone <your-repo-url>
cd groupdna
pip install numpy notebook
jupyter notebook GroupDNA_Ishtiaq_160924750066.ipynb
```

Keep `hostel_bois.txt` next to the notebook and run all cells top to bottom. NumPy is the only dependency.

**On your own chat.** Export a WhatsApp group (⋮ → More → Export chat → Without media), save it as `my_chat.txt`, point `DATA_FILE` at it, and re-run. Ask your group first, and never commit the export — the analysis is yours, the chat is theirs.

---

## Repository contents

```
├── GroupDNA_Ishtiaq_160924750066.ipynb   # the project — 23 cells, runs top to bottom
├── hostel_bois.txt                        # the provided dataset (3,177 lines, 60 days)
├── screenshots/report.png                 # the output
└── README.md
```

---

## Build log

| Day | Work |
|---|---|
| 1 | File reading and the parser. All five export edge cases, checkpoint at 3,174 messages. |
| 2 | Group overview, per-person counts, word averages. |
| 3 | Tokenizer, stop-word list, group-wide and per-person top words. |
| 4 | The NumPy heatmap and its block-character renderer. |
| 5 | Datetime parsing, reply times, silent-streak detection. |
| 6 | Nine archetype detection rules, score normalisation, exclusive assignment. |
| 7 | Report formatting, edge-case tests (empty file, single participant), README, submission. |

---

## What I would tell an interviewer about this

I wrote a parser that handles five different edge cases in the WhatsApp export format, built a 6×24 activity matrix in NumPy to detect behavioural patterns, and designed nine quantitative rules that assign each participant a personality archetype — with a normalisation step so scores on different scales could be compared fairly, and an exclusive assignment pass to resolve collisions.

All of it without pandas, without matplotlib, without regex. Read the code and see how.

---

*Built for The Unlox Academy · Week 1 Minor Project*

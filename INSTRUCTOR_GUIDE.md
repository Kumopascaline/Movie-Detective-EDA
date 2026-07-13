# 👨‍🏫 Instructor Guide — Movie Data Detective
### 3h30m Hands-On Python/Data Science Intro for Absolute Beginners

---

## Files You Need
| File | Purpose |
|---|---|
| `movie_data_detective_slides.pptx` | Project on screen for framing/transitions |
| `movies.csv` | The dataset — give to each student |
| `movie_data_detective.ipynb` | The notebook students build in, step by step |
| `SETUP_GUIDE.md` | Send to students the day BEFORE class |

**Before class:** Confirm everyone completed setup. If 1-2 people didn't, pair them with a neighbor rather than losing class time.

---

## Timing Overview (3h30m total)

| Time | Block | Slide / Notebook Section |
|---|---|---|
| 0:00–0:25 | Welcome, why this matters, meet the data | Slides 1–4 |
| 0:25–1:00 | Python/Pandas basics (Parts 1–3 of notebook) | Notebook Parts 1-3 |
| 1:00–1:10 | ☕ Break | — |
| 1:10–2:00 | Filtering & Grouping (Parts 4–5) | Notebook Parts 4-5 |
| 2:00–2:10 | ☕ Break | — |
| 2:10–3:00 | Visualization — The Big Reveal (Parts 6–8) | Notebook Parts 6-8, Slide 6 |
| 3:00–3:30 | Wrap-up, challenge, Q&A | Notebook Part 9, Slide 7 |

**Pacing tip:** Visualization is the emotional payoff — protect that time. If you're running behind, trim Part 4 (filtering) practice reps rather than cutting charts short.

---

## Block-by-Block Notes

### Block 1 — Welcome & Framing (25 min)
- Open with Slide 6 (the "Big Question") EARLY as a teaser if energy is low — tell them "by 2:30pm today, you will answer this yourselves with code."
- Use Slide 2 (Why This Matters) to connect to THEIR job search — mention that "data analyst," "junior data scientist" job postings all list pandas + visualization as requirements.
- Walk through Slide 4 (the dataset) so they know what they're about to touch.

### Block 2 — Python & Pandas Basics (35 min)
- This is their first time writing code. **Go slow here.** Narrate every keystroke the first 2-3 times.
- Common beginner confusion points:
  - Forgetting `Shift+Enter` and clicking elsewhere instead
  - Indentation/typo errors — totally normal, model how to read an error message calmly
  - Confusing `=` (assignment) with `==` (comparison) — will come up in Part 4
- Let them struggle for ~30 seconds before helping. Building tolerance for small errors is part of the lesson.

### Block 3 — Filtering & Grouping (50 min)
- This is the most "mental model shifting" part. Pause after the first `groupby()` example and ask: **"What do you think this line is doing, in plain English?"** Get 2-3 students to answer before moving on.
- The "🧪 YOUR TURN" cells are deliberately placed here — don't skip them, this is where retention happens.
- If a group finishes early, challenge them: "Can you find the average rating for movies directed by women vs men?"

### Block 4 — Visualization: The Big Reveal (50 min)
- This is the **wow moment.** The revenue chart (Action/Sci-Fi look biggest) sets up a "twist" — then the ROI chart flips the story (Horror wins).
- **Pause and let it land.** Ask: "Which genre would YOU invest in if you were a studio executive?" before revealing the ROI chart's implications.
- The scatter plot (budget vs rating) usually gets a reaction — there's no strong correlation, which surprises people who assume "more money = better movie."

### Block 5 — Wrap-Up (30 min)
- Have 2-3 students share one insight they found.
- Assign the homework challenge (in the notebook) as optional but encouraged.
- End with the career angle: this exact workflow (load → explore → filter → group → visualize) is literally the day-to-day job. They did real work today.

---

## Anticipated Questions & Quick Answers

**"Do I need to memorize all this code?"**
No — professionals google syntax constantly. What matters is understanding the *workflow* and what each step is *for*.

**"Is Python hard to learn after today?"**
It gets easier with repetition. Recommend they redo this exact notebook on their own within 48 hours — that repetition cements it more than moving to new material.

**"What's the difference between Data Science, Data Analytics, and Machine Learning?"**
Quick framing: Analytics = understanding what happened. Data Science = broader, includes prediction. Machine Learning = a tool data scientists use to predict/automate. Today was mostly analytics with a taste of the data science mindset.

**"Why pandas instead of just Excel?"**
Excel breaks down past ~1 million rows and is slow/manual for repeated analysis. Pandas scripts are reusable, fast, and auditable — you can rerun the exact same analysis on new data in seconds.

---

## Energy Management Tips
- Stand near the back occasionally during coding time — students focus differently when not directly watched.
- Music during the 2 breaks (something upbeat, low volume) keeps energy from crashing.
- If the room feels lost after a step, do a "thumbs up / thumbs sideways / thumbs down" check rather than asking "any questions?" (which people often don't answer honestly in a group).

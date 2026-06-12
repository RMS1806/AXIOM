# ⚛️ AXIOM — The Universe That Runs On Your Mistakes

**DSH Hacks V1 submission · Theme: AI × STEM Education**

> Every tutoring app on Earth corrects the student. AXIOM does the opposite:
> it **compiles the student's misconception into the laws of physics**, runs that
> universe live beside a ghost of reality, and lets the wrong idea break in front
> of their eyes.

---

## 🚀 Run it

No build. No install. No account. No internet required.

```
open index.html        (double-click it — that's the whole deployment)
```

Or serve it: `python -m http.server --directory .` and open `localhost:8000`.

## 💡 The problem

Physics-education research (Halloun & Hestenes' *Force Concept Inventory*, 1985→today)
established something uncomfortable: students don't fail physics because they know
*nothing* — they fail because they arrive with a **coherent wrong physics**
(Aristotle's "heavier falls faster", medieval impetus theory) and **lectures don't
dislodge it**. Students pass exams and keep the misconception. Telling people the
right answer demonstrably doesn't work; what works is *predict → observe → explain*
confrontation with evidence. Almost no ed-tech is built around this finding.

## 🔬 What AXIOM does

| Piece | What happens |
|---|---|
| **⚖️ The Law Forge** | The student picks a belief card ("a cannonball flies straight until its force runs out") or bends law sliders directly — mass-dependent gravity `a = g·mᵞ`, impetus drain, gravity exponent `F = GMm/rᵝ`, drag. AXIOM makes the belief **true**. |
| **👻 The Ghost** | Every experiment runs in **two universes at once** — the student's (solid orange) and reality (dashed teal ghost) — same initial conditions, one shared integrator, two law-sets. A live *Reality Divergence* meter quantifies how wrong the belief is, in metres. |
| **🔮 Forced prediction** | You cannot press RUN until you commit to a prediction. Predictions are graded against *reality*, not against your universe, and logged forever in the Lab Notebook. This is the predict–observe–explain cycle from the research, enforced by UI. |
| **🧠 ECHO, the misconception engine** | A fully **offline** AI layer maps the student's position in "law space" to documented historical misconceptions (Aristotelian gravity, Buridan's impetus, non-inverse-square gravity ↔ Bertrand's theorem) and responds **only Socratically** — questions and evidence, never the answer first. |
| **🤖 Claude deep mode (optional)** | Paste an Anthropic API key and ECHO upgrades: it reads the student's *free-text explanations*, diagnoses the physical intuition behind their words, and answers with one pointed Socratic question. Key stays in localStorage; app is 100% functional without it. |
| **🛰️ Anomaly Files** | The inverse game: five universes where a law is *secretly* corrupted and the Forge is sealed. The student must design experiments, compare against the ghost, and file a diagnosis — i.e., actually do science. (This is the loop that found Neptune and broke Newton at Mercury.) |
| **📓 Lab Notebook** | Auto-kept, persistent record of every prediction vs. reality — a measurable trace of the student's intuition improving. |

## 🧪 The physics is real

- One symplectic-style integrator, two parameter sets — *your* universe is not a canned animation, it's the same solver with your constants.
- Orbits use a falloff-normalized central force `a(r) = GM/r₀² · (r₀/r)^β` so changing β isolates exactly the concept being taught; β≠2 produces genuine precessing rosettes (Bertrand's theorem) — the same signature that made Mercury famous.
- Impetus mode reproduces the classic "cartoon physics" trajectory that ~80% of first-year students draw.

## ♿ Accessibility & reach

Single HTML file (~35 KB), zero dependencies, runs offline on any school Chromebook
or shared phone, keyboard operable (`Space` run, `R` reset, `1–3` scenarios),
`prefers-reduced-motion` respected, no login, no data leaves the device.

## 🗂 Files

- `index.html` — the entire application (engine, AI layer, UI)
- `../Project_Description.pdf` — one-page summary (submission requirement)
- `../Code.pdf` — full source as PDF (submission requirement)
- `../DEMO_VIDEO_SCRIPT.md` — shot-by-shot script for the demo video

## 🧭 Why this isn't another AI-tutor wrapper

AXIOM's core insight is *pedagogical inversion*: the AI's job is not to be right —
it's to make the student's wrongness **executable**. The simulation is the argument;
the AI only asks the question that makes the evidence undeniable. The optional LLM
is the cherry, not the cake: every feature above works on a school computer with
no internet, no API key, and no account.

---
*Built for DSH Hacks V1 (DeltaForge Hacks × NextHorizon × STEMise), 2026.*

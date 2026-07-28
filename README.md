# counselling_list_maker
COUNSELLING DEMO LIST MAKER

# 📋 Counselling Options List — Preference Planner for CAP / JoSAA / NEET & More

A simple, mobile-friendly web app to plan and organize your college/institute preference list before filling out **any** official counselling option form — engineering, medical, or otherwise. Runs entirely in your browser — no login, no backend, no data sent anywhere.

**Live app:** _add your GitHub Pages link here after hosting, e.g._ `https://yourusername.github.io/college-list/`

---

## What this is

Almost every admission counselling process works the same way: you get a rank/percentile/score, official cutoff data is published, and you must submit an **option/preference form** ranking institutes + courses in the order you want them. This tool is a **digital notepad** to help you build, sort, and refine that list beforehand — for **any** counselling body. It does **not** connect to or submit anything to any official portal — it's purely for your own planning.

### Works for counselling processes such as:

| Exam / Counselling | Typically used for |
|---|---|
| **MHT-CET — CAP** | Engineering / Pharmacy admissions in Maharashtra |
| **JoSAA** | IITs, NITs, IIITs, GFTIs (via JEE Main / JEE Advanced) |
| **CSAB** | Leftover NIT/IIIT/GFTI seats after JoSAA rounds |
| **NEET-UG — MCC (AIQ)** | MBBS/BDS All-India Quota seats |
| **NEET-UG — State counselling** | MBBS/BDS state quota seats (state-specific bodies) |
| **NEET-PG / INI-CET** | Postgraduate medical admissions |
| **State CET counselling** (other states) | Engineering/pharmacy/other professional courses |
| **Any other rank-based counselling** | Law (CLAT), management, polytechnic, etc. |

The fields (Code, Name, Branch/Course, Cutoff) are generic enough to relabel in your head for any of these — e.g. for JoSAA, "Code" = institute code, "Branch" = course/branch, "Cutoff" = closing rank; for NEET, "Cutoff" = closing rank/marks.

## Features

- 📱 Mobile-friendly — table becomes stacked cards on small screens
- ➕ Add records: Code, Institute/College Name, Branch/Course, Cutoff
- ✏️ Edit any record inline
- 🗑️ Remove individual records, or clear the whole list
- ↕️ Sort by cutoff (ascending / descending) or return to your custom order
- ☰ Drag-style ▲▼ buttons to manually reorder your preference list
- ⬇️ Download a PDF directly (usually saves straight to your phone's Downloads folder)
- 🖨️ Print / save as PDF via the browser's print dialog

## How to use (for any counselling)

1. **Gather your data** — get institute code, name, branch/course, and last year's (or current round's) cutoff/closing rank from the official counselling authority's cutoff data.
2. **Add records** — fill the form fields and tap "+ Add to List" for each option you're considering.
3. **Check cutoffs** — sort by cutoff/rank to see which options are easier/harder relative to your own rank/percentile/score.
4. **Set your preference order** — switch to "Original Order," then use ▲▼ to arrange options in the order you actually want them (most preferred first).
5. **Edit or remove** as needed.
6. **Download the PDF** to keep a copy for reference.
7. **Manually enter this same order into the official counselling portal** (JoSAA, MCC, CAP, or whichever applies) — this tool does not submit on your behalf.

## Important notes

- This is a **planning aid only**, independent of and not affiliated with any counselling authority (CET Cell, JoSAA, MCC, or any other).
- Cutoffs entered here are for personal reference and comparison only — actual cutoffs/closing ranks change every year and every round.
- List data may be stored only in your browser's memory/local storage depending on version — **download or print your list before closing the tab** so you don't lose it.
- Each device/browser keeps its own separate list; it does not sync across devices.
- Always cross-check and submit your final choices only on the respective **official portal** (e.g. josaa.nic.in, mcc.nic.in, cetcell.mahacet.org, or your state's official site).

## Hosting this yourself

This is a single static HTML file (`index.html`). To host your own copy for free:

1. Create a public GitHub repository.
2. Upload the HTML file and rename it to `index.html`.
3. Go to **Settings → Pages**, set source to branch `main`, folder `/(root)`, and save.
4. Your live link will appear at `https://yourusername.github.io/repo-name/`.

## Disclaimer

This project is an independent, unofficial tool and is not affiliated with, endorsed by, or connected to JoSAA, the Medical Counselling Committee (MCC), the State CET Cell / DTE Maharashtra, or any other official counselling authority. Always cross-check your final submission on the relevant official portal.

# 3870 LF477 Template Pre-Check — Project Handoff

## What This Is

A single-page browser tool that pre-checks iRadimed 3870 pump drug library templates (LF477 format) before they go to formal validation. Pharmacists submit Excel templates; this tool catches common errors so they can fix them before the real validation process.

**Live file:** `LF477_Checker.html`  
**Stack:** Pure static HTML — no build step, no dependencies beyond one CDN script (SheetJS for Excel parsing).

---

## Deploying to Vercel

This is a **static site** — one HTML file. Vercel hosts it with zero config.

### Quickest path

1. Create a GitHub repo and push this folder to it.
2. Import the repo into Vercel (vercel.com → Add New → Project).
3. Set **Framework Preset** to `Other` (no framework).
4. Set **Output Directory** to `.` (root) — or move `LF477_Checker.html` to a `public/` folder and set output to `public`.
5. Deploy. Vercel serves `LF477_Checker.html` at the root URL.

### Optional: rename to `index.html`

Vercel serves `index.html` automatically at `/`. Rename `LF477_Checker.html` → `index.html` so users hit the tool directly at `https://your-project.vercel.app/` with no filename in the URL.

### Optional `vercel.json` (only needed if you keep the long filename)

```json
{
  "rewrites": [
    { "source": "/", "destination": "/LF477_Checker.html" }
  ]
}
```

---

## File Structure

```
3870 Template Checker/
├── LF477_Checker.html    ← the entire app (HTML + CSS + JS, self-contained)
├── CLAUDE.md             ← this file
└── vercel.json           ← optional, only if not renaming to index.html
```

---

## How the App Works

User drops an `.xlsx` LF477 template onto the page → clicks **Run Pre-Check** → results appear grouped by rule.

**External dependency:** SheetJS 0.18.5 loaded from `cdnjs.cloudflare.com`. No other network calls. File parsing happens entirely in the browser — nothing is uploaded to a server.

### Template format assumed

The tool expects the standard iRadimed LF477 Excel layout:
- **Rows 1–3:** Headers (skipped)
- **Row 4+:** Drug entries
- **Multiple sheets** supported (one sheet per care area, or multiple care areas per sheet via column B)

### Column map (0-based indices used in JS)

| Col | Letter | Field |
|-----|--------|-------|
| 1 | B | Care Area |
| 2 | C | Drug Name |
| 3 | D | Dosing Name |
| 4–7 | E–H | Concentration fields (Conc Unit, Conc Amount, Diluent Unit, Diluent Amount) |
| 8 | I | Primary Dose Unit |
| 9 | J | Primary Initial Dose |
| 10 | K | Primary Upper Hard |
| 11 | L | Primary Lower Hard |
| 12 | M | Primary Upper Soft |
| 13 | N | Primary Lower Soft |
| 14–18 | O–S | Primary Time limits |
| 19 | T | Bolus Dose Unit |
| 20–24 | U–Y | Bolus dose limits (Initial, UH, LH, US, LS) |
| 25–29 | Z–AD | Bolus Time limits |
| 30 | AE | Loading Dose Unit |
| 31–35 | AF–AJ | Loading dose limits |
| 36–40 | AK–AO | Loading Time limits |
| 41–44 | AP–AS | Weight limits (UH, LH, US, LS) |
| 45 | AT | KVO Mode |
| 46 | AU | KVO Rate (mL/hr) |
| 47 | AV | Quick Recall (optional — checked only if column exists) |

---

## Wrong-template guard (3860+ / LF173 detection)

On upload, `processFile` runs `looksLike3860(workbook)` before enabling the Run button. A 3870 (LF477)
template always has a **"Care Area"** header; a 3860+ (LF173) template has none and instead uses **"DOSE
UNITS"** and **"Max Hard Limit"** column headers (header band around row 8, sheet usually named "DERS").
The detector scans only the first ~15 rows and returns true when there is **no "care area"** AND both
"dose units" and "max hard" appear. If true, a red banner tells the user this looks like a 3860+ template
and links them to **https://ders-3860-precheck.vercel.app/**, the Run button is hidden, and prior results
are cleared (they can't run the wrong file here). The `!hasCareArea` guard makes a false positive on a real
3870 effectively impossible. **Calibration:** across the real libraries — **0/195** 3870 files misflagged,
**1330/1339** 3860 files detected (the ~9 not detected either carry a Care Area header themselves — hybrid/
ambiguous, correctly abstained — or are blank/non-template files like "Copy of Book1" or a serial-number
list). Deliberately conservative: better to let an oddball file through to normal checking than to ever
block a valid 3870.

## Rules Implemented

> **In-app "Rules reference" panel.** The header has a *Rules reference* button that opens a modal
> explaining every rule in plain language for the team. It's built at load by `buildRulesPanel()` from
> `RULE_INFO` (titles + severity) plus the `RULE_DESC` map (one description per rule number) — so when
> you add or change a rule, update `RULE_DESC` to keep the panel in sync. The panel also includes a
> column key and an Error/Warning legend. (A standalone shareable version of this reference also exists
> as a Claude artifact.)

> **Grouping.** Rules are numbered in thematic groups so related checks sit next to each other:
> **Names & Ordering (1–7)**, **Required Fields & Formatting (8–10)**, **Concentration (11–15)**,
> **Dose Units & Modes (16–21)**, **Limits & Ranges (22–23)**, **KVO (24–26)**, **Safety /
> Contraindications (27)**, **Dose Unit Validity (28)**, **Cell Integrity (29–30)**, **Cross-Drug
> Consistency (31)**. The number is just an identifier — display order in the app and this list both follow it.

## Names & Ordering (1–7)

### Rule 1 — Duplicate Drug + Dosing Name
Within the same care area (same sheet + same col B value), every Drug Name + Dosing Name pair must be unique. Duplicates are shown as bordered amber groups listing all matching rows.

**Key detail:** Propofol in ICU and Propofol in ANES on the same sheet is *not* a duplicate — keyed by `(sheet, care area, drug, dosing)`.

**Key detail:** rows where **both** Drug Name and Dosing Name are blank are skipped entirely (not collected into `dupGroups`). Templates often have many empty rows under a filled-down Care Area; those share an empty drug/dosing key and would otherwise be reported as a big bogus "Duplicate: / —" set. A row is only a duplicate candidate if it has a drug name and/or a dosing name.

### Rule 2 — Same Drug Name, Different Capitalization
Within a care area, flags Drug Names (col C) that are the same to a clinician but were entered with
different **capitalization or spacing**, e.g. `vasopressin -   Shock` vs `vasopressin -   SHOCK`. The
pump is case/space-sensitive, so it lists these as **two separate drug entries** — the clinician has
to open one, discover it's the wrong sub-list of dosing names, back out, and open the other. Wasteful
and confusing. Detection: drug names are grouped per `(sheet, care area)` by a normalized key
(`trim` + collapse internal whitespace + `toLowerCase`); any key with 2+ distinct raw spellings is
flagged. It renders as a bordered group (like Rule 1) with a small table listing **every spelling
as entered and its Excel rows** — so both `vasopressin -   Shock` (its rows) and `vasopressin -   SHOCK`
(its rows) appear under Drug Name side by side. Each name is passed through `revealWs()`, which renders
in monospace and shows **every space as a visible amber dot** (`·`) plus a "(leading/trailing space)"
note — so an otherwise-invisible trailing space (e.g. `NORepinephrine ` vs `NORepinephrine`) is obvious.
Scoped per care area (same name in different care areas is fine — separate lists). Note Rule 5's own drug list intentionally de-dupes case-insensitively, so
it would *hide* this collision — Rule 2 is the dedicated check. Severity: warn. Verified against the
Connecticut Children's 07.24.26 file: flags exactly the vasopressin `Shock`/`SHOCK` group (No-Z,
rows 34–36 vs 37–38) and nothing else.

### Rule 3 — Drug Name Spelling Check
Flags a Drug Name (col C) that looks like a misspelling of a known drug. The first word of the name is
compared against a built-in list of common drug names; when it's one letter off (a single edit away),
the rule suggests the correct spelling and **highlights the wrong letter(s)** in yellow (via
`wrongPositions` + `buildSpellingHtml`, shared with Rule 21). Exact matches and names ≥2 edits from any
known drug are left alone. Severity: warn — it surfaces likely typos for a human to confirm, it doesn't
block.

### Rule 4 — Name Too Long for Display Field
Care Area, Drug Name, and Dosing Name each have a physical pixel-width limit on the pump screen. Each character has a known capacity (how many of that character fit):

- **Flagging threshold:** fill ratio > **1.085** (shared constant `NAME_FIT_THRESHOLD`, used for both the flag and the red-overflow split). The Rule 4 section header carries a reminder to **verify flagged names in the emulator** before acting.
- **Split threshold for highlighting:** same `NAME_FIT_THRESHOLD` (1.085) — marks the overflowing tail; now well-aligned with the real pump cut (see 2026-12-22 recalibration).
- **Display:** The Issue cell shows the name with a monospace font; characters that fit are normal, characters that overflow are **red with underline**. Hovering shows tooltip.

Character capacities are Tallman-lettering aware (uppercase and lowercase have separate tables). Per-char width lives in `charFill()` (shared by `fillRatio` and `buildOverflowHtml`). Digits, spaces, and symbols use `OTHER_CAP` = **28**.

**Recalibration (2026-12-22) — LOWERED to 1.085; the model is feasible after corrected boundary data.**
CURRENT model: `OTHER_CAP`=28, no special buckets, `NAME_FIT_THRESHOLD`=**1.085**. This SUPERSEDES the
2026-12-17 "conservative 1.15 / proven-infeasible" note below. What changed: the 1.15 value was set just
above a `"Vasopressin BP mU/Kg/min"` the user had called a FIT — but on 2026-12-22 they re-tested it
character-by-character in the emulator and it actually **truncates** (only `"...mU/Kg/mi"` fits, the final
`n` overflows). That one correction removes the inconsistency the old note was built on. The user mapped
exact fit/overflow boundaries for five names — longest string that keeps Confirm active vs. the first
char that grays it:

| name | longest fit | +1 char overflows |
|---|---|---|
| `HYDROmorphone  mg/kg/` | 1.0514 | +`h` 1.1014 |
| `Dexmedetomidine mcg/kg` | 1.0667 | +`/` 1.1024 |
| `NORepinephrine mcg/kg/` | 1.0299 | +`m` 1.1068 |
| `Vasopressin BP mU/Kg/mi` | 1.0595 | +`n` 1.1095 |
| `Phenylephrine mcg/kg/mi` | 1.0517 | +`n` 1.1017 |

Every confirmed FIT ≤ 1.0667, every confirmed OVERFLOW ≥ 1.1014 → **feasible window [1.0667, 1.1014)**;
**1.085** sits mid-window. It still passes the two names the user confirmed fit at full length
(`"Procainamide mcg/kg/min"` 1.071, `"Eptifibatide (mcg/kg/min)"` 1.076) and flags every confirmed
truncation (`Phenylephrine` 1.1017, `Vasopressin` 1.1095, `HYDROmorphone  mg/kg/hr` 1.1359,
`Dexmedetomidine mcg/kg/hr` 1.1869, `NORepinephrine mcg/kg/min` 1.1891). It also now catches the old
known miss `"0.8 mg/mL (CONCentrated)"` (1.088). REVISIONS sweep (238 files, 1736 distinct names): only
**5 distinct names** flagged at 1.085, all genuinely long; the one borderline is
`"NitroGLYcerin mcg/kg/min"` (1.0883 — flagged; unconfirmed but matches the `/mcg/kg/min` truncation
pattern). Verified end-to-end through the page's own `validate()`/`renderResults()` on the real CHOA
12.17.26 file: 9 Rule 4 flags / 6 distinct names (adds HYDROmorphone, Phenylephrine, Vasopressin to the
prior Dexmedetomidine/NORepinephrine). If the emulator disagrees on a borderline name, nudge the
threshold (the window math above shows the room). NOTE: the older recalibration blocks below (2026-12-03
and earlier) are historical. The since-removed 2026-12-17 "mutually inconsistent / cannot recalibrate"
conclusion was an artifact of the bad Vasopressin "fit" data point and no longer holds.

**Recalibration (2026-12-03) — actual-pump cuts on symbol-heavy names.** Three real-pump measurements on
concentration/percent/weight-band dosing names showed the pump truncates them *earlier* than the model
predicted, because `OTHER_CAP`=28 made digits/spaces/parens too narrow: `"0.2 gram/mL (20%) (<100 kg)"`
fits only `"…(<100 "` (cuts `kg)`), `"0.8 mg/mL (CONCentrated)"` cuts `d)`, `"0.513 mEq/mL (3%) (<50 kg)"`
cuts `g)`. A grid search over `OTHER_CAP` × threshold found **`OTHER_CAP`=25 the only value** where one
threshold splits all three correctly *and* keeps every prior anchor (fits: `NORepinephri mcg/kg/mn`=1.074,
` Wt Based: 0.075 mg/mLa`=1.066; truncations: `LORazepam (concentrated)`=1.078); feasible window
[1.074, 1.078), midpoint **1.076**. Verified on the actual MUHC file (all 6 mannitol/NaCl rows split at the
real cut) and across the REVISIONS library: distinct flagged names 11 → 15 (the symbol-heavy long ones the
old model under-flagged), no flood. This supersedes the older 1.063 / `OTHER_CAP`=28 figures below.

**Model calibration — the digit-vs-letter problem (2026).** Two confirmed pump behaviors could NOT both be satisfied by any single threshold with the old model (`OTHER_CAP` = 20):
- Digit/punctuation-heavy `" Wt Based: 0.075 mg/mLa"` **fit** entirely (emulator-confirmed) — implied capacity ≥ ~1.18 in the old model.
- Letter-heavy `"Midazolam-status epilepticus"` **truncated to `…epileptic`** on the pump (the `us` was cut), and `"Ketamine-status epilepticus"` **truncated to `…epilepticu`** (the `s` cut) — implied capacity ~1.13–1.16 in the old model.

The fix: the old model treated digits/punctuation/spaces as the same width as a medium letter (capacity 20). They're actually narrower, so `OTHER_CAP` was raised to **28**. That lowers the ratio of digit-heavy names (they fit more easily) while barely moving letter-heavy names, opening a single valid window. `NAME_FIT_THRESHOLD` = **1.115** sits inside it and, verified through the real `validate()`/`buildOverflowHtml`, reproduces every confirmed point:
- FITS (not flagged): `" Wt Based: 0.075 mg/mL"` (0.98), `" Wt Based: 0.075 mg/mLa"` (1.02), `"NORepinephri mcg/kg/mn"` (1.06).
- OVERFLOW (flagged): `"NORepinephrine mcg/kg/min"` (1.19).
- Exact truncation reproduced: `"Midazolam-status epileptic|us"` and `"Ketamine-status epilepticu|s"` — the red split falls precisely where the pump cut.

(All ratios above are in the **new** `OTHER_CAP`=28 model, so they differ from the pre-2026 figures.) Validated across the Ascension file (315 names, no new false positives) and Bryn Mawr (correctly adds the previously-missed Ketamine). If more real fit/overflow points emerge, prefer adjusting `OTHER_CAP` and/or the specific letter capacities before moving the threshold — a single number can't fix a per-character-width error.

**The model has an accuracy ceiling (2026).** A later template (MLK) added `"…(concentrated)"` names whose confirmed pump truncations proved the heuristic **cannot be made pixel-perfect**: the ground-truth boundaries are mutually inconsistent under this character model (e.g. `"NORepinephrine ICU (conc"` *fits* at model-1.089 while `"LORazepam (concentrated)"` *truncates its ")"* at model-1.066 — the model ranks a fitting string above a truncating one). Adjusting parenthesis width or any single letter can't separate them. So the threshold was lowered to the **conservative** value **1.063** — just below the shortest confirmed truncation (`LORazepam` 1.066) and just above the tallest whole-name fit (`NORepinephri mcg/kg/mn` 1.061). Consequences, all acceptable for a warning-severity check: it catches every confirmed truncation (fixed the previously-missed `LORazepam`), the red region may **over-mark by ~1 char** (safe direction — e.g. `NORepinephrine ICU (con|centrated)` vs the pump's `(conc|entrated)`), and measured flag counts barely change on real files (MLK +1 = the LORazepam catch; HonorHealth/Ascension +0; Bryn Mawr +1 = a genuinely long name). The Rule 4 header now tells users to confirm flagged names in the emulator — the emulator is the source of truth, this check just surfaces candidates.

### Rule 5 — Drug Display Order Within Care Area
Within each care area (sheet + col B), the pump displays drug names in alphabetical order regardless of template entry order. This rule flags care areas where the pump's alphabetical order would differ from the order drugs were entered, so pharmacists can see what the pump will actually show.

Display: side-by-side "Template entry order" vs "Pump will show (alphabetical)", with drugs that changed position highlighted. Also flags drug names starting with a non-alphanumeric character (those float before A–Z on the pump screen). Severity: warn.

**Symbol-prefix notes (`.ord-tilde` two-option block).** EVERY `symbolDrugs` entry — any drug name starting with a non-alphanumeric char: a leading space, a low symbol like `.`, OR a high symbol like `~` — gets the same richer two-option block (added 2026-12-17, wording mirrored from the comparator tool; generalized from `~`-only to any leading space/symbol same day at the user's request — "this should fire for any symbol or leading space"). Direction is set by the first char's code: a space or low symbol (≤ `z`/122) sorts the entry to the **top** of the care area, a high symbol (`~`/`{`/`|`/`}`, > 122) to the **bottom** (`sortsBottom`). The block names the care area and pump position (`position N of M`, from the entry's index in `alphaOrder`), then gives two choices: (1) *remove the leading space/symbol* so it displays next to its real alphabetical neighbor — neighbor computed by stripping the leading `/^[^a-zA-Z0-9]+/` run, re-sorting the care area's names with `pumpCompare`, and reading the preceding entry (e.g. `" propofol: ANES"` → neighbor `propofol`); OR (2) *keep it* and move the row to that same edge (top/bottom) of the template so row order matches the pump's display. The lead descriptor (`leadDesc`/`removeDesc`) handles space-only ("a leading space"), symbol-only (`a leading "."`), and space+symbol (`a leading space and "."`). (The comparator tool's original last line read "so the comparator tool can compare accurately"; in the Pre-Check — which does no comparison — it reads "so the template's row order matches the pump's display order.") Real Rate Mode placeholders are already excluded from `issue.drugs` upstream (`isRateModeName`, which strips a leading `[\s~]+` run — note a leading **`.`** defeats it, so `.Rate Mode` leaks into Rule 5 and gets a block). CSS: `.ord-tilde` / `.ord-tilde-opt` / `.ord-tilde-or`. Verified on the real Fairbanks 12.16.26 file: MRI `" .Rate Mode mL/hr"` + `" propofol: ANES"` and peds `.Rate Mode mL/hr` all render correct top-edge two-option blocks.

Drug names render through `revealOddWs()`, which marks **odd whitespace** (leading, trailing, or runs of 2+ spaces) as amber `·` dots while leaving ordinary single spaces plain. This exposes the invisible cause of many surprising reorders: a space (code 32) sorts before punctuation/letters, so e.g. `FentaNYL  > 50 kg` (a **double** space) sorts *before* `FentaNYL < 50 kg` — the second space beats the `<` (60) — flipping the two even though `<` normally precedes `>`. Without the dots the names look identical and the flip is baffling. Fix in the template = remove the stray space.

**Exact-prefix recommendation (`prefixPairs` + `suggestPrefixTag`), added 2026-12-16.** When one drug
name is the *exact start* of another in the same care area (e.g. `propofol` vs `propofol: ANES`), the
pump ALWAYS lists the **shorter** one first — `pumpCompare` returns the length difference once the
shared part matches, and a shorter string that's the start of a longer one sorts before it. So if the
template entered the **longer/specific** name *before* the shorter/generic one (specific-first intent),
the pump flips them. A leading space/symbol on the *longer* name does **not** fix this — it just throws
that entry to the very top (or bottom) of the whole list. The real fix is to tag the **shorter** name
so the two sort by the tag. Detection (in the Rule 5 finalization): for each name `S` entered, find
longer names `L` entered *before* it where `L` starts with `S` **and** the extra part after the shared
prefix begins with a **separator** (`/^[^a-zA-Z0-9]/` — space/`:`/`-`/`(`/`/`…). The separator
requirement is important: it skips typos/truncations like `NORepinephrin` → `NORepinephrine` (extra
part is just more letters of the same token — that's Rule 3's job, and "add a symbol" would be bogus
advice there). `suggestPrefixTag(S, [L…])` returns a concrete tagged version of `S`: a **trailing underscore**
(`S + "_"`). This is what the pump itself confirms — `_` (code 95) sorts *after* every common
separator the longer name uses (space 32, `(` 40, `-` 45, `/` 47, `:` 58) but before letters, so e.g.
`propofol_` lands right after `propofol: ANES` and the two stay together. The separator requirement in
detection guarantees `_` beats the longer's suffix. Fallbacks `}`/`~` cover the implausible case of a
separator that itself sorts after `_` (`{`/`|`/`}`); every candidate is still verified via `pumpCompare`
to sort after *every* `L`. (Earlier versions suggested `: STD`-style tags with a `ZZ` fallback for
late-alphabet descriptors like `weight based`; the user tested `_` on the actual pump 2026-12-16 and it
reads far cleaner, e.g. `FentaNYL weight based` + `FentaNYL` → `FentaNYL_`.) Rendered as a blue
`.ord-prefix` "Recommended" block under the side-by-side. Verified on real libraries: 60-file sweep → 3
legit pairs, 0 bad suggestions, 0 exceptions, and the two `*phrin`→`*phrine` typos correctly skipped.

### Rule 6 — Alphabetical Order May Surprise Clinicians
Within each care area + drug group, dosing names are sorted two ways:
1. **Alphabetical** (what the pump displays)
2. **Natural/numeric** (e.g. 5 before 10)

If they differ, a purple-bordered box shows both columns side by side. Entries that are in the wrong alphabetical position are highlighted red (pump column) or green (recommended column). A **yellow dashed box** is prepended to any dosing name that needs a leading space/symbol added to fix its sort order.

Also flags any dosing name starting with a non-alphanumeric character (floats before A–Z).

**Fix recommendation — number-width padding (`fixPlan`).** For number-based dosing names, the
recommended fix is to **pad the shorter numbers with spaces so every number is the same digit-width**
— because the pump sorts characters left-to-right and space (code 32) sorts before digits, equal-width
numbers then sort in numeric order. Example: `1 mg/mL`, `2 mg/mL`, `10 mg/mL` → the pump shows 1,
**10, 2**; padding the single digits (` 1`, ` 2`, `10`) makes it show 1, 2, 10.

The number need NOT be at the start of the string. Each name is parsed as `<non-digit prefix><number>`
(e.g. prefix `""` for `16 mcg/mL`, or `" Wt Based: "` for ` Wt Based: 16 mcg/mL`), and numbers are
padded to equal width **within each identical-prefix group**, inserting the space(s) **right before the
number** — so a group like ` Wt Based: 16/32/128` and `Non-Wt: 16/32/128` gets a space before the
16s and 32s (→ ` 16`, ` 32`, `128`) within each prefix, and each prefix group stays together.

Critically, a single space at the FRONT of the flagged items backfires when there's a text prefix (it
reshuffles across groups) or when digit-widths differ (space before `2` alone → 2, 1, 10). The engine
computes `fixPlan` = per-item `{spaces, at}` (how many spaces, and the character offset to insert them,
i.e. before the number), plus `fixKind`, but only after **verifying** via `pumpCompare` that applying it
actually reproduces the template order.

Three strategies are tried in order (whichever first reproduces the template order wins):
- **`fixKind: 'number'`** — number-width padding (above). For numeric dosing names; spaces go *before the
  number* (`at` = offset of the number). Message: "…before the number in X **so every number is the same
  width**". Handles ascending numeric orders where widths differ (e.g. `Propofol 50mL` before `100mL`).
- **`fixKind: 'number-order'`** — graduated spaces **before the number**, for number-based groups where
  width-padding doesn't reproduce the order (e.g. numbers already equal width but listed largest-first,
  `Ketamine 250mL` before `Ketamine 100mL`). Same right-to-left graduated algorithm as `leading` but the
  spaces are inserted at each item's number offset, not at the front — so the recommended space stays in
  the number region (what the user expects) rather than before the drug word. Message: "…before the number
  in X" (no "same width" clause). Added 2026-10 at the user's request (Southeast Iowa Ketamine).
- **`fixKind: 'leading'`** — general **graduated leading spaces**, for any template order including
  **non-numeric** groups (e.g. `Std` / `Dbl` / `5x`, where `5x` sorts first because digits precede
  letters). Computed right-to-left, adding just enough leading spaces to each item to force it ahead of
  the next. Example: to get template order `Std, Dbl, 5x`, it recommends **2 spaces before `Std`, 1
  before `Dbl`, 0 before `5x`** — note a *single* space on each would give `Dbl, Std, 5x` (both before
  `5x` but alphabetical between themselves), so the earlier item needs one extra space to stay first.

If neither strategy reproduces the template order, it falls back to the older one-space `needsFix` hint.
In the UI the yellow dashed space box(es) render at the insertion point (`at`), and the Fix text lists
each item + its space count (worded "before the number in" vs "at the start of" per `fixKind`); for pure
number-leading groups it also shows the resulting numeric order.

### Rule 7 — Dosing Names Not in Number Order (smallest → largest)
A template-organization QA check (distinct from Rules 5/6, which are about what the *pump* displays):
within each drug (Care Area + Drug Name, **Rate Mode ignored**), the Dosing Names (col D) should be
entered **smallest number → largest** (e.g. `8mg/250ml` before `16mg/250ml`). Reuses the per-drug
`dosingGroups` collection. **Only checks drugs whose dosing names are ALL number-leading** — it extracts
each dosing's leading number (`/^\s*([\d.,]+)/`) and, if any dosing has no leading number, the drug is
skipped. This deliberately skips categorical / weight-band dosings (`STD`, `HIGH`, `less than 5 kg`,
`weight based`, `Wt Based: …`, `Non-Wt: …`) whose order isn't numeric. Sorts by a **stable tiebreak**,
so same-magnitude doses (e.g. `500mg/250mL` vs `500mg/110mL`) keep their entered order and aren't falsely
flagged. Only column D is checked — column-C (drug) alphabetical order is Rule 5's job.

**Flag only when out of order by BOTH measures (`parseDose`/`parseConc`/`UNIT_FAM`).** A drug is flagged
only when its entered order is out of order by **both** (1) the **leading number as written** (`parseDose`
— what the pump displays and the clinician scans) **and** (2) the **true final concentration** (`parseConc`
— numerator ÷ denominator, unit-normalized). If the list ascends (non-decreasing) by **either** measure it
is left alone. This respects two legitimate orderings the user confirmed:
- *ascends by written number* — `0.08mg/1mL, 0.4mg/1mL, 100mcg/1mL` reads 0.08, 0.4, 100 on screen (even
  though 0.4mg > 100mcg by concentration). Not flagged (UNC Pardee phenylephrine, 2026-11).
- *ascends by concentration* — `32mcg/1mL, 0.1mg/1mL` is 32 → 100 mcg/mL. Not flagged even though the
  written numbers 32, 0.1 descend (Sutter Eden). Equal-concentration restatements like `200mcg/10mL,
  5mg/250mL` (all 20 mcg/mL) or `200mcg/1mL, 0.2mg/1mL` (both 200 mcg/mL) are also never flagged.

Only entries out of order *both* ways (e.g. `16mg/250mL` before `8mg/250mL` — 16>8 written and 64>32 mcg/mL)
are flagged; the recommendation sorts by **final concentration** (falling back to the written number when a
dosing isn't a clean amount/amount concentration). `parseConc` needs all dosings to share one numerator
family and one denominator family, else only the written-number check applies. Display: side-by-side "As
entered" vs "Smallest → largest (recommended)", moved rows highlighted. Severity: warn. **Calibration
(2026-11):** this two-measure rule flags **49/195** library drugs vs **69** under the old
magnitude-only sort — the 20 removed were all false positives (same-concentration restatements like
Amiodarone `450mg/250mL` & `360mg/200mL` both 1.8 mg/mL, or concentration-ascending pairs like Esmolol
10→20 mg/mL); **0** new flags. Remaining flags (16→8, 32→16→8, 0.5→0.1, …) are all genuine.

**Dose-unit grouping (2026-11-30).** Each `dosingGroups` entry now also carries its Primary Dose Unit
(`unit`, col I). Before flagging, if the dosings are deliberately grouped by dose unit — the units form
**contiguous blocks** (not interleaved) and **each block is internally ascending** (by written number or
concentration) — Rule 7 skips, because numbers across different dose units aren't comparable and the layout
is intentional (user: "keep the dose units together"). Example (Boston Children's Ketamine): `5 *mcg/kg/min*`,
`10 *mcg/kg/min*`, `5 *mg/kg/hr*`, `10 *mg/kg/hr*` — two ordered blocks, not flagged. Library impact: 54→50
flags, the 4 removed all genuinely dose-unit-grouped; 0 added.

**"Recommended, not required" note (2026-12-03).** Rule 7's special-render body opens with a blue `.r7-note`
banner: the ordering is a recommendation, not a requirement — a pharmacist may intentionally prefer
largest → smallest (or another) order — confirm before changing. Same caveat added to `RULE_DESC[7]`.

## Required Fields & Formatting (8–10)

### Rule 8 — Required Fields Missing
These must never be blank: Care Area (B), Drug Name (C), Dosing Name (D), Primary Dose Unit (I), KVO Mode (AT). Quick Recall (AV) is also required *if that column exists* in the template.

**Key detail:** the whole check is skipped for rows where **both** Drug Name and Dosing Name are blank — an empty template row isn't a drug entry, so nothing is "missing" (this mirrors Rule 1). A row with a Drug Name *or* a Dosing Name is still a real entry and its other required fields are checked (e.g. a drug with a blank dosing still flags "Dosing Name empty"). Without this, a template's many trailing blank rows produced ~5 bogus "empty" issues each (184 on the Tift Regional file → 0 after the fix).

**Key detail — Rate-Mode-only sheets (e.g. a `BASIC` care area):** a sheet whose every drug entry starts with `"Rate Mode"` is exempt from the drug-library checks (no concentration/limits/spelling/etc.), but a few rules still apply and the sheet-skip branch runs them before `continue`-ing: **Rule 8** (KVO Mode col AT + Quick Recall col AV are still required on each entry — **except** when a `Rate Mode` entry is the *only* drug in its care area; see the Rate-Mode-solo exemption below) and **Rules 5 & 6** (the Rate Mode entries are the pump's drug list, which it alphabetizes — so the branch feeds `dosingGroups`/`drugOrderMap`, including the `Rate Mode …` names that Rule 5's normal collection otherwise excludes). In practice Rule 6 is moot on these sheets (one dosing per drug) but Rule 5 fires (the entered grouping — /hr then /min — differs from the pump's alphabetical order). Previously the whole sheet was skipped, so missing AT/AV **and** the drug-order surprise both went uncaught — both reported on the Tift Regional file.

**Rate-Mode-solo exemption (2026-10).** A `Rate Mode` placeholder that is the **only** drug entry in its care area does **not** need KVO Mode or Quick Recall — a basic-mode-only care area with no drugs below it. `validate()` precomputes `drugCountByCare` (drug-entry count per care-area, care filled down) per sheet, and `rateModeSolo(drugName, careVal)` is true when the entry's name starts with `rate mode` and its care area's count is exactly 1. That guard wraps the KVO Mode + Quick Recall pushes in **both** the Rate-Mode-only-sheet branch and the main loop (so it also covers a solo Rate Mode care area on a *mixed* sheet). It only suppresses those two checks for a solo Rate Mode entry — real drugs, and Rate Mode entries that have siblings in their care area, still require KVO Mode / Quick Recall as before. Per the user: ignore the KVO/Quick-Recall "empty" flags for a `Rate Mode` care area that has no other drug entries below it.

**Consolidated render (2026-11-30).** Validation still pushes one issue **per missing field** (so the summary's error count is the true number of missing fields), but Rule 8 has a **special-render branch** (`Number(ruleNum)===8`, placed first in the chain) that groups those issues by `sheet + Excel row` and shows **one table row per drug entry**, with all its missing fields listed in a single "Missing Required Field(s)" cell (field label = `msg` up to `" is empty"`). The section badge shows the **entry** count, not the field count. On the Lexington file this collapses 99 rows → 49. Per the user: "consolidate … so it's less bulky."

**Summary-line collapse + drop-down (2026-11-30, follow-up).** The render groups entries by their **exact missing-field set**. A set shared by **≥3 entries** becomes a collapsible `<details class="r8-group">`: the `<summary>` is the compact line ("⚠️ 48 drug entries (in MRI) are all missing … KVO Mode (col AT), Quick Recall (col AV) — likely one fix"; care areas named when ≤3 distinct) with a "▸ show the N / ▾ hide" toggle, and the hidden body is a table of those N entries (Sheet/Care, Row, Drug, Dosing). **Starts collapsed.** Note: a global CSS rule was overriding the UA `details:not([open])` hide, so an explicit `.r8-group:not([open]) > .r8-grouptable { display:none }` is required. Entries in **smaller** sets (<3) are listed individually in the detail table below (so a lone outlier like the Basic Infusion row, which also misses Care Area, still shows). If every entry shares one set, there is no outlier table — just the one drop-down. Lexington: 49 rows → **1 collapsed drop-down (48) + 1 detail row**.

### Rule 9 — Too Many Decimal Places
Any numeric dose/limit value may have at most 3 decimal places (minimum precision 0.001). Uses `toPrecision(15)` to strip floating-point noise before checking.

### Rule 10 — Time Limit Column Not in hh:mm:ss Format
Columns O–S (Primary time), Z–AD (Bolus time), AK–AO (Loading time) must contain Excel time values (stored internally as decimal fractions 0–1 representing fractions of a 24-hour day).

Flags:
- **String values** — pharmacists from Alaris/Baxter/Hospira sometimes enter rates as text (e.g. `"mg/hr"`) because that's how their other pumps work. These must be converted to a time duration (how long the bolus runs).
- **Numbers > 1** — value exceeds 24 hours; likely entered as a numeric rate instead of a time.
- **Numbers ≤ 0** — not a valid positive duration.

Valid: any number `0 < v ≤ 1` (Excel time fraction). Example: 10 minutes = `0.006944`.

**Rate-based root-cause check (takes precedence).** Each time-column block belongs to a section whose
Dose Unit is Primary (col I → O–S), Bolus (col T → Z–AD), or Loading (col AE → AK–AO). If that section's
Dose Unit is **rate-based** (`isRateBasedUnit` → ends in `/min` or `/hr`), a time limit **cannot be
programmed at all** — the pump only uses time limits when the dose unit is *not* per-min/per-hr (the
template header says exactly this). So any real value (a string or a positive number) in that section's
time columns is flagged with a "rate-based → must be blank" message, and the format checks above are
skipped for that cell (no confusing "exceeds 24 hours" on top). A `0`/negative is blank-equivalent (the
column is simply unused) and is not flagged. This catches e.g. milrinone with Primary Dose Unit
`mcg/kg/min` and values in cols R/S — the root cause is the rate-based unit, not the number's size.

## Concentration (11–15)

### Rule 11 — mL-based Unit with Concentration Data
If Primary Dose Unit (col I) is mL-based (`mL`, `mL/hr`, `mL/min`, etc.), columns E–H must be blank. Reports **one issue per drug row** that lists every non-blank concentration column and its value (e.g. `concentration columns E–H must all be blank, but these have values: E (Conc Unit) = "mg", F (Conc Amount) = "30", …`) rather than a separate row per column.

### Rule 12 — Conc Unit Filled Without Numeric Concentration Values
If Conc Amount (F) and Diluent Amount (H) are both blank, Conc Unit (E) must also be blank. When a pharmacist intends a wildcard concentration (any concentration allowed), all three fields should be empty. A unit in E with no numbers in F/H is an incomplete entry.

### Rule 13 — Conc Amount (col F) & Diluent Amount (col H) Must Be a Number or Blank
Columns F (Conc Amount) and H (Diluent Amount) hold only numeric amounts — each must be
a number, or left blank. Any letters/units in them (e.g. `"mcg"` in F, `"mL"` in H) are a
data-entry error: the unit belongs in the matching unit column (Conc Unit col E for F,
Diluent Unit col G for H), not the amount column. A value is accepted if it is a numeric
cell or a plain numeric string (`450`, `0.5`); it is flagged if it contains letters or
other non-numeric text (`"mcg"`, `"5 mcg"`). Blank is always allowed; F and H are checked
independently (a bad F and a bad H on the same row produce two separate flags). Verified
against `MultiCare Corporate 3870 DERS 06.30.26.xlsx`, where PEDIATRIC F5–F8 (PEDS
dexmedeTOMidine) contain `"mcg"` and are correctly flagged, while numeric F/H cells
elsewhere are not.

**Swap detection (2026-12-02).** Rules 13 & 14 share one block. A **swap** — a clean number in the
unit column AND a unit (letters) in the amount column — is reported as **one** Rule 13 message
("Conc Unit (col E) and Conc Amount (col F) are swapped — switch them: E has the number (…) and F has
the unit (…)") instead of the generic amount-not-a-number (13) + unit-has-a-number (14) pair; the
generic Rule 13 **and** Rule 14 checks `continue` for a column whose pair is a swap. `concSwap`/`dilSwap`
are computed once and gate both loops. On CHI St Vincent (every row has E=number/F=unit): Rule 13 stays
52 (now swap messages), Rule 14 → 0. Library-wide **all 93** Rule 14 flags were clean swaps (verified),
so Rule 14 → 0 and Rule 13 count is unchanged (156) — the swaps were already counted on the F/H side.

### Rule 14 — Conc Unit (col E) & Diluent Unit (col G) Must Be Letters or Blank
The mirror of Rule 13. Columns E (Conc Unit) and G (Diluent Unit) hold only the unit
text (e.g. `"mg"`, `"mcg"`, `"mL"`) — each must be blank or contain **no digits**. A
number in a unit column usually means a numeric amount was entered in the wrong column;
the amount belongs in the matching amount column (F for E, H for G). Flagged if the cell
contains any digit 0–9 (`450`, `"5mg"`); allowed if blank or purely non-numeric,
including slash notation like `"mcg/kg"`. E and G are checked independently. Verified
against the MultiCare file (all E/G cells are pure-letter units → no false positives).

### Rule 15 — Dosing Name vs Entered Concentration
Compares the concentration encoded in the Dosing Name (col D) against the entered
concentration (cols E–H). The dosing name is parsed as `<amt> <unit> / [<dilAmt>] <dilUnit>`
(e.g. `"1000 mcg / 250 mL"`; commas and missing spaces like `"100mL"` are tolerated). The
**denominator amount is optional** — `"10 mg / mL"` is read as `10 mg / 1 mL` — but only when the
denominator is a **volume** unit (`doseUnitFamily(dilUnit) === 'volume'`), so a rate like
`"0.4 units / min"` or a weight-based dose like `"2 mg / kg"` isn't misread as a concentration.
(Before this, a dosing name with no denominator number was skipped entirely — e.g. UPMC PUH Purple
propofol `"10 mg / mL"` vs entered `10 mcg / 1 mL` went uncaught.)
Two outcomes, shown with colored chips in the Issue cell:
- **RED** (`conc-bad`, counts as an error) — the name and E–H do not match and their **final
  concentration** (amt ÷ dilAmt) is also different, OR the units differ, OR E–H is not a valid
  number. Example: name `1000 mcg / 250 mL` vs entered `1000 mcg / 100 mL`.
- **YELLOW** (`conc-warn`, counts as a warning) — the numbers differ but the **final
  concentration is the same** (e.g. name `1 mg / 1 mL` vs entered `100 mg / 100 mL`, both
  1 mg/mL). Flagged as "likely intentional — verify," not a hard error.

Units are compared through `normUnit()`, which folds singular/plural, synonyms, case, and the
optional-plural `(s)`/`(es)` notation (`units` == `unit`, `microgram` == `mcg`, `mL` == `ml`,
`mL(s)` == `mL`). For the **same-final-concentration (yellow)**
test, the two sides are converted to their unit family's base via `unitScale()` (mass `ng`/`mcg`/`mg`/`g`,
activity `unit`/`milliunit`, volume `mL`/`L`, `mEq`, `mmol`/`mol`) before comparing — so equivalent
concentrations written in **different units** match: `20 mcg / 1 mL` vs entered `5 mg / 250 mL` are both
20 mcg/mL → **yellow**, not red (fixed 2026-10 on the Deaconess template, rows 13/14/26/27/31). A genuine
family mismatch (e.g. `mcg` numerator vs `units` numerator) is not convertible and stays **red**. Rows are
skipped when the dosing name isn't a concentration expression (e.g. `"mL/hr"`), or when nothing is entered in E–H. This rule carries a per-issue `severity` (`err`/`warn`) rather
than a fixed rule severity; the summary counts and section-header color honor it (see
`i.severity || RULE_INFO[i.rule].severity` in `renderResults`). Verified against
`MultiCare Corporate 3870 DERS 06.30.26.xlsx`: correctly flags PEDIATRIC row 8 (dexmedeTOMidine,
250 mL name vs 100 mL entered) and ADULT row 13 (DOPamine, 250 mL vs 270 mL) as red, with no
false positives on matching rows.

## Dose Units & Modes (16–21)

### Rule 16 — Dose Unit & KVO Mode Columns Must Be Letters or Blank
Columns I (Primary Dose Unit), T (Bolus Dose Unit), AE (Loading Dose Unit), and AT (KVO
Mode) hold unit/mode text (e.g. `"mcg/kg/min"`, `"mL/hr"`, `"Continue Primary Rate"`) — each
must be blank or contain **no digits**. A number here usually means a numeric value was
entered in the wrong column. Slash notation and spaces are fine; only digits `0–9` are
flagged. (Note: assumes no body-surface-area units like `mcg/m2` — confirmed not used by
this site. If that changes, exclude the `m2`/`m²` pattern.) Blank is allowed; required-ness
of I and AT is handled separately by Rule 8.

### Rule 17 — Dose / Limit / Weight Columns Must Be Numbers or Blank
Columns J–N (Primary dose + limits), U–Y (Bolus), AF–AJ (Loading), and AP–AS (Weight limits)
must each be a number or left blank — no letters. Accepts numeric cells and plain numeric
strings; flags any value containing letters. **Deliberately excludes** the time columns
(O–S, Z–AD, AK–AO) and KVO Rate (AU), which are already validated as numeric by Rule 10 and
Rule 26 respectively — this avoids double-reporting. Together, Rules 16 + 17 give every
unit/mode column a letters-only guard and every dose/limit/weight column a numbers-only
guard. Verified against the MultiCare file (0 false positives) and synthetic cases confirming
letters in a time column report only under Rule 10, and in AU only under Rule 26.

### Rule 18 — Mismatched Dose Units (Primary vs Bolus/Loading in different measurement families)
A drug has one concentration, so its primary and bolus/loading doses deliver the same substance and must
be the same **measurement family**. The top-level `doseUnitFamily(unit)` helper strips any `/kg`/`/min`/`/hr`
modifiers and classifies the base token into **mass** (ng/mcg/mg/g), **volume** (mL), **activity**
(units/milliunits), **mEq**, or **mmol** — returning `null` for anything it can't classify. This rule flags
a row where the Primary Dose Unit (col I) and a Bolus (col T) or Loading (col AE) unit resolve to
**different** families (e.g. `mcg/kg/min` vs `mL/min`, or `mg/hr` vs `units/kg`). Same-family differences
are **not** flagged — a `mg/hr` primary with a weight-based `mg/kg` bolus is fine (both mass). Blank or
unclassifiable units are skipped. The issue carries `r15pri`/`r15sec` (each `{label, value, isMl, fam}`),
rendered as two unit chips tagged with their family. Severity: error.

**Scope history:** originally an mL-vs-non-mL-only check; broadened to full family matching on 2026-11-09.
Verified behavior-preserving: across all 203 REVISIONS templates the flag set was identical before and
after (5 flags, all mass↔volume — BSA Dexmedetomidine and Kingman amiodarone — unchanged), i.e. the real
libraries contain no non-mL cross-family mismatches, but the rule now catches them if they appear.

### Rule 19 — Bolus/Loading Fields Filled but Primary Unit Not Rate-Based
The Bolus and Loading sections only make sense when the Primary Dose Unit (col I) is a **rate**
(`/min` or `/hr`, via `isRateBasedUnit`). This rule flags a row where Bolus or Loading fields are filled
in but the Primary unit isn't rate-based — those fields should be blank unless the primary is dosed as a
rate. Severity: error.

### Rule 20 — Possible Misspelling of "min" in a Dose Unit
Rate-based dose units end in a time token — `min` or `hr` (e.g. `mcg/kg/min`, `mL/hr`). This rule
takes the last `/`-separated segment of each dose-unit column (I = Primary, T = Bolus, AE = Loading)
and flags it when it looks like a typo of **min**: either one edit away (`levenshtein(tok,'min')===1`,
e.g. `kin`, `mim`, `mn`) or a transposition/anagram of the letters m-i-n (e.g. `mni`). Valid time
tokens (`min`, `mins`, `minute(s)`, `hr`, `hour(s)`, `m`, `h`) and legitimate non-time units (`mg`,
`mL`, `mcg`, `kg`, `units`, …) are left alone — those are ≥2 edits from `min`, so no false positives.
Edit distance is capped at 1 deliberately: distance-2 would false-flag real units like `mg`. Verified
against the Connecticut Children's file, where it correctly flags exactly one entry — lidocaine
Primary Dose Unit `mcg/kg/kin` (should be `mcg/kg/min`) — and nothing else. Only "min" is checked
(as requested); the same pattern could be extended to catch `hr` typos if needed.

### Rule 21 — Possible Misspelling of "unit"/"units"
`unit`/`units` are real drug units (heparin, insulin, vasopressin, …). This rule catches near-miss
typos like `uniit` (should be `unit`). It checks three places: the **Conc Unit** cell (col E), the
**numerator unit** written in the **Dosing Name** (col D — the letters right after the first amount,
e.g. the `uniit` in `1 uniit/mL`), and each `/`-segment of the **dose-unit** columns (I / T / AE). A
token is flagged when it's one edit from `unit` or `units`, or a transposition of their letters
(`uint`, `nuit`, …). The Issue cell **highlights the wrong character(s)** in yellow (via
`wrongPositions` + `buildSpellingHtml`, shared with Rule 3) and shows a "Did you mean *unit*?"
suggestion — e.g. `uniit` renders as un[i]it with the extra `i` marked. The `looksLikeUnitWord` helper first excludes a dictionary of `VALID_UNIT_WORDS`
(`mg`, `mcg`, `mL`, `kg`, `ng`, `unit`, `units`, **`milliunits`** and its abbreviation **`mUnits`/`mUnit`/`mU`**,
`min`, `hr`, …) so real units are never flagged. This matters: `mUnits` (milliunits) is only one edit from
`units` (delete the `m`), so without the dictionary entry it would be a false positive — as seen on
Ascension's Vasopressin `mUnits/kg/min`. Both the spelled-out `milliunits` and the abbreviated `mUnits`
appear legitimately in col I across templates. Note Rule 15 does
NOT catch a `Dosing Name` like `1 uniit/mL` because it has no diluent *amount* (it's "per mL", not
"/ X mL"), so its strict 4-part concentration regex doesn't match — Rule 21 covers that gap. Verified
against the Connecticut Children's 07.24.26 file: flags exactly one entry (insulin regular, Dosing
Name `1 uniit/mL`) with no false positives despite many `milliunits/kg/min` and `units/kg/hr` cells.

## Limits & Ranges (22–23)

### Rule 22 — Limits Not in Descending Order
For each of Primary, Bolus, Loading, and Weight sections, limits must satisfy:  
`Upper Hard ≥ Upper Soft ≥ Initial Dose ≥ Lower Soft ≥ Lower Hard`  
Only compares fields that are actually filled in. Checks adjacent pairs in that positional order.

### Rule 23 — Weight Outside 0.1–350 kg
Weight limit columns (AP–AS) must be between 0.1 and 999 kg if filled.

## KVO (24–26)

### Rule 24 — KVO Rate Missing or Out of Range
When KVO Mode (AT) = `"Rate"` (case-insensitive), KVO Rate (AU) must be present and between **0.4 and 20 mL/hr**.

### Rule 25 — KVO Rate Should Be Blank
When KVO Mode = `"Off"` or `"Continue Primary Rate"`, KVO Rate (AU) must be empty.

### Rule 26 — KVO Rate Out of Range (universal AU value check)
Independent of KVO Mode: KVO Rate (AU), *if not blank*, must be a **number between
0.4 and 20 mL/hr** (inclusive). Flags non-numeric values (e.g. text like `"5 mL/hr"`)
and numbers outside the range. Blank is always allowed. This complements Rules 24 & 25
(which are mode-specific) and fills the gaps they miss — e.g. a non-numeric rate under
Rate mode, or an out-of-range value when Mode is blank or unrecognized. To avoid
double-reporting, Rule 26 is suppressed on a cell already flagged by Rule 24 (Rate mode,
numeric out of range) or Rule 25 (Off/Continue with any value).

## Safety / Contraindications (27)

### Rule 27 — Contraindicated Drug Type
Per the MRidium 3870 label (IFU §3 General Warnings), the pump is **not intended for use with blood, blood
products, chemotherapy drugs, radiological contrast agents, drugs affected by UV light, or enteral/parenteral
nutritional feeding solutions.** This rule scans
the **Drug Name (col C)** and **Dosing Name (col D)** for keywords / known agents in those categories and
flags a match (severity: **error**) with a "verify and remove if it applies" message. The page also shows
the label's warning box above the drop zone. Three category matchers (`CONTRA_RULES`, word-boundary
regexes, first match wins, ≤1 flag per category per row):
- **Blood product** — `blood`, `RBC`/`PRBC`, `packed red (blood cells)`, `whole blood`, `platelet(s)`,
  `fresh frozen plasma`/`FFP`, `plasma`/`plasmanate`, `cryoprecipitate`/`cryo`, `transfus…`.
- **Enteral / parenteral nutrition** — `TPN`, `PPN`, `parenteral nutrition`, `enteral`, `tube feed…`,
  `nutrition…`, `feeding solution`, `intralipid`, `SMOF…`, `fat/lipid emulsion`, and amino-acid
  solutions (`aminosyn`, `travasol`, `clinimix`, `trophamine`, `prosol`, `plenamine`, `nephramine`).
  - **Lipid-emulsion special case (2026-12-17).** When the matched term is a lipid/fat emulsion
    (`lipid emulsion`, `fat emulsion`, `intralipid`, `SMOF…`), the issue carries `r27lipid:true` and the
    render adds a **bolded amber `.lipid-note`** under the standard message: lipid emulsion is only
    contraindicated as part of a TPN admixture, so it tells the user to confirm with pharmacy that it
    isn't run alongside TPN — if not, it can stay in the library. (Still flagged, just with the caveat.)
- **Chemotherapy / antineoplastic** — `chemo…` plus a curated list of ~50 common cytotoxic agents and
  oncology monoclonal antibodies (cisplatin, doxorubicin, methotrexate, 5-FU, paclitaxel, vincristine,
  rituximab, …).
- **Radiological contrast agent** — `contrast`, gadolinium agents (`gado…`), iodinated agents (`iohexol`,
  `iodixanol`, `iopamidol`, `iopromide`, `ioversol`, `diatrizoate`, …), and common brand names (Omnipaque,
  Visipaque, Isovue, Ultravist, Optiray, Magnevist, Gadavist, Dotarem, ProHance, MultiHance, Eovist,
  Omniscan, …). Added from IFU §3 ("not intended for radiological contrast agents").

**Not covered — UV-light-sensitive drugs.** The label also contraindicates "drugs affected by UV light,"
but this is deliberately **not** name-matched: photosensitivity isn't inferable from a name, and the same
IFU lists nitroprusside (a highly UV-sensitive drug) among the short-half-life drugs the pump is *intended*
to run — so a UV keyword list would false-flag legitimately-used drugs. The on-page warning still surfaces
the category for the reviewer.

## Dose Unit Validity (28)

### Rule 28 — Unsupported Time Unit in Dose Rate
The MRidium 3870 can only program **per-minute** or **per-hour** infusion rates (confirmed with the user,
2026-09). This rule flags a Primary / Bolus / Loading Dose Unit (cols **I / T / AE**) whose time
denominator — the last `/`-separated segment — is any *other* time unit: per **day**, **second**, **week**,
**month**, or **year** and their common abbreviations (`day`/`d`, `sec`/`s`, `wk`/`week`/`w`, `mo`/`month`,
`yr`/`year`). Severity: **error** (the pump literally can't run it). Implementation mirrors Rule 20's
column loop (`minCheckCols`): lowercase the last segment and test it against `BAD_TIME_DENOM`. Non-rate
units are untouched because their last segment isn't a time word — `mg`, `mL`, `mEq`, `gram`, and
weight-normalized amounts like `mg/kg` (last segment `kg`) all pass. Valid `…/min` and `…/hr` pass because
`min`/`hr` aren't in the bad set. **Calibration:** across 174 real templates it flags **0** (no site uses a
per-day/second/week unit today) with 0 false positives; synthetic `mg/day`, `mcg/kg/sec`, `units/week`,
`mg/d` all flag correctly.

## Cell Integrity (29)

### Rule 29 — Hidden Control / Invisible Character in a Cell
Flags any **drug-entry cell** (Excel row 4+) that contains a hidden control or invisible character:
carriage return / line feed (a stray **Alt+Enter** line break), tab, vertical tab, form feed, and the
invisible-space family — non-breaking space (U+00A0), zero-width space/joiner/non-joiner, narrow no-break
space, word joiner, soft hyphen, BOM/zero-width no-break space. Any other control char (code point < 32)
is caught generically. Severity: **error**. Runs as its own pass over `data` right after the sheet is
parsed (before the Rate-Mode branch), so it covers every sheet including Rate-Mode-only ones. Header rows
(1–3) are skipped so legitimate label formatting (double spaces in the column headers) isn't flagged. The
message names the exact cell and each character with its code point (e.g. `Cell D24 contains hidden
characters: carriage return (U+000D), line feed (U+000A)…`).

**Visual rendering.** Rule 29 has a special Issue-cell render (`hiddenReveal()` + the `i.r29` field) that
shows the cell's value in monospace with each hidden character drawn as a red inline badge
(`CR`, `LF`, `TAB`, `NBSP`, `ZWSP`, …) **at its actual position**, so you can see where it sits relative to
the name — e.g. `[CR][LF]200mg/40mL` makes the leading line break obvious. The row's Drug/Dosing columns
give the name context. `HIDDEN_ABBR` holds the font-safe badge labels.

**Why it exists.** These characters display wrong (the value jumps to a second line inside the cell) and,
critically, make a numeric cell store as **text** — but they slip past every numeric check because
`Number("\r\n500")` is `500` (JS trims whitespace). So a malformed cell looked valid to the tool. Found on
`OH 3870 DERS Template 3 Care Areas.xlsx` (Orlando Health): cells `M15/N15/M19/N19/M22/D24/H24/M28/N28/M37/N37/N38`
each had a leading `\r\n`, and the tool previously reported **0 issues** on that file. **Calibration:** flags
exactly those 12 cells on the Orlando file; across the 186-file REVISIONS library it flags **0** (no stray
control chars) with 0 false positives. Note: ordinary leading/trailing/double *spaces* (U+0020) are NOT
covered here — leading spaces are deliberate sort keys and a trailing space is Rule 30's job.

### Rule 30 — Trailing Space in Care Area / Drug / Dosing Name
Flags each of Care Area (B), Drug Name (C), or Dosing Name (D) that ends in one or more **ordinary
trailing spaces** (`/ +$/`). Severity: **warning**. Rationale (per the user, 2026-10): *leading* spaces are
intentional — the tool even recommends adding them for pump sort order (Rules 6/5) — but *trailing* spaces
serve no purpose, are invisible, and the pump keeps them, so the same name with a stray trailing space
becomes a separate entry. Runs in the main data-row loop; leading and internal spaces are left untouched,
and trailing tab / non-breaking / zero-width spaces belong to Rule 29 (the `/ $/` test matches only
U+0020, so there's no overlap). Special render (`i.r30`, with `col` = care/drug/dosing): the trailing space is revealed **inline in its own
identity column** — the trimmed name followed by one `ws-trail` marker per space (a red box with a white
`·`) — and the Issue cell holds only the fix note (the name is not repeated there).
**Calibration:** trailing spaces are common in real templates — 625 flags across 108 of the 186 REVISIONS
files (mostly drug names like `DOPamine `, `morphine `, `fentaNYL `), all genuine; 0 false positives on
leading/internal spaces, 0 render errors. High volume is acceptable because it's warning-severity hygiene,
not a blocking error. This was added because the user liked that Rule 2 caught a trailing-space collision
on HonorHealth and wanted trailing spaces surfaced on their own, not only when they form a near-duplicate.

## Cross-Drug Consistency (31)

### Rule 31 — Similar Drugs with Different Limits
A faithful **port of the 3860 pre-check's Rule 11** ("Similar drugs with different limits", severity `warn`),
adapted to the 3870's positional columns. When two or more entries are the **same drug** (fuzzy base match
via `similarBase`), the **same name-prefix**, the **same indication tags** (`indicationTags`), **the same
care area**, and the **same Primary Dose Unit** (col I), their limits are expected to match; differing
columns are flagged for review. Ported helpers (copied from the 3860 `rules.js` so future diffs stay easy):
value helpers `isBlank`/`text`/`toNum`/`isNum`/`numStr`; dictionaries `DRUGS`/`NAME_STOP`/`DESCRIPTORS`/
`INDICATION`; name parser `nameInfo` + its tree (`knownWord`, `abbrevOf`, `compoundOK`, `stripSuffix`, …);
and `similarBase`/`indicationTags`/`leadTag` (reusing the 3870's existing `levenshtein`).

**Clustering** (finalization, workbook-wide): key = care area (`sheet|||col-B`, filled down) + prefix +
`indicationTags(name)` + `similarBase(base)`. Within each cluster, members are grouped by normalized
Primary Dose Unit (`r31norm`); a unit-group with ≥2 members and ≥1 differing compare column emits one
`warn` carrying `r31:{base,prefix,unit,cols,members:[{excelRow,name,vals}]}`.

**Compare columns** (`R31_CMP_COLS`, 0-based): Primary J–N (9–13) + Primary times O–S (14–18) + Bolus U–Y
(20–24) + Bolus times Z–AD (25–29) + Loading AF–AJ (31–35) + Loading times AK–AO (36–40) + Weight AP–AS
(41–44). This is the 3860's `[DOSE_LIMITS, WEIGHTS, PRIMARY_TIMES, 'U', BOLUS_DOSES, BOLUS_TIMES]` set
expanded to include Loading; the 3860's bare `'U'` bolus-**unit** column is intentionally omitted (grouping
is already by dose unit).

**Care-area separation (the key 3870 adaptation).** The 3860 has no care-area column and separates versions
only by name-derived indication tags; the 3870 **does** have care-area columns, so the cluster key includes
the care area. Without it, the *same drug in Adult vs Pediatric vs NICU* would be compared and flagged even
though those limits legitimately differ — this is exactly the rule's own stated exclusion ("different
indication or **care area** are not compared"). Rate Mode placeholders are skipped (no parseable base).
**Delivery mode (2026-11-30):** the cluster key also includes a `mode` derived from the name — `syringe`
(`/syringe/i`), `bag` (`/bag/i`), or `''` — so a **Bag** and a **Syringe** version of the same drug (which
always have different limits) are never compared, nor either against a plain entry. Fixes PMPH
`PHENYLephrineBag` vs `PHENYLephrineSyringe` false positive; library impact 239→238, 0 added.

**Render**: an `ord-group`-style box per cluster (base + prefix + dose unit + sheet tag) with a compact table
— one row per member (name + row chip), one column per differing field, differing cells marked `.r31-diff`
(red). **Calibration:** across the 195-file REVISIONS library — 0 validate/render errors, **221 flags across
96 files** (down from 474/113 before the care-area split removed the Adult-vs-Peds false positives).
Separation verified: `ketamine Status` vs `ketamine pain`, `heparin PEDS` vs `heparin`, `propofol ANES` vs
`propofol sedation` are NOT compared; concentration versions (`STD`/`DBL`/`QUAD`/`MAX`) ARE. Known accepted
behavior (faithful to 3860, `warn` only): different infusion-duration regimens written into the name
(`pip-tazo (30 minutes)` vs `(4 hours)`) still cluster and flag, since durations aren't indication tags.

**Look-alike allow-list (`CONTRA_ALLOW`):** `Plasma-Lyte`/`PlasmaLyte` is a crystalloid maintenance fluid,
not a plasma blood product, so it is explicitly exempted (otherwise bare `plasma` would flag it).

**Keyword-based, not exhaustive** — chemotherapy has hundreds of agents; this catches the common ones and
obvious category words. It surfaces candidates for the pharmacist to confirm, it is not a substitute for
review. **Calibration:** across 173 real templates it flags exactly one genuine entry — Lake Regional's
`Blood (RBC's)` drug — with **zero** false positives (verified Propofol, Plasma-Lyte, insulin, DOPamine,
NORepinephrine, LORazepam, and every other real drug name are left alone).

### Rule 32 — Vasopressin Not Found in Library
Library-wide **completeness** check (severity `warn`), not per-row. During the main loop a single
`hasVasopressin` flag is set if any Drug Name **or** Dosing Name matches `/vasopressin|vasostrict/i`
(the brand name **Vasostrict** counts). In finalization, if the flag is still false, one advisory issue
(`r32:true`) is pushed asking the pharmacist whether vasopressin should be added. Rendered as a single
amber `.miss-banner` (special-render branch on `Number(ruleNum)===32`), or a green "Clear" when present.
Advisory only — many care-area-specific templates legitimately omit it (≈141/202 real templates lack it).

### Rule 33 — Rate Mode at Bottom Not Pinned with ~
The pump lists drugs alphabetically (`pumpCompare`, code-point order: space/symbols < digits < letters <
`~`). A **Rate Mode** entry is pinned to the top with a **leading space** or to the bottom with a leading
**`~`** (tilde = 126, sorts after `z`). Rule 5 deliberately excludes Rate Mode, so its position was never
checked. Rule 33 captures Rate Mode entries per care area (`rateModeMap`) and, in finalization, flags
(severity `warn`) a Rate Mode entry whose prefix pins it to the **opposite end** from where it's placed.
Two branches (`atBottom = row > max real-drug row`, `atTop = row < min real-drug row`; middle = ignored):

- **Bottom (`atBottom && !sortsBottom`):** placed last but no leading `~` — a leading space floats it to the
  top, a plain name sorts it among the drugs. `fix:'~'+bare`. Flagging the plain case too is safe here
  because Rate Mode at the bottom is rare.
- **Reverse / top (`atTop && sortsBottom`):** placed first but a leading `~` drops it to the bottom.
  `r33:{…,moveToBottom:true}` (no `fix`). Per the user (2026-12-16): a `~` is a deliberate "sort to
  bottom" marker, so treat it as intentional — **don't** suggest removing it; the single recommendation
  is to move the row to the bottom so the template matches the pump. The render skips the "Now →
  Recommended" rename line when `moveToBottom` is set (the name doesn't change, only its position). We do
  **not** flag a plain Rate Mode merely left unpinned at the top — that is common and over-flagged 70/203
  templates in testing.

Issue carries `r33:{name,bare,hasLeadSpace,fix}`; renders in the standard table with a `revealLead` helper
that shows a leading space (current *or* recommended) as a `.ws-trail` marker, plus a "Now → Recommended"
line. Across 203 real templates it flags **3**: Middlesex (bottom, plain) + Cleveland Clinic Akron and
Memorial Hermann (reverse — `~Rate Mode` at the top of MRI). **Prefix tolerance:** `isRateModeName`
(top-level helper) strips a leading space **and** `~` before matching `rate mode`, so a `~`-pinned Rate Mode
is still recognized as Rate Mode by every rule that special-cases it (rateModeSolo, rate-mode-only-sheet
skip, Rules 5/7/31 exclusions, Rule 33) — otherwise applying this rule's own fix would make the tool stop
treating the entry as Rate Mode.

### Rule 34 — Care-Area Tabs Not in Alphabetical Order
Workbook-level (severity `warn`), like Rule 32. A dedicated pass at the top of `validate()` builds
`tabCareAreas` = `{sheet, care}` for each sheet, where `care` is the first non-empty **col B** value in
that sheet's data rows (row bound 400 to dodge an inflated `!ref`); sheets with no col-B value (blank /
placeholder tabs like an empty "Care Area 2") contribute nothing. In finalization, consecutive duplicate
care areas are deduped (an overflow sheet that continues the previous care area), and when 2+ care areas
remain, the sequence is compared against a case-insensitive sort; a mismatch emits one issue carrying
`r34:{current:[…], sorted:[…]}`, rendered as a `.miss-banner` with the current tab order → the alphabetical
order (special-render branch on `Number(ruleNum)===34`). **Deliberately uses col B, not the tab name** —
most templates leave the default `Care Area 1/2/3` tab names while the real care area lives in col B, and
many "3 Care Area" files have only one populated care area plus empty placeholder tabs. **Calibration:** of
the 203 REVISIONS templates, 50 have 2+ populated care areas; **16** flag (e.g. `[Pediatric, Adult ICU]`,
`[Adult, PEDS, NICU]`, `[PEDS, NICU]`) — all genuine non-alphabetical orderings.
**Leading-space PLAN (2026-12-15, replaces the single-tab spaceFix):** the banner always offers a second
option — keep the current tab order by adding leading spaces in col B (a space sorts before letters; MORE
leading spaces sort EARLIER). `r34.spacePlan` is `[{care, spaces}]` giving each care area's **absolute**
leading-space count (computed on the *bare* names, so it's robust to spaces already there). Algorithm
(right→left): `sp[last]=0`; `sp[i] = bare[i] < bare[i+1] ? sp[i+1] : sp[i+1]+1`. Because only adjacent
pairs need ordering under a total-order comparator, this minimal assignment always makes the current order
sort correctly (verified: applying it clears Rule 34). It subsumes the old 2-tab case (`[MRI, Anesthesia]`
→ MRI 1 space). Example — Presbyterian `[Adult, Ped, Neo, Anesthesia]` → **Adult 2, Ped 2, Neo 1,
Anesthesia 0**. Render shows each target with `.ws-trail` dots for the spaces.

**Preserve the leading space (2026-12-03) — critical.** The collection reads col B with
`.replace(/\s+$/, '')` (strip **trailing** only), NOT `.trim()` — a `.trim()` here deletes the very
leading space this rule tells users to add, so after following the advice the file still flagged
(Bassett `" MRI"` → read as `"MRI"` → still "MRI vs Anesthesia"). With the leading space kept, the
case-insensitive sort puts `" MRI"` before `"Anesthesia"` and it clears. The banner's `revLead` helper
shows a `.ws-trail` marker for any leading space so it's visible when a flag remains. (This also made JFK,
which already used the trick, clear.) Empty-check still uses `.trim() !== ''`.

### Rule 35 — Concentration Far Off the Drug's Known Value (likely unit error)
Per-row (severity `err`). Checks the entered concentration (cols E–H) against a reference of ~49 common
continuous-infusion drugs' known concentrations, built from the pharmacy **"Drug Concentrations List"** PDF.
`DRUG_CONC` (top-level) maps `drug → ['m'(mass, mg/mL) | 'a'(activity, units/mL), [documented final
concentrations]]`. `matchRefDrug(name)` matches a template Drug Name to a reference drug by the longest
reference key contained in the letters-only name (so `norEPINEPHrine` → norepinephrine, not epinephrine).
In the per-row loop, `checkRule35()` computes the entered final concentration (`r35FamVal(F, E)` → base
value; ÷ H; needs G = mL), then flags only GROSS errors: **wrong unit family** (e.g. vasopressin in `mg`;
`kind:'family'`), or **≥100× off** from every documented ratio (`kind:'magnitude'`, an order-of-magnitude
unit slip). Renders in the standard table (`r35` branch) as entered-vs-expected concentration chips.

**Threshold is deliberate — calibrated on the 203 templates (8,510 drug-with-concentration entries):** 88%
match a documented ratio exactly; 2–20× off is dominated by *legitimate* pediatric/dilution variants the
adult-only reference doesn't list (NOT flagged); only **≥100×** cleanly isolates unit errors. Result: **26
row-flags, every one a genuine error** (propofol `10mcg/mL`, dexmedetomidine `200MG/50mL`, norepi/fentanyl/
esmolol mcg↔mg swaps, vasopressin in mg/milliunits), zero false positives. Reference-building notes: the
PED/NICU rows in the source PDF mis-align on extraction (and hold odd values), so the reference is
**adult-only**; the ≥100× threshold makes legit PED dilutions a non-issue. To regenerate, see the
`parse_conc3.py` approach (pdfplumber table extract + continuation-line handling + canonical-name match).
A companion dose-unit rule (from the "Drug Dose Units List") is a natural follow-up, not yet built.

---

## Key JS Functions

| Function | Purpose |
|----------|---------|
| `validate(workbook)` | Main loop — iterates all sheets/rows, returns flat `allIssues[]` array |
| `renderResults(issues)` | Groups issues by rule, builds DOM |
| `fillRatio(str)` | Returns display fill ratio (0–1+) for a string using character capacity tables |
| `buildOverflowHtml(str)` | Returns HTML with overflow chars highlighted red; uses `SPLIT_THRESHOLD = 1.13` |
| `naturalCompare(a, b)` | Comparator treating embedded digit runs numerically (for Rule 6) |
| `toggleSection(header)` | Expand/collapse a rule section |
| `escHtml(str)` | HTML-escape helper |
| `processFile(file)` | Reads file via FileReader → SheetJS |
| `runValidation()` | Entry point wired to button |

---

## Known Limitations / Future Work

- **No server-side processing** — everything runs in the browser. File never leaves the user's machine.
- **SheetJS CDN dependency** — if `cdnjs.cloudflare.com` is unavailable, the tool won't parse files. For a production deployment, consider vendoring `xlsx.full.min.js` locally.
- **Rule 4 calibration** — the `SPLIT_THRESHOLD = 1.13` was calibrated against a specific pump screen (7 confirmed data points, max fit ratio 1.104). If iRadimed ships a firmware update that changes the font, this value may need adjustment.
- **Rule 6 natural sort** — sorts primarily by the first number found anywhere in the dosing name (handles both "5mg" vs "10mg" inversions AND embedded-number cases like "Single (1mg/mL)" vs "Double (2mg/mL)" vs "QUAD (4mg/mL)"). Does not handle locale-specific sorting edge cases.
- **Quick Recall (AV)** — checked as required only when the column is present in the template. Templates without AV are silently skipped for that check.
- **Inflated sheet ranges (fixed)** — Excel often reports a sheet's used range (`!ref`) as the full 1,048,576 rows when stray formatting exists on an otherwise-empty column, even though real data ends after ~50 rows. `validate()` previously iterated the whole reported range, taking ~70s and **freezing the browser tab** ("page isn't responding"). It now scans the worksheet's actual cells to find the last row that holds a *value* (cells with only formatting have no `.v`) and bounds `sheet_to_json` to that row — identical results, ~1600× faster. Real example: `JFK 3870 DERS Template 3 Care Areas.xlsx` (a sheet with `!ref=A1:AV1048576` but data only through row 56).

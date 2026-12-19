# Events Pipeline — Work Log & Handoff Notes
_Last updated: 2026-12-18_

## System overview

A federal-industry event pipeline that scrapes 6 sites daily, filters them, writes
to a Google Calendar, and (separately) populates a Google Form. Two new outputs were
added: a monthly HHS email and a public web dashboard.

**Repos**
- `petesinnott-max/Events-Calendar-Populate` — **PRIVATE**. The Python pipeline,
  the Apps Script `.gs` files, and the GitHub Action. Stays private because the
  `.gs` files contain the Calendar ID and Form ID (identifiers, not secrets, but
  kept private anyway).
- `petesinnott-max/events-dashboard` — **PUBLIC**. Contains only `docs/`
  (the generated dashboard). Pages serves from here.

**Secrets (in the private repo → Settings → Secrets and variables → Actions)**
- `GCAL_SA_KEY` — Google service-account JSON (calendar write access)
- `CALENDAR_ID` — the Google Calendar ID
- `DASHBOARD_DEPLOY_KEY` — SSH private key that pushes `docs/` to the public repo

**Flow**
```
GitHub Action (daily cron, private repo)
  -> run.py: scrape 6 sites -> filter -> cross-source dedup
  -> calendar_sync: upsert to Google Calendar
  -> dashboard.write_dashboard(): writes docs/{events.json, index.html, .nojekyll}
  -> Action step: pushes docs/ to the PUBLIC events-dashboard repo via deploy key
GitHub Pages (public repo) serves https://petesinnott-max.github.io/events-dashboard/
Apps Script (bound to the Form/Calendar in Google, NOT in CI):
  - form dropdowns populate (own time-driven trigger)
  - HHS digest email (first-Monday-of-month trigger)
```

---

## The six enhancements (all done & deployed 2026-12)

### 1. Form-populate fix — DONE
- **File:** `form_dropdowns.gs` (deployed in the Form's Apps Script as
  "Update Fields in Form.gs").
- **What:** Apps Script was crashing with "Questions cannot have duplicate choice
  values." Added `dedupeChoices()` before `setChoiceValues()`.

### 2. Real event times — DONE
- **File:** `scrapers/event_times.py` (shared detail-page time extractors).
- **Per-site `FETCH_TIMES` flags:**
  - `shelleys.py` = **True** — Eventbrite JSON-LD works (2-3 real times/run).
  - `actiac.py` = **False** — detail pages redirect to Cvent (JS-rendered, no
    parseable times).
  - `orangeslices.py` = **False** — all `<time>` elements are midnight (date-only).
- `Event.time_known` (bool, in `core.py`): True only when the site published a real
  clock time. When False, `calendar_sync` renders at 9 AM default and the dashboard
  shows a "⚠ Time not confirmed" note.
- **If a site changes:** re-run the diagnostic-first approach — inspect the actual
  detail page HTML before building an extractor. Don't guess structure.

### 3. Cross-source dedup — DONE
- **File:** `core.py` — `dedupe_cross_source()` + `_norm_title()` + `_richness()`.
- Collapses the same event listed by two sources (e.g. ACT-IAC event also on
  GovEvents). `dedup_key()` includes source (so re-runs are stable), so this
  separate pass handles cross-source twins.
- `_norm_title()` strips source prefixes, folds dashes to spaces, drops trailing
  year, drops trailing noise words (`_TRAIL_NOISE`: forum/event/meeting/webinar/
  summit/conference/reception/session/series).
- **Known tradeoff:** a same-day "X Summit" and "X Summit Reception" would now
  merge (rare, accepted). "ELC26" vs "ELC 2026" does NOT merge (chose safety over
  aggressiveness).
- Called in `run.py` after `filter_events`, logs `Cross-source dups removed=N`.

### 4. Richer calendar entries — DONE
- **File:** `calendar_sync.py`. Timed events lead with a time span; timeless keep
  the ⚠ placeholder; footer shows "Source: X" + "Register / details: URL".

### 5. Monthly HHS email — DONE
- **File:** `hhs_email.gs` (in the Form's Apps Script, function `sendHhsDigest`).
- Reads the calendar, filters HHS/health (agency terms matched anywhere; generic
  health terms in title only; military/DoD health disqualified — same spirit as the
  GovEvents inclusion filter), emails an HTML+plain digest grouped by date.
- **Settings at top of file:** `RECIPIENTS` (currently
  `Session.getActiveUser().getEmail()` — change to a comma-separated string for
  company-wide), `DIGEST_WINDOW` (`'next_month'`).
- **First-Monday behavior:** guard at top of `sendHhsDigest()`:
  `if (today.getDay() !== 1 || today.getDate() > 7) return;`
  Trigger is **Time-driven → Week timer → Every Monday**; the guard makes it only
  actually send on the first Monday. To TEST on any other day, comment out the guard.
- Tested successfully by user.

### 6. Dashboard — DONE
- **Files (in `scrapers/`):** `dashboard.py` (generator) + `dashboard_template.html`
  (the page).
- `write_dashboard(events, out_dir)` serializes events to `docs/events.json`, copies
  the template to `docs/index.html`, and writes `docs/.nojekyll`. Called at the end
  of `run.py` (wrapped in try/except so a dashboard failure never blocks the calendar
  sync).
- **Page:** polished card grid, light/dark, responsive. Filters: source chips, month
  dropdown, HHS-only toggle, text search. Stats strip (events shown / HHS count /
  source count) + per-source bar chart.
- **HHS tag** reuses the same classifier as `hhs_email.gs`, so dashboard and email
  agree on what's "HHS / health."
- `.nojekyll` is REQUIRED — without it, Pages runs the folder through Jekyll and
  serves the README instead of index.html. It's written by the generator every run,
  so it's permanent.
- **Live:** https://petesinnott-max.github.io/events-dashboard/

---

## How to make common future changes

- **Change dashboard look/features:** edit `scrapers/dashboard_template.html` (the
  page) and/or `scrapers/dashboard.py` (what data goes into events.json). Commit to
  the private repo; the next pipeline run regenerates and republishes. To preview
  locally: `cd docs && python -m http.server 8000` (must be served over HTTP, not
  opened as file:// — browsers block fetch() of a sibling file over file://).
- **Change who gets the HHS email:** edit `RECIPIENTS` in `hhs_email.gs` in the
  Form's Apps Script editor (not in the repo copy — the repo copy is a reference).
- **Add/remove a scraper source:** add a module in `scrapers/`, register it in the
  `SCRAPERS` list in `run.py`. GovEvents is special — it applies its own health-
  INCLUSION filter internally (returns only health events); the other 5 are
  exclusion-only.
- **Tune the topic filter (exclude/include terms):** edit `_STRONG_TERMS` /
  `_WEAK_TERMS` / `_WG_ALLOWLIST` in `core.py`. HHS is a TARGET market (NOT excluded)
  as of Nov 2026. Still excluded: DHA, VHA/veterans affairs, medicare, medicaid,
  DoD/intel. Known un-tuned item as of 12/18: a charity "ACT-IAC Gives Back: Wreaths
  Across…" event passes the filter — add an exclusion if those aren't wanted.
- **Rotate the deploy key:** regenerate an ed25519 keypair, put the PUBLIC key in
  `events-dashboard` → Settings → Deploy keys (allow write access), put the PRIVATE
  key in the pipeline repo secret `DASHBOARD_DEPLOY_KEY`.

## Gotchas / things that bit us
- GitHub Pages needs `.nojekyll` (now automatic). Without it → blank "events-dashboard"
  README page.
- Pages on a PRIVATE repo requires Enterprise — that's why the dashboard lives in a
  separate public repo. Don't try to enable Pages on the private pipeline repo.
- The pipeline repo's Action uses `persist-credentials: false` and
  `permissions: contents: read` (hardened). It does NOT push to itself; it pushes to
  the public repo via the SSH deploy key. If you ever want it to commit to its own
  repo, you'd need to flip both of those.
- Workflow permissions (private repo → Settings → Actions → General) can override the
  per-workflow `permissions:` block. Currently not needed for the dashboard (deploy
  key handles the cross-repo push), but noted in case.
- Google Calendar ID / Form ID are hardcoded in `form_dropdowns.gs` — a reason the
  pipeline repo is kept private.

## User's environment (for giving terminal instructions)
- Windows, PowerShell. Python 3.15 via Python Manager (`pymanager.exe`).
- Use `python` (not `python3`), `python -m pip`. Files download to
  `$env:USERPROFILE\Downloads` — `cd` there first before running a downloaded file.
- Repo files are pasted manually into chat (the `add_repo` tool couldn't link the
  GitHub account).

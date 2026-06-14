# 4Cardio
A two-sided prototype fixing the broken Phase 3 to Phase 4 handover in UK cardiac rehab. Clinicians find BACPR Phase 4 providers and send secure in-platform referrals via an AI-assisted transfer form; providers manage verified listings in a self-maintaining directory that retires stale entries on its own. Prototype, synthetic data.

# Cardiac Rehab Phase 4 Referral & Self-Maintaining Directory

> A demo/prototype that fixes the broken handover between **Phase 3** (NHS-funded, supervised cardiac rehabilitation) and **Phase 4** (ongoing community exercise run by BACPR-qualified instructors). Built for the UK cardiac rehab pathway.

> ⚠️ **Prototype — not for clinical use.** All clinical data is synthetic, authentication is mocked, and no real patient information is used or stored.

---

## The problem

When a patient finishes NHS Phase 3 cardiac rehabilitation, they should move smoothly into Phase 4 community exercise. In practice that handover is broken:

- **The national provider directory rots.** Phase 4 instructors are self-employed and self-report changes, so listings go stale — clinicians refer patients to programmes that closed years ago.
- **Matching is crude.** Straight-line postcode radius sends patients to unreachable locations, and virtual programmes are jumbled in with in-person ones.
- **The referral is analogue.** The BACPR Transfer Form is hand-written, printed and posted, because community instructors have no secure NHS.mail to receive patient data.

The result is delay, lost referrals, and patients dropping out of care at the moment continuity matters most. **Supply isn't the bottleneck — the platform is.**

## What this is

A two-sided web app with a **clinician side** and a **provider side** that share the same data, so a referral made by a clinician lands directly in the chosen provider's inbox. The directory is **self-maintaining**: a provider's visibility is computed from whether they're actually taking patients, not from anyone's unpaid admin.

---

## Features

### For clinicians

- **Provider directory** — search and browse Phase 4 providers, with filters including **step-free / wheelchair access** and a clean separation between **virtual** and **in-person** programmes.
- **AI-assisted transfer form** — auto-fill the BACPR Phase 4 Transfer Form from free-text Phase 3 clinical notes (typed or dictated via voice). Extracted data is structured as **FHIR** behind the scenes.
- **Manual questionnaire alternative** — a structured, click-through way to complete the same form for clinicians who'd rather not dictate. Can pre-populate from an exemplar patient for a fast walkthrough.
- **Secure in-platform referral** — send the completed referral to a chosen provider. Patient data is delivered inside the platform, never emailed, and never exposed in the public directory.

### For Phase 4 providers (BACPR instructors)

- **Mode switch + mock login** — toggle between the clinician and provider areas; log in as a demo provider (no real authentication, no real passwords).
- **Profile / listing management** — edit your own listing, including **service location(s)** and an **accessibility** section (step-free / wheelchair access, accessible toilets, accessible parking, hearing loop, and free-text notes), which surface as tags on the public directory card.
- **BACPR verification workflow** — submit your qualification → status shows **"Pending verification"** → a BACPR/NACR admin approves it in-platform → a **"Verified" badge** appears. This digitises and tracks a process that today happens over email and is forgotten.
- **Referral inbox** — receive referrals from clinicians and **accept** them; accepting keeps your listing Active.
- **7-day transfer-form download window** — once a referral is accepted, a **"Download BACPR transfer form (PDF)"** button appears with a visible countdown. After 7 days the download expires (a demo control lets you simulate the deadline passing to show both states).

### The self-maintaining directory (the core idea)

- A provider's status is **computed from real activity**, cycling **Active → Quiet → Dormant**.
- A **tri-monthly "confirm your details" reminder** is the single nudge: respond and you reset to **Active**; ignore it past the threshold and you drift to **Quiet**, then **Dormant**.
- **Dormant providers drop off search**, so clinicians only ever see live programmes.
- Crucially, the actions that keep the directory alive (accepting a referral, confirming a renewal) are **by-products of normal use** — there's no separate, unpaid admin job to keep listings current.

---

## Tech stack

- **React + Vite** single-page app, deployable on **Vercel**
- **NHS.UK design system** for styling throughout
- **localStorage** for state persistence, seeded from JSON data files (no database)
- **Anthropic API (Claude)** for the clinical-notes extraction, called only through a **Vercel serverless function** (`/api/extract`) so the key never reaches the browser — with a **built-in fallback so the app works fully even with no key set**
- **Web Speech API** (browser-native) for voice dictation — no extra packages or keys

---

## Getting started

> Requires [Node.js](https://nodejs.org/) (LTS recommended).

```bash
# clone
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>

# install
npm install

# run locally
npm run dev

# production build
npm run build
```

### Optional: enable live AI extraction

The app runs fully without an API key thanks to the baked-in fallback. To enable live extraction, set an environment variable (locally in a `.env` file, or in your Vercel project settings):

```
ANTHROPIC_API_KEY=your-key-here
```

### Deploy

The app is designed to deploy on **Vercel** as-is. The serverless function in `/api` is picked up automatically; add `ANTHROPIC_API_KEY` as a Vercel environment variable if you want live extraction.

---

## Important notes

- **This is a prototype**, intended to demonstrate a workflow — not a production or clinical system.
- **All clinical data is synthetic.** No real patient-identifiable data is present anywhere.
- **Authentication is mocked.** There are no real accounts or passwords.
- **No patient-identifiable data ever appears in the public directory** — it only exists inside an authenticated provider inbox.
- Styling uses the **NHS.UK design system**, but this project is **not affiliated with, endorsed by, or an official product of the NHS, BACPR, or NACR**.

---

## License

Released under the **MIT License** — see [LICENSE](./LICENSE). You're free to use, copy, modify, and distribute it, provided the copyright and licence notice are kept. It comes with no warranty (sensible for a prototype).

---

## Acknowledgements

- The UK cardiac rehabilitation pathway and **BACPR** standards that frame the problem.
- The **NHS.UK design system** for the interface styling.
- The **National Audit of Cardiac Rehabilitation (NACR)** context that motivated the self-maintaining directory.

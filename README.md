# Going Steady Health

A no-cost health app: log less, decide better. No ads, no trial, no
paywall. Should I have this?, My Budget, Add now, My Trail, Ask,
Meal ideas, Together, and My Team in one place. General education
and personal tracking only — not medical advice.

Check first. Choose well. Decide before you eat.

If you share logs with your doctor, you choose what to share. You see
exact text first. Nothing ever sold.

A fresh install has been proven end to end (December 31, 2026).
Already have Going Steady Health? Ask your Muse to update — it
prompts before installing, never silently, and keeps your entries
and settings.

Going Steady Health is a no-cost app for ages 18 and above.

## How to get it

Get it here first: https://muse.ai/s/get-goingsteady-health-fxf6rbxoxjxipah/3r2HjJ_2BL5krCA8bPgEmo3LjbeT2Vj8gknqWlzee6I

You'll need Muse first: https://muse.ai/join — then follow the
Get page, which walks you through copying one prompt into Muse.
Muse may ask you to tap **Allow once** twice and show a
third-party-code warning — tap Allow once, then Yes to install.
Mostly waiting; you can leave and come back. Then open Going Steady
Health and follow the setup.

- Setup video: https://youtu.be/2kS7FVSDXwA
- Tutorial: https://youtu.be/3QqP7tRiizk

## What's new

### 2027.01.02 — January 2, 2027

Together now has its own card on Home. Connect with a code: one of you shows a code, the other enters it, and you share only the dots you choose. Invite-and-accept is not available yet.

This update also fixes a problem that could stop Going Steady from recognizing an available update.

- **Ask, personal:** "Before I call it" asks at most three checks
  that could change the answer, names what it used, and never
  predicts an A1C value.
- **My Budget Summary:** Summary rows register today's values —
  Movement, Muscle, Classes, Sleep, and the rest show what you
  added instead of pointing at another tab.
- **Move ideas:** Balance today can stay blank, and Floor only and
  Planks only filters narrow the ideas to what fits today.
- Together is manual codes, truthfully labelled: connect with a
  code across phones, share only the dots you choose, exact
  preview first. A connection you already made with a code stays
  connected, with the same partner and chosen dots.

Current release: 2027.01.02 (`goingsteady-health-2027.01.02.zip`).
SHA-256: `7c33d9efef702ceea0ae1de6e77afb90650574be79bdac5b1d5a3eb7ea79c6e8`

## Install notes for Muse

- Download and verify the signed manifest and release zip in staging
  outside `ts-spaces`. Fail closed: build `allowed_signers` from the
  pinned publisher key, verify with
  `ssh-keygen -Y verify -I goingsteady-publisher -n file`, and compare
  the fingerprint to
  `SHA256:6OVQGrD82Jf4ppuageX6LR6ie4pGTKtMTtNvl6VjVb4` before trusting
  any manifest field. Check the package hash and every file hash
  before building. Stop on any mismatch — do not install.
- Verify before extraction. The in-zip manifest's
  `package_sha256: null` is expected; the signed feed manifest is the
  one that attests to the package.
- Never copy or extract the source into `ts-spaces`, and never
  pre-place a source folder under the app's original slug. A folder
  that exists before the space is registered makes the builder
  allocate a suffixed slug, and clearing/retrying then blocks the name.
- First create/register the space through the builder with display
  name **Going Steady Health** and let the builder allocate the slug.
  Then import the verified release into that registered space.
- If the allocated slug differs from the source identity, adapt the
  source identity to the new slug. Never clear and retry the same name.
- Keep progress plain for the person installing: "Verified. Building —
  a few minutes, you can leave and come back." No slug, folder, or
  error narration unless install actually fails.

Updates are checked only with your consent, against the signed
`manifest.json` in this repo (publisher fingerprint
SHA256:6OVQGrD82Jf4ppuageX6LR6ie4pGTKtMTtNvl6VjVb4). Updates prompt before installing, never silently.

Created by the product owner. © 2026 GoingSteadyApps. All rights reserved.

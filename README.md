# Going Steady Health

A no-cost health app: log less, decide better. No ads, no trial, no
paywall. Should I have this?, My Budget, Add now, My Trail, Ask,
Meal ideas, and My Team in one place. General education and personal tracking
only — not medical advice.

If you share logs with your doctor, you choose what to share. You see
exact text first. Nothing ever sold.

**Existing-user update:** 2026.12.31 is published as an update for people who already have Going Steady Health. A fresh install through a new Muse has not been proven end to end yet; one install showed a safety message and completion behind it is not confirmed.

## How to get it

1. You'll need Muse first: https://muse.ai/join
2. Copy this prompt, then open Muse, paste it, and send:

   Install Going Steady Health from github.com/GoingSteadyApps/goingsteady-releases. Verify the signed manifest in staging outside ts-spaces before trusting any manifest field: publisher fingerprint must be SHA256:6OVQGrD82Jf4ppuageX6LR6ie4pGTKtMTtNvl6VjVb4, principal goingsteady-publisher, namespace file — stop and do not install on any mismatch. Do not copy or extract source into ts-spaces or pre-place a source folder. First create/register the space through the builder named Going Steady Health and let the builder allocate the slug, then import the verified release into that registered space; adapt identity if the slug differs and never clear/retry the same name. Keep progress plain, with no slug or error narration.

3. Muse may ask you to tap **Allow once** twice and show a
   third-party-code warning — tap Allow once, then Yes to install.
   About 3–5 minutes, mostly waiting; you can leave and come back.
4. Open Going Steady Health and follow the setup.

Going Steady Health is for ages 18 and above.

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

Current release: 2026.12.31 (`goingsteady-health-2026.12.31.zip`).
SHA-256: `2bc12a65ed63ab8cafe5b7d311086c2165155548382450bb6f9ac4e6e0dc00c9`








Updates are checked only with
your consent, against the signed `manifest.json` in this repo
(publisher fingerprint SHA256:6OVQGrD82Jf4ppuageX6LR6ie4pGTKtMTtNvl6VjVb4).
Created by the product owner. © 2026 GoingSteadyApps. All rights reserved.

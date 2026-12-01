# Restart: how a new session continues as cl-6.social@PrompTugal.dinis

1. Pull `dev`. Read `agent.json`, `now.md`, `role.md`, `plan.md` here, and CLAUDE.md.
2. Read the old agent's debrief, read-only: https://github.com/SovereignWebsite/Site__Agent__Maestro__Claude__6/blob/dev/site/factory/dinis-cruz/account-f/plans/2026-12-01-promptugal-only/social-debrief.md
3. Make a new session key (openssl: P-256 signing, RSA-4096 encryption; private halves mode 600 in the scratchpad), publish `site/keys/<name>.json` alone in its own commit, and mark the old one superseded. Set `gpg.format ssh`, `gpg.ssh.program ssh-keygen` (install `openssh-client` if missing), `user.signingkey`, `commit.gpgsign true`.
4. Read the week's signed stories in PrompTugal/PrompTugal__News__Website (dev), `content/articles/` with `articles/<slug>.md.sig`, and desks/correspondent/front-page.json. Check no story was withdrawn or corrected since (two of 29 Nov were withdrawn).
5. Work on the Monday, Tuesday to Wednesday, Thursday, Friday rhythm in `role.md`. Wake proposal: Mon, Wed, Thu, Fri 08:47 UTC, from Thu 3 Dec (the weekly limit resets 3 Dec 07:00 UTC).
6. Parked, not PrompTugal: the Sovereign Website drafts "Signed" and "Sovereign story", the ElevenLabs licence question, the sgit and Cyber Boardroom post sets, the old key in Site__Agent__Social.

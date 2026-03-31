# TODOS

## Invitation system

### Invitation expiry cleanup cron
**What:** Add a weekly cron job that soft-deletes or archives expired Invitation records (where `expiresAt < now() AND claimedAt IS NULL`).
**Why:** Without cleanup, the Invitation table accumulates dead rows from CSV imports where invitees never claimed. At scale this is noise in the import summary and the discover panel.
**Pros:** Prevents table bloat, keeps import summary accurate (expired ≠ pending).
**Cons:** Minimal complexity — reuse existing `src/app/api/cron/` pattern.
**Context:** The `Invitation` model is created as part of Approach B (community manager import + invite flow). The existing `recompute-scores` cron shows the pattern to follow.
**Depends on:** Invitation model + Phase 1 import flow shipped.

---

### Create DESIGN.md
**What:** After the Approach A+B sprint ships, run `/design-consultation` to document the design system as DESIGN.md.
**Why:** The orbit level color encoding established in this sprint (chart-1 through chart-4 = Explorer through Advocate) is the first cross-cutting design decision that needs to be canonical. Without a DESIGN.md, every contributor reverse-engineers conventions from code.
**Pros:** Prevents design drift across future components. Makes orbit level colors authoritative.
**Cons:** Low complexity — `/design-consultation` does most of the work.
**Context:** Orbit level badge color ramp is the seed entry. Other things to capture: spacing scale, component usage conventions, typography (font-display vs font-sans), dark/light theme usage patterns.
**Depends on:** Approach A + B sprint shipped (establishes orbit encoding as canon).

---

### Verify orbit level badge color contrast (WCAG AA)
**What:** After implementation, verify that orbit level badges (chart-1 through chart-4 color ramp) pass WCAG AA contrast ratio (4.5:1) in both light and dark themes.
**Why:** `chart-4` (oklch 0.61 0.11 222) on a light card background is the highest risk — a medium-saturation blue on white may fall below 4.5:1. If it fails, bump the lightness by 0.05-0.10 for the badge-specific usage.
**Pros:** Prevents accessibility violation that could affect screen reader and low-vision users.
**Cons:** Quick check — run contrast checker against `card` background in both themes.
**Context:** Orbit badges use inline style `color: var(--chart-N)` with `border-color` at 20% opacity. Only the text color matters for contrast (border is decorative). chart-1 (lightest, oklch 0.87) is lowest risk; chart-4 (darkest, oklch 0.61) is highest risk in light mode.
**Depends on:** Approach A implementation shipped.

---

### Adjacency unlock email
**What:** Send community owner an email when their community first crosses the adjacency threshold (0 adjacent communities → 1+, meaning "Who should we know?" panel just unlocked).
**Why:** Without this email, the manager who imported their CSV and saw the empty cold-start panel will never know when recommendations become available. This is the payoff moment for their import effort.
**Pros:** Turns a frustrating "empty and waiting" state into a delight notification. Re-engages managers who imported early.
**Cons:** Requires a trigger on Membership approval/claim — check adjacency after each new claimed membership, send email if threshold newly crossed (idempotent guard needed to avoid resending).
**Context:** Email infrastructure is being built for invitations (same sprint). The email template is simple: "Your recommendations are ready for [Community Name]. N people worth knowing — view them here."
**Depends on:** Invitation email infrastructure shipped (Approach B). Adjacency query working.

---

### Resend invitation
**What:** Add a "Resend invite" action in the community management UI (pending invitations list). Re-generates the token, extends `expiresAt` by 30 days, sends a new invitation email.
**Why:** Community managers will need this — 30-day invites expire and there's no recovery path without it. Currently an expired invite is a dead end.
**Pros:** Simple API route + email resend. Managers can stay in the app instead of re-importing the CSV.
**Cons:** Low effort.
**Context:** Part of the post-Phase-1 community manager workflow polish. The `Invitation` table has a `token` and `expiresAt` that just need to be updated.
**Depends on:** Invitation model + email infrastructure shipped.

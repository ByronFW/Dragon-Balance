# Dragon Boat Club App — Specification

## Vision

The default tool every dragon boat club uses to manage athletes, balance boats, and run training sign-ups — with smooth, intuitive UI that earns user, athlete, and coach retention.

## MVP Core Loop

Initial release is intentionally narrow:

- WeChat Mini Program only, **DB22 boat configuration only**.
- WeChat login plus athlete profile (laterality spectrum, weight, skill).
- Coach creates training sessions; athletes sign up / withdraw.
- Coach views roster with left / right / flex breakdown.
- Basic auto-balance: simplified torque model (generic hull) + laterality + skill pairing.
- Coach tag system: position locks (drummer / steerer), role tags.
- Visual boat diagram (read-only, tap for athlete detail).
- Confidence rating (auto-calculated from session count).
- **Multi-tenant data model from day one** — athletes join clubs even while the UI is single-club.

## Problem Statement

Dragon boat clubs run on spreadsheets, group chats, and coaches' intuition. Pain points cluster around three actors:

**Athletes**
- Message coaches individually to sign up for training or races.
- Registration info (passport, emergency contacts) lives in scattered docs that are never up to date.
- Profile changes (paddler preference, weight) never propagate.

**Coaches**
- Tacit intuition vs. algorithmic calculation when balancing.
- Unconscious bias and preference skew lineup decisions.

**Boat balancing**
- Done by gut feel; weight distribution, side preference, and skill pairing are rarely optimized together.
- When algorithmic, often reduces to simple left/right balancing with no other weighted considerations.

The opportunity is a single Mini Program / web app that lives inside WeChat, providing a single source of truth for athlete data and a physics-based torque model that optimizes boat balance beyond simple left-right weight matching.

## User Roles

- **Athletes** sign up through the WeChat mini program, maintain their profile, and view assigned lineups. Goal: lessen friction, avoid re-entering info.
- **Coaches** log in via web app or mini program to create training sessions, review rosters, generate optimized lineups using the torque model, and manually override assignments. The coach flow is the most important user-friction relationship and must be seamless.
- **Club Admin** (future, not in MVP scope) manages club-wide settings, multiple coaches, and billing.

## UX Philosophy

- **Sub-three-second onboarding** from cold launch to first sign-up.
- **One screen per action** — no multi-step wizards where one screen works.
- **Coach dashboard is not an athlete app.** Distinct surfaces, distinct information density.
- **Progressive disclosure** on profile setup; essentials first, rest collectable later.

## Core Features

- Athlete onboarding via WeChat with minimal privacy footprint.
- Coach roster management and real-time athlete sign-up tracking.
- Physics-based boat balancing factoring in paddler weight, laterality, skill level, and seat distance from hull center of mass.
- Tag system for position locks and roles.
- Visual boat diagram (read-only in MVP).
- Confidence rating auto-derived from attendance.
- Multi-tenant architecture supporting multiple clubs.

## Athlete Onboarding Flow

1. Cold launch triggers WeChat privacy check.
2. Privacy Protection Dialog appears with link to full privacy policy and agree button — user cannot proceed without consent.
3. Upon agreement, WeChat Login executes silently via `wx.login()` and backend code exchange for `openid` and `session_key`.
4. Profile Setup begins with progressive disclosure: name, WeChat account name, profile picture, birthday, weight, side preference (slider), skill level, and preferred seat zone.
5. Profile can remain incomplete — athlete lands on home screen anyway with non-blocking banner to complete it later.

## Privacy and Compliance

- **Collected data**: name, WeChat account name, profile picture, birthday, weight, side preference, skill level, preferred seat zone.
- **Privacy Manifest JSON** submitted with mini program declaring profile picture access as sensitive.
- **Privacy Policy Document** justifies collection of each field.
- **User Disclosure Modal** at onboarding shows what's being collected and why.
- **No passport, no phone number required for phase one.** (Passport collection appears in earlier ideation; deliberately excluded from phase one to minimize privacy footprint.)

## Athlete Registration and Profile

- WeChat auth automatic via Mini Program login — no passwords.
- Guided profile setup order: name → birthday → profile photo → weight (kg) → side preference → skill level → preferred seat zone.
- Skill level: beginner / intermediate / advanced / elite (stored 1–5).
- Preferred seat zone: front / middle / back / no preference.
- Speculative (out of MVP): paddle cadence / power rating — metric gauging approach TBD (ergo tests, in-boat sensors, self-report).

## Training and Event Sign-Up

**Athlete view**
- Clean feed of upcoming sessions, sorted by date.
- Card shows type (training vs. race), date, time, location, spots remaining.
- Tap to sign up → instant confirmation.
- Tap again to withdraw (within coach-configurable cutoff window).
- Visual distinction between training and race events (color, icon).

**Coach view — session creation**
- Create session: type, date, time, location, capacity, withdrawal cutoff.
- Duplicate previous session (most training sessions repeat weekly).
- Edit or cancel a session — cancellation notifies signed-up athletes.

**Coach view — roster**
- Per-session list of signed-up athletes.
- Quick stats: total count, L/R/flex split, average weight, skill distribution.
- Export roster (future: share to WeChat group as formatted message; PDF/CSV from web app).

## Physics-Based Boat Balancing Engine

### Inputs
Per athlete: weight, laterality score, skill level, seat zone preference, confidence rating (derived), and — future — paddle power.

### Torque Model
Boat balance is calculated as the sum of torque **moments** around the hull center of mass rather than raw weight. Each seat contributes:

```
moment = athlete_weight × distance_from_center
seat_score = moment + (side_preference_adjustment × skill_level_factor)
```

Consequences:
- Two 80 kg paddlers in Row 1 left and Row 10 right do **not** cancel — the lever arms differ.
- Heavier paddlers near the center of mass have less destabilizing effect than lighter paddlers at the extremes.
- **Front-to-back trim (bow/stern pitch) is a separate axis from left/right roll; both must be optimized.**

Algorithm minimizes net torque across both axes while respecting athlete preferences and skill distribution. Returns ranked seat assignments and overall balance score.

### Laterality Spectrum
Laterality is **not binary L/R**. Canonical storage is `side_preference` as a float 0–1 (see schema). UI may render as a slider; equivalent conceptual buckets are Strong Left → Prefer Left → Either → Prefer Right → Strong Right.

### Hull Data Staging
The torque calculation requires knowing seat positions relative to the hull's center of mass; this varies by manufacturer and model (e.g., an IDBF-licensed DB22 from Champion differs from other manufacturers).

- **v1 (MVP)** — Simplified model: assume uniform hull, compute seat distance from geometric center. DB22 only.
- **v2** — Manufacturer partnerships with IDBF-licensed builders for exact geometry.
- **v3** — Empirical refinement from real-world club data.

### Tag System
Coach-assigned tags on athletes and seats:
- **Position** — pre-filled seat locks.
- **Role** — pacer type, drummer, steerer.
- **Pair** — athletes to seat together (scoped; may be deferred).
- **Custom** — free-form.

### Visual Boat Diagram
Read-only in MVP. Tap a seat to see assigned athlete detail. Future: drag-to-reassign.

### Confidence Rating
Auto-calculated from session attendance count. Not self-reported.

### Drummer and Steerer Handling
Treated as position locks via the tag system; excluded from the general paddler torque pool but contribute mass to trim calculations. Full handling scoped post-MVP.

### Algorithm Architecture
Placeholder — concrete solver (constraint satisfaction vs. optimization vs. heuristic search) to be chosen during implementation.

## Technical Architecture — Phase One

Tencent Cloud Ecosystem:

- **CloudBase** serverless functions handle WeChat authentication and all API logic.
- **TencentDB PostgreSQL** hosts athlete profiles, rosters, training sessions, and lineup data.
- WeChat mini program calls CloudBase functions via `wx.request()`.
- Web app calls CloudBase functions via standard HTTPS.
- All within Tencent ecosystem for streamlined ICP filing and WeChat integration.

## CloudBase Function Structure

| Function | Purpose |
|---|---|
| `createAthlete` | Saves profile data to TencentDB |
| `getAthleteProfile` | Retrieves athlete info |
| `createTrainingSession` | Sets up a session for sign-ups |
| `signupSession` | Adds athlete to session |
| `generateLineup` | Runs torque model and returns optimized seat assignments |
| `updateLineup` | Allows coach override |

Each function validates WeChat `openid` for auth and logs all mutations.

## TencentDB Schema

### Athletes
- `openid` (primary key)
- `name`
- `wechat_account_name`
- `profile_picture_url`
- `birthday`
- `weight_kg`
- `side_preference` (float 0–1)
- `skill_level` (1–5)
- `preferred_seat_zone`
- `confidence_rating` (derived from attendance count)
- `created_at`

### TrainingSessions
- `session_id`
- `club_id`
- `date_time`
- `boat_type` (DB22 only in MVP)
- `capacity`
- `withdrawal_cutoff`
- `created_by_coach_id`

### Rosters
- `session_id`
- `athlete_openid`
- `signed_up_at`

### Lineups
- `session_id`
- `seat_position`
- `athlete_openid`
- `torque_balance_score`
- `generated_at`
- `manually_overridden`

### Tags
- `tag_id`
- `athlete_openid` (nullable — seat-scoped tags use `seat_position`)
- `session_id` (nullable — profile-level tags are session-independent)
- `seat_position` (nullable)
- `tag_type` (position / role / pair / custom)
- `tag_value`

## Multi-Tenant Architecture

- Each club gets a unique `club_id`.
- All data partitioned by club — rosters, sessions, lineups isolated.
- Coaches authenticate to a specific club.
- Athletes can join multiple clubs via separate sign-ups.
- Billing and access control managed at club level.
- Multi-tenant data model is live from MVP even though UI surfaces a single club.

## Coach Web App Interface

- Separate login system for coaches using email plus password or single sign-on.
- Coaches access same CloudBase functions as mini program athletes.
- Web app shows real-time roster for upcoming sessions.
- Displays generated lineups with torque balance scores.
- Allows manual seat reassignment with one-click override.
- Exports lineups to PDF or CSV.

## Future State: Database Decoupling

Phase two decouples TencentDB to an external provider such as **AWS RDS or Google Cloud SQL** for international CDN optimization. CloudBase functions remain on Tencent and continue handling WeChat auth — they simply point to the new external database connection string. No WeChat mini program reapproval required. International web app gains low-latency access via global CDN fronting the external database.

*(Earlier ideation also mentioned Supabase for non-WeChat / international clubs; superseded by the AWS RDS / Google Cloud SQL path above.)*

## Deployment and Rollout

- Phase one targets China with Tencent ecosystem.
- ICP filing handled by Tencent Cloud directly — no separate bureaucracy.
- CloudBase mini program submitted to WeChat with privacy manifest JSON and sensitive field declarations.
- Web app deployed separately with coach authentication.
- Database backups configured on TencentDB with point-in-time recovery.

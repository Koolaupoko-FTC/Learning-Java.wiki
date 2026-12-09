# Youth Robotics Team — Mentor Wiki

> Home page. Pages link with `[[Page Name]]`. Anything marked **TBD** is a stub to fill in later.

## Pages
| Page | Status |
|---|---|
| [[Roadmap]] | Draft v1: all five tracks at a high level |
| [[Coding Track]] | Draft v1: concepts, units, reusable routines |
| [[Coding Drills]] | Draft v1: exercises, sim first, then robot |
| [[CAD Track]] | Draft v1: Onshape primary; units, drills, sim export routes |
| [[Learning Resources]] | Draft v1: videos, reading, sims and hands-on, per track |
| [[Simulation Track]] | **TBD**: detail page (outline in Roadmap; export rules in CAD Track) |
| [[Program Management and HR Track]] | Draft v1: levels, units, HR practices, templates |
| [[Team Roster and Skills Matrix]] | **TBD** |

## Repo map
The wiki is the hub. Each track page links to the repo where its work lives; the repo's README shows the same page, so you can move between "read about it" and "do it" in one click.

| Wiki page | Repo | Status |
|---|---|---|
| [[Coding Track]] | [Learning-Java](https://github.com/Koolaupoko-FTC/Learning-Java) (README) | ✅ Live |
| [[Coding Drills]] | [Learning-Java/drills](https://github.com/Koolaupoko-FTC/Learning-Java/tree/main/drills) | ✅ Live (move to its own `coding-drills` repo once created) |
| [[CAD Track]] | [Learning-CAD](https://github.com/Koolaupoko-FTC/Learning-CAD) (README) | 🟡 Repo exists; README waiting on write access |
| [[Simulation Track]] | `simulation` | ⏳ Repo not created yet |
| [[Program Management and HR Track]] | [Learning-Program-Management](https://github.com/Koolaupoko-FTC/Learning-Program-Management) (README) | 🟡 Repo exists; README waiting on write access |
| Robot code | `robot-2027` (FtcRobotController fork) | ⏳ Repo not created yet |
| [[Home]] / [[Roadmap]] / [[Learning Resources]] | This wiki (later also the org profile in a `.github` repo) | ✅ Live |

Quick start: [FTC Android Setup video](https://www.youtube.com/watch?v=_ZIYtNadJBo&list=PLRHdgFNRLyaPiZ5rvINwMmGMHEIL9usla)

## Decisions
- **CAD:** the students have Autodesk Fusion and Onshape. **Onshape is primary**: the students find Fusion's slow uploads off-putting. Fusion is used only as the bridge into Synthesis.

## Confirmed
- **Program:** FIRST Tech Challenge (FTC). The 2026–27 game is **BIOBUZZ** (FIRST CANOPY season).
- **"REV2"** = the desktop environment that works with the REV Control Hub (robot runs the FTC SDK). **TBD:** exact product name/version; confirm hardware and drivetrain.
- **Language:** Java.
- **GitHub:** team org is **Koolaupoko-FTC** (github.com/Koolaupoko-FTC). SSH access verified 2026-12-04 (account `shion-tempest`). Repos (all public): `Learning-Java`, `Learning-CAD`, `Learning-Program-Management`.

## Working assumptions (please confirm)
- **"REV-supplied simulator":** REV doesn't ship one. The likely candidate is **FTCSim** (ftcsim.org, from FIRST Canada; Blocks + OnBot Java in the browser). **TBD:** confirm with the juniors.
- **IDE:** New students start in OnBot Java, and the team codebase lives in Android Studio + Git. **TBD:** confirm.

## Team snapshot
- ~8 students: 2 experienced juniors, the rest new (mix of junior high and high school).
- The two veterans are buried in tech debt and have no time to teach. **Bus factor = 2**, and both graduate in ~18 months.

## Open questions
- [x] CAD software in use: Fusion + Onshape, with Onshape primary
- [ ] Does the team already have an Onshape Educator Plan / team workspace?
- [ ] Is there an existing robot CAD model, and in which tool?
- [ ] Meeting cadence and length?
- [ ] Student laptops: Chromebooks or Windows/Mac?
- [ ] Is the codebase in Git / GitHub today?
- [x] Repos created: Learning-Java, Learning-CAD, Learning-Program-Management
- [x] GitHub home for this wiki: Learning-Java wiki in the Koolaupoko-FTC org
- [ ] Create the remaining repos (see Repo map); the hub may later move to the org profile
- [ ] Remaining competition dates this season?

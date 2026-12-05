# Roadmap

Back to [[Home]] · Resources for every track: [[Learning Resources]]

## Design principles
1. **Protect the veterans.** Juniors don't teach classes. Each gets one small, fixed duty (≈15 min per meeting): review new students' code, or demo one thing they built. Mentors and curated online material do the teaching.
2. **The simulator is the classroom; the robot is the lab.** Robot time is the scarcest resource, so new students learn on the sim and earn robot time by passing a check-off.
3. **Ladder, not lecture.** Each student moves Apprentice → Contributor → Owner in a track. An Owner is expected to teach the step below them, so teaching capacity grows each season.
4. **Every lesson ends in an artifact:** a merged pull request, a CAD part, a sim video, or a portfolio-ready log entry.
5. **Mixed modes.** Every unit uses at least three of Watch / Read / Play / Build / Teach (see [[Learning Resources]]).
6. **Two speeds.** Survival mode for the rest of this season, then development mode in the off-season.

## Timeline at a glance
| Phase | When | Goal |
|---|---|---|
| **0: Survival onboarding** | Now → end of season | New students productive on the sim and in Onshape; veterans unblocked |
| **1: Foundations** | Season end → ~May | Everyone reaches Contributor in Coding + one other track |
| **2: Off-season build** | ~May → Aug | Design in Onshape, simulate, and build a practice bot end-to-end |
| **3: Season ready** | Aug → Kickoff (Sept) | Owners named per subsystem; succession plan for the graduating juniors |

---

## Track 1: Java coding (FTC SDK on REV Control Hub)
Detail: [[Coding Track]] · [[Coding Drills]]

| Level | Can do | Check-off |
|---|---|---|
| Apprentice | Read and modify a TeleOp; variables, if/else, loops, methods | Changes drive speed scaling in the sim and explains why |
| Contributor | Write OpModes from scratch; encoders, IMU, servos, a hardware class, simple autonomous | Autonomous routine passes in the sim, then on the robot |
| Owner | State machines, PID/feedforward, odometry/path following, code review | Owns a subsystem and reviews others' PRs |

Video spine: Brogan Pratt's *Learn Java for FTC* series. Text spine: Alan G. Smith's *Learn Java for FTC*.

## Track 2: Emulation and simulation
Detail: [[Simulation Track]] (**TBD**) · CAD-side export rules: [[CAD Track]]

| Job | Question it answers | Tool |
|---|---|---|
| **Code simulation** | "Does my OpMode logic work?" | **FTCSim** (browser; Blocks + OnBot Java) → **virtual_robot / vr_physics** (real Java in Android Studio) |
| **Quick design checks** | "Does it fit, collide, or bend?" | **Onshape itself**: animate mates, mass properties, FEA |
| **Design simulation (drive it)** | "Is this design worth building?" | **Autodesk Synthesis**, reached via Onshape → STEP → Fusion (re-add joints) → Synthesis Exporter |
| **Physics simulation (advanced)** | "Will it tip? Stall? How does a controller behave?" | **onshape-to-robot** → URDF / SDF / MuJoCo → PyBullet, MuJoCo, Gazebo, Isaac Sim |

Sequence:
1. **Apprentice:** FTCSim guided onboarding; [[Coding Drills]] Level 1–2 there.
2. **Contributor:** Onshape checks on every design; one trained sim owner takes a drivetrain through Synthesis and compares two designs on the BIOBUZZ field.
3. **Owner:** run a design review using sim evidence. Interested students try the onshape-to-robot route with a mentor.

**Caveat:** Synthesis code simulation runs through WPILib (FRC), so use it to judge designs and drive them, not to run FTC code.

## Track 3: CAD (Onshape primary)
Detail: [[CAD Track]]

Onshape is the team tool: browser-based, no slow uploads, live collaboration, FTC parts libraries. Fusion is used only as the bridge into Synthesis.

| Level | Skills | Check-off |
|---|---|---|
| Apprentice | Sketches, constraints, extrude/revolve, a single part from a drawing | Model a REV bracket from its spec sheet |
| Contributor | Assemblies, mates and mate connectors, parts libraries, configurations, drawings | Assemble the current drivetrain from library parts |
| Owner | Top-down design, design for manufacture, sim-ready assemblies | Design a mechanism, simulate it, defend it at design review |

## Track 4: Program management (teen-sized)
Detail: [[Program Management and HR Track]] (**TBD**)

| Topic | What it looks like for teens |
|---|---|
| Work breakdown | Robot → subsystems → tasks small enough to finish in one meeting |
| Kanban board | GitHub Projects or Trello: To Do / Doing / Review / Done; one card per person "Doing" |
| Stand-up | 5 min at the start of each meeting: did / doing / blocked |
| Tech-debt budget | ~20% of veteran time goes to paying down debt, and it's visible on the board |
| Documentation | Rotating scribe keeps a running log, distilled into the **15-page Engineering Portfolio** for judging |
| Retros | After each competition: keep / drop / try |
| Version control | Branches + pull requests for code; Versions + Branches in Onshape for CAD. Same idea, taught together |

## Track 5: Human resources (teen-sized)
| Topic | What it looks like for teens |
|---|---|
| Roles and ownership | Skills matrix (who can do what, at what level) and named subsystem owners, plus a "sim owner" |
| Onboarding | A written "first 3 meetings" checklist so newcomers don't depend on a veteran's time |
| Succession | Each junior names and trains one successor before graduating (bus factor ≥ 2 per subsystem) |
| Feedback | Simple, kind, specific; code and design reviews practise this every week |
| Conflict | Disagree about the design, not the person; mentor as tie-breaker; decision log |
| Recognition | Shout-outs at stand-up; credit in the portfolio |
| Youth protection | Follow FIRST Youth Protection Program rules for mentors |

**TBD:** skills-matrix template; short teen-friendly PM/HR videos.

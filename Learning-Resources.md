# Learning Resources (multi-modal)

Back to [[Home]] · [[Roadmap]] · [[Coding Track]] · [[Coding Drills]] · [[CAD Track]]

## Why mix modes
Research doesn't support matching each student to one "learning style." Variety still helps, though: video gives a demonstration, reading gives detail to come back to, sims give fast practice, the robot gives real-world feedback, and teaching makes it stick. Each unit should touch at least three of these modes:

| Mode | Icon | What it's good for |
|---|---|---|
| Watch | 🎬 | First exposure; seeing someone do it |
| Read | 📖 | Reference; detail; going at your own pace |
| Play | 🎮 | Safe, fast practice in a simulator or interactive course |
| Build | 🔧 | Real hardware and real consequences |
| Teach | 🗣️ | Explaining to a peer, which is the Owner-level skill |

> **View counts** are approximate, from search-index snapshots (Nov 2026). They show popularity, not quality. Mentor-preview anything before assigning it.
> Links are only given where verified. Otherwise search the title + channel on YouTube.

---

## Coding (Java / FTC SDK)

### 🎬 Video
| Resource | Channel | Notes | Use in |
|---|---|---|---|
| **Learn Java for FTC** series ([playlist](https://www.youtube.com/playlist?list=PLRHdgFNRLyaPiZ5rvINwMmGMHEIL9usla)) | Brogan M. Pratt (FTC coach) | **Primary video spine.** Recent and well-received on r/FTC. Episodes: Your First Program (~9.8K views), Variables, Selection Statements, Gamepad, DC Motors, Servos, IMU/Gyro, Mecanum, Android Studio Setup | Units 1–7 |
| Introduction to Programming in FTC | Robotics 5040 | ~44K views; good overview | Unit 2 |
| FTC Tutorials: Encoders · Basic Autonomous Program · Android Studio Install | Swerve Robotics | ~40K / 42K / 35K views. Older (2015–16) but the concepts hold; check API details against current SDK | Units 6–7 |
| FTC Starter Robot Java Programming Guide | goBILDA | Vendor walkthrough of a full starter bot | Unit 5 |
| Basic On-Bot Java (series), incl. Ep. 4 Strafing with Mecanum | Team 9862 CTRL ALT DESTROY | ~11K views on the mecanum episode | Unit 3 |
| FTC Autonomous Programming Basics | FIRSTinTexas | ~11K views; long-form (≈52 min) | Unit 7 |
| [FTC 101] How to Start Programming FTC Robots: Blocks vs OnBot Java vs Android Studio | xCeption | Good for the "which tool?" talk | Unit 0 |

### 🎬 PID / control (Unit 9)
| Resource | Notes |
|---|---|
| [Understanding PID Control, Part 1](https://la.mathworks.com/videos/understanding-pid-control-part-1-what-is-pid-control--1527089264373.html) (MATLAB Tech Talk, Brian Douglas) | Intuition first, little math. Widely considered the best intuitive intro |
| [PID Introduction video by WPI](https://docs.wpilib.org/en/2022/docs/software/advanced-controls/introduction/pid-video.html) (Prof. Dmitry Berenson) | Robotics-framed; linked from WPILib docs |
| "PID Control – A brief introduction" (YouTube; ~2M views per index) | Classic short explainer |

### 📖 Read
- *Learn Java for FTC*, Alan G. Smith (free PDF + GitHub examples). The most-recommended text on r/FTC.
- FTC Docs: OnBot Java and Android Studio tutorials; SDK sample OpModes.
- REV *Hello Robot: OnBot Java*.
- Game Manual 0 (gm0): software and control-loop pages.
- ftc-resources.readthedocs.io: curated index.

### 🎮 Play (simulators, no robot needed)
| Sim | Language | Notes |
|---|---|---|
| **[FTCSim](https://ftcsim.org)** (FIRST Canada) | Blocks **and OnBot Java** in the browser; can translate Blocks to Java | **Best first stop.** Guided onboarding; runs on Chromebooks. Recommended on r/FTC. May be what was meant by "REV simulator" (**TBD: confirm**) |
| Virtual Robot Sim ([vrobotsim.com](https://vrobotsim.com)) | Blocks; Java is buggier | Gamepad support, so you can practise TeleOp |
| virtual_robot (Beta8397, GitHub) / vr_physics | Real Java in Android Studio | Closest to the team's real code; Contributor level |

### 🔧 Build / 🗣️ Teach
See [[Coding Drills]]. 🤖 drills are robot-time; L5.5 is a teach-back.

---

## Simulation (CAD → physics)
| Mode | Resource | Notes |
|---|---|---|
| 🎬 | Synthesis YouTube tutorials (linked from [synthesis.autodesk.com/tutorials](https://synthesis.autodesk.com/tutorials.html)) | Export, configure assets, drive |
| 📖 | Synthesis Fusion Exporter codelab | Rules for models that simulate well (e.g. ground one part) |
| 🎮 | Synthesis itself, with preloaded fields | Driver practice and design comparison |
| 📖 | [onshape-to-robot docs](https://onshape-to-robot.readthedocs.io/) (Rhoban) | Onshape → URDF / SDF / MuJoCo. Advanced route; includes a video tutorial (partly outdated) |

⚠️ Synthesis **code** simulation runs through WPILib (the FRC framework). FTC Java won't run in it directly, so use Synthesis to judge the *design* and FTCSim / virtual_robot to test the *code*. Routes from Onshape into each simulator are on [[CAD Track]].

---

## CAD (Onshape primary)
| Mode | Resource |
|---|---|
| 🎮 Interactive course | **Onshape Learning Center**: *CAD Basics*, *Onshape Fundamentals*, and the **CAD for Robotics** curriculum (built for FRC and FTC; some units have FTC-specific documents) |
| 🎬 Video | "Onshape for Absolute Beginners" (Engineering Juice); Onshape's VEX playlist (assemblies and mates transfer directly to FTC) |
| 📖 Read | Onshape "How to Onboard Your FIRST Robotics Team"; gm0 *CAD Tutorial Part 1: Drivetrain in an Hour* |
| 🧰 Libraries | MKCAD FTC Parts Library app; Team 2901's Onshape FTC Parts Library; REV public Onshape models; FTC field models |
| 🔧 Build | Model a REV bracket and check it with calipers; print a part you designed |
| ⚠️ Known gap | Most FTC Onshape tutorials use goBILDA or Tetrix, and REV extrusion mating is a common stumbling block. Use mate connectors (see [[CAD Track]]) |

**Fusion (bridge only):** whoever owns the Synthesis export should follow Autodesk's *Self-paced learning for Fusion*, focusing on importing STEP files and adding joints, plus the Synthesis exporter tutorial.

---

## Version control (Git)
| Mode | Resource |
|---|---|
| 🎮 | **GitHub Skills**: free hands-on courses that run inside real repos |
| 🎬 | *Git & GitHub Tutorial for Beginners*, Net Ninja (12 short parts, ~90 min total). Or *Git Tutorial for Beginners*, Tech With Tim (43 min, one sitting) |
| 🎬 | *Git and GitHub for Beginners: GitHub Desktop* (24 min). Best for junior high students: no command line |
| 📖 | Atlassian Git tutorials (workflows) |

---

## Program management and HR
| Mode | Resource |
|---|---|
| 📖 | gm0 *Being a Team → Team Organization* |
| 📖 | FIRST Resource Library: Team Management resources, FTC Mentor Manual |
| 📖 | **Engineering Portfolio Library** (community archive of award-winning portfolios) |
| 🎬 | REV Robotics YouTube: engineering portfolio videos; r/FTC "Portfolio Workshop" posts |
| 🔧 | Run the team's own Kanban board and stand-ups (see [[Roadmap]]) |
| 🎬 | *Intro to Motors: Speed-Torque Curve* ([video](https://www.youtube.com/watch?v=lIy8C_yAZ3A)), This is Automation: background for the motor health test |
| 🎮 | Spectrum 3847 [Motors and Power](https://spectrum3847.org/training/motors/) interactive course |
| 📖 | FTC Docs Tech Tips: [Battery Care](https://ftc-docs.firstinspires.org/en/latest/tech_tips/tech-tips/tech-tip-battery-care/tech-tip-battery-care.html), [Battery Voltage Sag](https://ftc-docs.firstinspires.org/en/latest/tech_tips/tech-tips/tech-tip-battery-voltage-sag/tech-tip-battery-voltage-sag.html) |
| 📖 | CTR Electronics [Motor Testing Lab methodology](https://motors.ctr-electronics.com/dyno/) (Owner level) |
| 🔧 | Parts / hours / motor logs: see [[Program Management and HR Track]] → *Parts, hours and motor health* |

**Note:** FTC judging now uses a **15-page Engineering Portfolio** (not the old open-ended notebook). Keep a running internal log and distil it into the portfolio.

**TBD:** short teen-friendly videos on Kanban/Scrum, giving feedback, and running a retro.

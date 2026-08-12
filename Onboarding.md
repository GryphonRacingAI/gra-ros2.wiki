# Onboarding & Technical Director Handover

This page is the single entry point for **new Gryphon Racing AI members** and the **outgoing → incoming Technical Director** handover.

Goal: get someone from “just joined” to **running the sim stack and shipping a useful PR** as fast as possible, without rediscovering last year’s tribal knowledge.

Related wiki pages (read these next, don’t duplicate them here):
- [Getting Started](Getting-Started) — Docker / Apptainer / dual-boot setup paths
- [Control](Control) — pure pursuit today, MPPI / MATLAB direction
- [Path Planning](Path-Planning) — sim wiring notes (`/perfect_*` topics)
- [Hardware](Hardware) — ZED 2i + VLP-16 bringup
- [Bag Collection](Bag-Collection) — recorded topics / bag sessions
- [FAQ](FAQ) — GitHub issues labeled `faq`

Code: [GryphonRacingAI/gra-ros2](https://github.com/GryphonRacingAI/gra-ros2)  
Season target stack: **Ubuntu 24.04 · ROS 2 Jazzy · Gazebo Harmonic**

---

## 1. What we are building

Leeds Gryphon Racing AI software for **IMechE Formula Student AI (FSAI)**.

The autonomous pipeline (sim-first) is roughly:

```text
Sensors / Sim
    → Perception (cones from camera / cloud)
    → SLAM (cone map + pose)
    → Path planning (centreline / path)
    → Control (Ackermann / cmd_vel)
    → Vehicle / Gazebo
```

Mission / supervisor glue and vehicle API live alongside that stack. Skim **sections S and D** of the [FSAI 2026 Rules](https://www.imeche.org/docs/default-source/1-oscar/formula-student/2026/rules/fs-ai-2026-rules-v1.pdf?sfvrsn=2) early; all official docs are [here](https://www.imeche.org/events/formula-student/team-information/forms-and-documents).

Season timeline (living): [Mermaid timeline](https://www.mermaidchart.com/d/6cf41ad1-03e0-491a-971d-fa0cd6c3be30)

---

## 2. Learning path (do this in order)

Do **not** try to learn everything before touching the repo. Parallel-track: Linux basics → ROS2 mental model → FSD context → run our sim.

### A. Linux fundamentals (if you are new to the terminal)

- **[Linux Journey (LabEx)](https://labex.io/linuxjourney)** — official free successor to linuxjourney.com. Prioritise: command line, files/permissions, processes, networking basics.
- You need enough fluency to `cd`, edit files, use `git`, read logs, and not fear a broken `PATH`.

### B. Formula Student Driverless context

- **[AMZ-Racing/fsd-resources](https://github.com/AMZ-Racing/fsd-resources)** — community hub: datasets (FSOCO), algorithms (MPCC, planning), sims (EUFS, FSSIM, FSDS), papers, workshops.
  - Start with the README table of contents; bookmark FSOCO + the AMZ full-system paper.
  - Flagship paper also linked from Home: [AMZ Driverless: The Full Autonomous Racing System](https://arxiv.org/pdf/1905.05150) (especially perception / estimation / control sections).
- After you can run nodes: [Accurate Mapping and Planning…](https://arxiv.org/pdf/2202.07008) (also linked from Home) for “where next” ideas.

### C. ROS 2 Jazzy

- Official: [ROS 2 Jazzy docs](https://docs.ros.org/en/jazzy/) — nodes, topics, launches, `colcon`, `ros2 topic` / `ros2 node`.
- Gazebo: [Gazebo Harmonic install](https://gazebosim.org/docs/harmonic/install_ubuntu/) if you dual-boot.

### D. This codebase

- Root [README.md](https://github.com/GryphonRacingAI/gra-ros2/blob/main/README.md) — build + launch commands.
- Package READMEs under `perception/`, `slam/`, `path_planning/`, `control/`, etc. (venv + pip notes matter).

---

## 3. Environment: pick a path

Full detail: **[Getting Started](Getting-Started)**.

| Path | Who | Notes |
|------|-----|--------|
| **Docker** | Beginners / laptop without Ubuntu | Recommended first contact; GUI via X11 (XQuartz / VcXsrv). |
| **UoL Apptainer** | University machines | Preferred on campus; see [GryphonRacingAI/apptainer](https://github.com/GryphonRacingAI/apptainer) / wiki Getting Started. `tasks.json` in repo is written around Apptainer + `/local/data/$USER/...`. |
| **Dual boot Ubuntu 24.04 + NVIDIA** | Serious sim / perception / CUDA | Follow root README. RTX-class GPU strongly preferred for perception + FastSLAM CUDA path. |

**Gotchas the README alone under-sells:**
- Perception / SLAM / planning expect a **Python venv** (`ros_venv` or Apptainer `virtual_env`) with package `requirements.txt` / `fastslam64` installed — see package READMEs.
- Gazebo needs mesh path: `export GZ_SIM_RESOURCE_PATH=$HOME/colcon_ws/install/simulation/share/` (or the Apptainer equivalent in `tasks.json`).
- Submodule: `zed-ros2-wrapper` → [stereolabs/zed-ros2-wrapper](https://github.com/stereolabs/zed-ros2-wrapper). Clone with submodules when you need real ZED bringup.
- SLAM depends on org fork: `pip install git+https://github.com/GryphonRacingAI/fastslam64.git` (CUDA toolkit if `pycuda` fails).
- Multi-node day-to-day: `tmux` + [run_nodes gist](https://gist.github.com/PrabodhGyawali/ff1444eb6042faefe5beabe3d6b0bb50), or VS Code tasks from root `tasks.json`.

---

## 4. Repository map

Workspace is intended to live as `~/colcon_ws/src` (clone contents into `src`).

| Path | Role |
|------|------|
| `simulation/` | Gazebo Harmonic worlds, ADS-DV model, tracks, `dynamic_event.launch.py`, perfect SLAM helpers |
| `perception/` | YOLO / ultralytics_ros cone detection (+ cloud) |
| `slam/` | FastSLAM node (`fastslam_node.py`) |
| `path_planning/` | `pathfinder.py` centreline from cone map |
| `control/` | Pure pursuit + Ackermann→Twist; MPPI work in progress (see [Control](Control)) |
| `common_msgs/` | Shared message definitions (e.g. cone arrays) |
| `bringup/` | Sensor platform launch (`sensor_brinup.launch.py` — note spelling) |
| `fsai_api/` | Vehicle / FSAI API bridge |
| `mission_supervisor/` | Mission selection / node orchestration (still a growth area; see issue #31) |
| `zed-ros2-wrapper/` | Stereolabs ZED ROS2 submodule |
| `path_generator.py` | Root utility script (not a ROS package) |
| `tasks.json` | VS Code / Apptainer task runners for full-stack launch |

**Nominal topic chain (sim, “perfect” bypass for planning):**
- Perception / perfect cones → SLAM or `/perfect_cone_*`
- Pathfinder often remapped in tasks to `/perfect_cone_map` while iterating — see [Path Planning](Path-Planning)
- Control: `/path` + `/odom` → `/ackermann_cmd` → `/cmd_vel`

Treat **REP-105** frame conventions as law; recent commits explicitly cleaned frame conflicts.

---

## 5. First productive day (checklist)

1. Get **any** environment from [Getting Started](Getting-Started) running (`ros2` in PATH inside the container/sif/host).
2. Clone / bind the repo into a colcon workspace; `rosdep install` + `colcon build --symlink-install` (or team Apptainer workflow).
3. Launch sim:
   ```bash
   ros2 launch simulation dynamic_event.launch.py autostart:=true event:=skidpad
   ```
4. In other terminals (venv sourced where needed), bring up pieces from README / `tasks.json`:
   - Perception launch **or** perfect perception topics
   - Perfect SLAM / real SLAM
   - `pathfinder.py`
   - Pure pursuit + ackermann converter
5. Prove you can inspect the graph: `ros2 node list`, `ros2 topic list`, `ros2 topic echo` on `/path` or cone topics.
6. Open RViz with `use_sim_time:=true` and Fixed Frame `map` when using map-frame viz.
7. Pick a **good first issue** (label `good first issue` / `doc`) — e.g. Docker docs (#28) — and open a small PR.

Success for day one is **not** a full autonomous lap. Success is: sim up, topics flowing, one tiny contribution merged or in review.

---

## 6. First-week contribution tracks

Pick **one** lane; depth beats thrashing.

1. **Simulation & tooling** — tracks, launch args, VS Code/Apptainer tasks, Docker onboarding (#28), CarMaker-related issues (#25, #43–45).
2. **Perception** — ultralytics env hardening, logging macros (#30), cone quality on bags ([Bag Collection](Bag-Collection)).
3. **SLAM** — FastSLAM config, CUDA install docs, map/pose stability vs perfect SLAM baseline.
4. **Planning** — centreline quality per event (`acceleration` / `skidpad` / `autocross` / `trackdrive` / `mppi_track`), viz markers, topic remaps.
5. **Control** — pure pursuit tuning → MPPI / Nav2 / MATLAB path documented on [Control](Control).
6. **Integration** — mission supervisor (#31), bringup, bag recording (#32), end-to-end tmux script maintenance.

Work style:
- Branch off `main`, small PRs, describe how you tested (which launch + event).
- Prefer fixing docs/launch friction when you hit it — onboarding debt is a shipping risk.
- Use issues; don’t leave design decisions only in Discord.

---

## 7. How we run the “full” stack today

Canonical commands live in the root README. Practical Apptainer-oriented orchestration is in **`tasks.json`** (“Run Full ROS2 System” depends on sim skidpad + perception + pathfinder + perfect SLAM + RViz).

Control pair often launched as Pure Pursuit + `ackermann_to_cmdvel`. README also documents `mppi_ros_modified.py` for the newer control path.

When debugging autonomy, bisect with **perfect** topics (perfect cones / perfect odom / perfect SLAM) before blaming the controller.

---

## 8. Technical Director handover

This section is for the incoming TD. Update it at season end.

### 8.1 Ownership (fill / keep current)

| Area | Owner (2025–26) | Notes |
|------|-----------------|-------|
| Simulation | _TBD_ | Gazebo + tracks; CarMaker exploration open |
| Perception | _TBD_ | ultralytics_ros + ZED |
| SLAM | _TBD_ | fastslam64 fork |
| Path planning | _TBD_ | pathfinder events |
| Control | _TBD_ | PP shipped; MPPI direction |
| Mission / API / bringup | _TBD_ | supervisor still incomplete |
| Infra (Docker/Apptainer/CI) | _TBD_ | Docker still a good-first-issue |

### 8.2 What works vs what’s aspirational

**Works (as of mid-2026 commits):** functional perception → SLAM → planning → control pipeline in sim; skidpad-oriented task bundle; path viz; multiple event tracks including autocross FSG 2019; frame cleanup toward REP-105.

**In flight / thin:**
- Mission supervisor completeness (#31)
- Docker-first onboarding polish (#28)
- Bag corpus completeness (#32, wiki Bag Collection)
- IPG CarMaker integration (#25, #43–45)
- Control evolution beyond pure pursuit (MPPI / MATLAB / Nav2 — see Control wiki)
- Hardware bringup docs sparse (typo’d launch name still in wiki)

### 8.3 External / sibling repos

- [GryphonRacingAI/apptainer](https://github.com/GryphonRacingAI/apptainer) — uni container path  
- [GryphonRacingAI/fastslam64](https://github.com/GryphonRacingAI/fastslam64) — SLAM dependency  
- Stereolabs `zed-ros2-wrapper` submodule  
- [run_nodes.sh gist](https://gist.github.com/PrabodhGyawali/ff1444eb6042faefe5beabe3d6b0bb50)

### 8.4 Access & ops checklist for incoming TD

- [ ] GitHub org owner/admin + who can merge to `main`
- [ ] Wiki edit rights for active leads
- [ ] Bag Drive folder access (link on [Bag Collection](Bag-Collection))
- [ ] University lab / Apptainer image maintainers
- [ ] Discord / meeting cadence + decision log location
- [ ] Competition calendar + rules PDF version pinned for the season
- [ ] Secrets / vehicle keys / cloud accounts (never in git)

### 8.5 Suggested TD priorities for next season

1. Keep **sim → one-button onboarding** green (Docker + Apptainer both documented and tested each term).
2. Freeze a **“competition launch”** (tmux or supervisor) and treat regressions as release blockers.
3. Grow bag / FSOCO-style data loop so perception isn’t sim-only.
4. Decide control architecture early (PP vs MPPI vs Nav2) and kill parallel dead ends.
5. Keep this wiki page honest — delete stale commands when launches change.

---

## 9. Resources (bookmark bar)

**Team**
- Repo: https://github.com/GryphonRacingAI/gra-ros2  
- This wiki: https://github.com/GryphonRacingAI/gra-ros2/wiki  
- Apptainer: https://github.com/GryphonRacingAI/apptainer  

**Must-learn**
- Linux Journey (LabEx): https://labex.io/linuxjourney  
- AMZ FSD resources: https://github.com/AMZ-Racing/fsd-resources  
- FSAI 2026 rules (S & D): linked above  
- ROS 2 Jazzy: https://docs.ros.org/en/jazzy/  
- Gazebo Harmonic: https://gazebosim.org/docs/harmonic/install_ubuntu/  

**Papers / systems (starter set)**
- AMZ full stack: https://arxiv.org/pdf/1905.05150  
- Mapping & planning ideas: https://arxiv.org/pdf/2202.07008  
- More in fsd-resources “Conference Papers” + wiki [Control](Control)

---

## 10. Maintaining this page

- Owners: Technical Director + software leads  
- Update when: launch commands change, package ownership changes, competition year rolls  
- Prefer linking package READMEs over pasting long install blocks that will rot  

_Last drafted for handover: Aug 2026. Incoming TD: replace ownership table and strike anything that shipped or died._

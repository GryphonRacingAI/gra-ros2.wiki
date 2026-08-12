# Onboarding & Technical Director Handover

This page is the single entry point for **new Gryphon Racing AI members** and the **outgoing → incoming Technical Director** handover.

Goal: get someone from “just joined” to **running the sim stack and shipping a useful PR** as fast as possible, without rediscovering last year’s tribal knowledge.

Related wiki pages (read these next, don’t duplicate them here):
- [Getting Started](Getting-Started) — Docker / Apptainer / dual-boot setup paths
- [Control](Control) — MPPI path + historical pure pursuit / MATLAB notes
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
- Submodule: `zed-ros2-wrapper` → [stereolabs/zed-ros2-wrapper](https://github.com/stereolabs/zed-ros2-wrapper). Prefer `git clone --recurse-submodules` (or `git submodule update --init`) when you need real ZED bringup.
- SLAM depends on org fork: `pip install git+https://github.com/GryphonRacingAI/fastslam64.git` (CUDA toolkit if `pycuda` fails).
- Multi-node day-to-day: `tmux` + [run_nodes gist](https://gist.github.com/PrabodhGyawali/ff1444eb6042faefe5beabe3d6b0bb50). Root `tasks.json` is Apptainer-oriented and **partly stale** (still names removed nodes like `pure_pursuit.py` / `ackermann_to_cmdvel_node.py`) — prefer package READMEs for current entrypoints.
- After Gazebo sessions: `pkill gz` (sim README) so the sim fully dies.
- Always pass `use_sim_time:=true` on nodes **and** RViz when running against sim, or TF timestamps fight you.
- ZED **NEURAL** depth optimizes on first use — do not enable cold on competition hardware.
- VLP-16 Hi-Res needs `VLP16_hires_db.yaml`, not the default VLP16 db (bringup README).

---

## 4. Repository map

Workspace is intended to live as `~/colcon_ws/src` (clone contents into `src`).

| Path | Role |
|------|------|
| `simulation/` | Gazebo Harmonic ADS-DV + tracks, ROS–GZ bridge, `dynamic_event.launch.py`, `perfect_*` oracles, teleop (best-documented package) |
| `perception/` | Nested layout: `perception/src/ultralytics_ros/` (YOLO + depth→3D cones) |
| `slam/` | `fastslam_node.py` (+ `evaluator.py`); pip dep on org fork `fastslam64` |
| `path_planning/` | `scripts/pathfinder.py` local centreline planner (not `fsd_path_planning` despite old `package.xml` text) |
| `control/` | Current installed entrypoint: `mppi_ros_modified.py` (+ `path_processor.py`, `config/mppi_params.yaml`). See [Control](Control) for older PP / MATLAB notes |
| `common_msgs/` | Shared msgs (`Cone` / `ConeArray`; also LogicalCamera* msgs) |
| `bringup/` | Real-car sensor launch: `bringup/launch/sensor_bringup.launch.py` (+ `startup_tmux.sh`) |
| `fsai_api/` | ROS↔VCU CAN bridge (`ackermann_can`, wheel speed, `VCU2AI.msg`) |
| `mission_supervisor/` | ament_python scaffold (`mission_supervisor_node`, `autonomous_demo`, `lap_counter`) — stub, not wired into full stack (issue #31) |
| `zed-ros2-wrapper/` | Stereolabs ZED ROS2 **git submodule** |
| `path_generator.py` | Root clutter: offline CSV path util (not a ROS package) |
| `tasks.json` | VS Code tasks for uni Apptainer (`ros_jazzy.sif`) — useful but drift-prone |

**Nominal topic chain (sim, with perfect oracles while iterating):**
- Perception or `perfect_perception` → SLAM or `perfect_SLAM` / perfect cone map topics
- Pathfinder (see [Path Planning](Path-Planning) for `/perfect_*` remaps)
- Control: `mppi_ros_modified.py` with `--params-file …/control/config/mppi_params.yaml`
- On car: `fsai_api` bridges Ackermann / CAN to the VCU

Treat **REP-105** frame conventions as law; mid-2026 commits explicitly cleaned frame conflicts (map cones → plan in `base_link` → `/path` in `odom`; viz often in `map`).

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
   - `perfect_SLAM` / real `fastslam_node.py`
   - `pathfinder.py`
   - `ros2 run control mppi_ros_modified.py --ros-args --params-file ~/colcon_ws/src/control/config/mppi_params.yaml`
5. Prove you can inspect the graph: `ros2 node list`, `ros2 topic list`, `ros2 topic echo` on `/path` or cone topics.
6. Open RViz with `use_sim_time:=true` and Fixed Frame `map` when using map-frame viz.
7. Pick a **good first issue** (label `good first issue` / `doc`) — e.g. Docker docs (#28) — and open a small PR.

Success for day one is **not** a full autonomous lap. Success is: sim up, topics flowing, one tiny contribution merged or in review.

---

## 6. First-week contribution tracks

Pick **one** lane; depth beats thrashing.

1. **Simulation & tooling** — tracks, launch args, fix `tasks.json` drift, Docker onboarding (#28), CarMaker-related issues (#25, #43–45).
2. **Perception** — ultralytics env hardening, logging macros (#30), cone quality on bags ([Bag Collection](Bag-Collection)).
3. **SLAM** — FastSLAM config, CUDA install docs, map/pose stability vs perfect SLAM baseline.
4. **Planning** — centreline quality per event (`acceleration` / `skidpad` / `autocross` / `trackdrive` / `mppi_track`), viz markers, topic remaps.
5. **Control** — MPPI param tuning on `mppi_track` / skidpad with perfect path; see [Control](Control) for MATLAB / Nav2 research notes.
6. **Integration** — mission supervisor (#31), bringup, bag recording (#32), end-to-end tmux script maintenance.

Work style:
- Branch off `main`, small PRs, describe how you tested (which launch + event).
- Prefer fixing docs/launch friction when you hit it — onboarding debt is a shipping risk.
- Use issues; don’t leave design decisions only in Discord.

---

## 7. How we run the “full” stack today

Canonical commands live in the root README + each package README. Apptainer-oriented orchestration is in **`tasks.json`** (“Run Full ROS2 System”), but treat it as a **hint**, not ground truth — entrypoint names have drifted.

Current control entrypoint in-tree:
```bash
ros2 run control mppi_ros_modified.py --ros-args --params-file ~/colcon_ws/src/control/config/mppi_params.yaml
```

When debugging autonomy, bisect with **perfect** oracles (`perfect_perception` / `perfect_SLAM` / `perfect_path`) before blaming the controller. Prefer sim event `skidpad` or `mppi_track` while learning.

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

**Works (as of mid-2026 commits):** functional perception → SLAM → planning → control pipeline in sim; path viz; multiple event tracks including autocross FSG 2019 + `mppi_track`; frame cleanup toward REP-105; MPPI control entrypoint in `control/`.

**In flight / thin:**
- Mission supervisor still a stub (#31)
- Docker-first onboarding polish (#28) — good first issue
- Bag corpus completeness (#32, wiki Bag Collection)
- IPG CarMaker integration (#25, #43–45)
- Docs drift: root README duplicates SLAM block; `tasks.json` names removed control nodes; `path_planning/package.xml` still mentions `fsd_path_planning`
- No `.github/` CI, CONTRIBUTING.md, or CODEOWNERS yet
- License mix: root/sim AGPL-3.0 vs `mission_supervisor` Apache-2.0; many `package.xml` licenses still `TODO`
- Hardware bringup: confirm wiki [Hardware](Hardware) launch name matches `sensor_bringup.launch.py`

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

1. Keep **sim → one-button onboarding** green (Docker + Apptainer both documented and tested each term); sync `tasks.json` with real entrypoints.
2. Freeze a **“competition launch”** (tmux or mission supervisor) and treat regressions as release blockers.
3. Add minimal **CI + CONTRIBUTING** so PRs don’t depend on tribal review norms.
4. Grow bag / FSOCO-style data loop so perception isn’t sim-only (#32).
5. Commit to **MPPI (or Nav2/MATLAB)** as the control path and retire dead docs.
6. Keep this wiki honest — delete stale commands when launches change.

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

_Last updated: Aug 2026 (reconciled against package entrypoints + open issues). Incoming TD: replace ownership table and strike anything that shipped or died._

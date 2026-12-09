---
title: RapidFOAM
subtitle: A tool that turns a 3D model of a race-car part into a ready-to-run airflow simulation, sends it to the university supercomputer, and shows the results live in a web browser, so the team can test aerodynamic ideas without hand-editing simulation files.
short_description: Automates airflow simulations for the Rapidamente Formula Student team, from a 3D model to supercomputer results in a browser.
date: 2026-12
period: May 2026 — Present
order: 1
category: technical
card_tag: Simulation Automation · OpenFOAM & Python
header_tag: CFD Scientific Computing · OpenFOAM Automation & Tooling
icon: 🌊
thumbnail: /images/rapidfoam-studio-card.webp
banner: /images/rapidfoam-studio-og.jpg
meta_items:
  - label: Role / Type
    value: Creator & Maintainer
    link: ''
  - label: Timeline / Context
    value: Rapidamente Formula Student, Chulalongkorn University (2026)
    link: ''
  - label: Core Skills & Tools
    value: Python (stdlib), FastAPI (REST APIs), Three.js, OpenFOAM v2606, SLURM/MPI, CFD Validation
    link: ''
  - label: GitHub Repo
    value: Visit Repo ↗
    link: https://github.com/tadtapongc/RapidFOAM
---

<!-- Pillar 1: Background & Objective -->

### 1. The Problem

Formula Student is a competition where university teams design and build a small race car. Our team, Rapidamente, adds wings and other bodywork to push the car into the ground at speed. That push is called **downforce**: it gives the tyres more grip in corners. The cost is **drag**, the air resistance that slows the car down on the straights. Good aerodynamics means getting as much downforce as possible for as little drag as possible.

Building and testing every idea in a wind tunnel is far too expensive for a student team. Instead, we use **CFD (computational fluid dynamics)**: computer simulations of how air flows around the car. We use OpenFOAM, free and widely used simulation software that is powerful but hard to set up.

To simulate one part, the air around it has to be divided into millions of tiny 3D cells, called the **mesh**. The computer then calculates the airflow in every cell. Setting this up by hand means editing many separate configuration files, and every time the shape of a wing changes, many of those settings have to change too. It is slow, and it fails in quiet ways: a simulation can run for hours and give a wrong answer without any obvious error.

I built **RapidFOAM** to automate that setup without hiding what the simulation is doing. My goals were:

- **One simple input.** A 3D model of the part plus a short settings file should be enough to describe a whole simulation.
- **Sensible settings chosen automatically.** The size of the virtual wind tunnel, where to use finer cells, and how to treat the air right next to the surface should follow from the part's shape and speed.
- **Honest warnings.** If the mesh is poor or a target was not met, the tool should say so clearly instead of quietly carrying on.
- **Two ways to use it.** A command-line tool for running many cases in bulk, and a web app for setting things up visually and watching results arrive.
- **No lock-in.** The output is ordinary OpenFOAM files that any engineer can open and inspect with standard tools.

<!-- Pillar 2: Approach, Methodology & Execution -->

### 2. How It Works

- **It reads the shape and builds the virtual wind tunnel.** RapidFOAM reads the 3D model in one pass and measures its size and level of detail. From that it sizes a virtual wind tunnel around the part. It also adds finer cells where the air behaves in complicated ways: close to the surface, and in the **wake**, the turbulent trail of air behind the part. Three quality levels (fast, standard, and fine) trade speed against accuracy.

- **One plan, shown before anything runs.** All of these decisions go into a single plan. The web app's preview and the files actually written come from that same plan, so what you see is what will be simulated. If an automatic setting will make the mesh much bigger, the tool reports that before anything is written.

- **It handles the air right next to the surface.** The thin layer of air touching the car, called the **boundary layer**, matters a lot for both drag and downforce. It needs very thin cells stacked against the surface. RapidFOAM works out how thin those cells should be from the speed and size of the part. If the meshing software can't build them as thin as asked, RapidFOAM reports what it actually achieved and where, instead of pretending the target was met.

- **It watches the simulation while it runs.** A simulation is a loop that refines its answer over thousands of steps. RapidFOAM tracks the drag and downforce at each step. It stops the run once the numbers have settled to within ±0.5%, and it stops a run early if the numbers start blowing up, saving the last good result instead of losing hours of computing time.

- **It checks its own work.** After meshing, RapidFOAM measures mesh quality (for example, how distorted the cells are) and how much of the surface actually got the thin boundary-layer cells. After the simulation, it compares what was achieved with what was planned, checks whether the averaged forces are still drifting over the last 1,000 steps, and counts how often the turbulence model had to clip values. In the browser, a **"Can I trust this result?"** card rolls those checks into one plain verdict (usable, usable with warnings, running, or not usable) using the same rule as the benchmark scoring. Cars made of several parts also get a separate force reading per part and interactive 2D and 3D load diagrams showing where the forces act.

- **A web app connected to a supercomputer.** Big simulations need more computing power than a laptop has, so they run on the university's **HPC cluster** (a shared supercomputer). From the browser, RapidFOAM Studio lets you upload 3D models, adjust settings with a live 3D wind-tunnel preview, send jobs to the cluster, and watch drag, downforce, and health charts update every few seconds. The **Cluster & jobs** view queries SLURM in one round trip to show where each job is running, plain-English reasons why pending jobs are waiting, your share of the queue's core and memory limits, free cores and unallocated memory per node, measured speed per node from past runs, and optional node pinning. Results download as compressed archives and extract atomically, so an interrupted transfer never leaves a half-written case.

- **Easy for other tools to drive.** Other programs can create a simulation by passing in a few settings, with no files to edit by hand. My second project, [RapidWing](rapidwing.html), uses this to send computer-generated wing designs through the same simulation setup automatically.

- **Safer by default.** Several cautious settings are on by default instead of being optional: extra detail in narrow gaps between wing elements, a clear failure when a run blows up instead of a run that only looks finished, and a longer default run length. Someone who writes a minimal settings file still gets the careful setup.

- **Tested like real software.** The project has 720 automated tests for the Python code and 129 for the browser front end. They include architecture checks that keep case generation separate from result measurement, golden snapshots that catch unexpected changes in generated simulation files, and event-loop stall checks for the web server. Tests run automatically on Windows and Linux with every change. The project is past 360 commits; v1.8.0 is the latest release.

<figure class="project-figure">
  <a href="../images/rapidfoam-case-setup.png" target="_blank" rel="noopener"><img src="../images/rapidfoam-case-setup.png" alt="RapidFOAM Studio Case Setup tab with a 3D Formula Student EV race car inside the virtual wind tunnel alongside fidelity preset cards" width="1920" height="1080" loading="lazy" decoding="async"></a>
  <figcaption>Case setup in RapidFOAM Studio: live 3D STL viewer with wind-tunnel bounds and fidelity presets (click any image to view full 1080p).</figcaption>
</figure>

<div class="project-gallery">
  <figure>
    <a href="../images/rapidfoam-telemetry-trust.png" target="_blank" rel="noopener"><img src="../images/rapidfoam-telemetry-trust.png" alt="Telemetry tab showing the Can I trust this result verdict card, downforce and drag KPIs, and 2D aero load view" width="1920" height="1080" loading="lazy" decoding="async"></a>
    <figcaption>Telemetry verdict card ("Can I trust this result?"), force KPIs with drift checks, and 2D aero-load diagram.</figcaption>
  </figure>
  <figure>
    <a href="../images/rapidfoam-telemetry-charts.png" target="_blank" rel="noopener"><img src="../images/rapidfoam-telemetry-charts.png" alt="Telemetry convergence charts showing aerodynamic force history, coefficients, pressure versus viscous breakdown, and residuals" width="1920" height="1080" loading="lazy" decoding="async"></a>
    <figcaption>Live convergence telemetry: force history, coefficients, pressure/viscous split, and equation residuals.</figcaption>
  </figure>
  <figure>
    <a href="../images/rapidfoam-mesh-quality.png" target="_blank" rel="noopener"><img src="../images/rapidfoam-mesh-quality.png" alt="Mesh quality report showing checkMesh metrics, boundary-layer coverage per patch, and realised y+ values" width="1920" height="1080" loading="lazy" decoding="async"></a>
    <figcaption>Post-mesh verification: graded checkMesh metrics, prism-layer coverage, and realised y+ per surface.</figcaption>
  </figure>
  <figure>
    <a href="../images/rapidfoam-cluster-jobs.png" target="_blank" rel="noopener"><img src="../images/rapidfoam-cluster-jobs.png" alt="Cluster and jobs dashboard showing SLURM queue status, QoS usage bars, pending reasons, and free cores and memory per node" width="1920" height="1080" loading="lazy" decoding="async"></a>
    <figcaption>Cluster &amp; jobs dashboard (sanitized showcase view): QoS usage, pending wait reasons, and free cores/memory per node.</figcaption>
  </figure>
</div>

<figure class="project-figure">
  <a href="../images/rapidfoam-archive.png" target="_blank" rel="noopener"><img src="../images/rapidfoam-archive.png" alt="Simulation cases archive listing local and cluster runs with convergence status, flow conditions, and aerodynamic forces" width="1920" height="1080" loading="lazy" decoding="async"></a>
  <figcaption>Simulation archive summarizing completed and active cases with flow conditions, downforce, drag, and L/D.</figcaption>
</figure>

<!-- Highlight Card / Insight -->

> #### Key Takeaway
> "Automating simulations isn't mainly about writing files for the user. It's about building in the engineering knowledge of what can go wrong, and then being open about every assumption: what was actually achieved, where the mesh is weak, and why a result should or shouldn't be trusted. An automated result is only useful if an engineer can check it and get the same answer again."

<!-- Pillar 3: Results, Impact & Takeaways -->

### 3. Results and What I Learned

RapidFOAM is the airflow simulation tool for the **Rapidamente Formula Student** team at Chulalongkorn University. It has been used to study individual parts and half of the full car (the car is symmetric, so simulating one half saves time) on meshes with millions of cells. A change to a part's shape is now a small settings change and one command, and every result keeps a copy of the settings that produced it.

What testing showed:

- **Large tests found real problems.** A batch of 24 full-car simulations, about 10 million cells each, showed that one meshing setting let badly distorted cells through. Every one of the 24 meshes was rated "Bad". Tightening that setting brought the meshes back to acceptable quality.

- **One change at a time.** In nine runs on the same car, I changed one setting per run to see what really improved the boundary-layer cells. Only one change helped: it raised the share of the surface covered by the full boundary layer from 44% to 50% without hurting mesh quality. Getting coverage to at least 50% removed a 2–4% error in the predicted downforce. What remains is about 1.3% of variation between meshes.

- **Comparing against real measurements.** I ran standard test shapes that have been measured carefully in wind tunnels and compared RapidFOAM's numbers with the published measurements. Each test gets an allowed margin before it runs, and the margins are never widened after seeing a result.
    - The **Ahmed body**, a simple car-like block that researchers use to test simulations, was run at four rear-slope angles. The drag was within **1–10%** of the measurement at all four, so all four pass. At 25° and 35° it was within about **1%**. Two wind tunnels that measured the same body disagree with each other by 5–8%, so this is close to as good as the comparison can show. Three of the runs didn't fully settle: the drag had steadied, but the downforce was still wobbling by 1–4%.
    - The **front wing of a 1998 Formula 1 car** was run in free air and at three heights above a moving ground. As the wing gets closer to the ground, the measured downforce doubles, and RapidFOAM's grows by the same amount, within **1%**, at every height. But every RapidFOAM value is about **10% below** the measurement, so only one of the four heights passes, and only just. On this wing, differences between heights or designs are more trustworthy than the absolute downforce. The wing's drag came out too high, by 4–25% near the ground and more in free air, where the measured value itself is doubtful.
    - A **two-element wing with a flap** (Zerihan 2001) was run across three cases: two ground heights and a lower flap angle. Height and flap-angle downforce ratios match the wind tunnel within **3.5–4.8%**, while absolute downforce shows a similar 4–12% offset and drag is 11–31% high (the tunnel test had free transition, while the solver is fully turbulent).
    - A **full-size DrivAer notchback car** (Hupertz 2021 / AutoCFD5, 21.8 million cells) produced whole-car drag **+8.8%** from the wind-tunnel figure — inside the ±10% band — but RapidFOAM's automated checker marked the run **not usable** because of local skewed cells at the front tyre contact patches and 5,628 self-intersections in the workshop STL. Even when the headline drag number looks close, the checker refuses to wave through a defective mesh.
    - Wings near the ground needed a much finer layer of cells at the surface. With the normal mesh, the wing lost downforce at the lowest height instead of gaining it.
    - A simple wing checked against textbook theory passed, with lift about 7% and drag about 10% below the estimate.
    - **Controlled follow-up studies:** 28 mesh-setting screens and 16 controlled wing-lift runs tested one solver or meshing change at a time against fixed pass rules before touching defaults. No single tweak beat every control without hurting another case, so defaults stay conservative while confirmation runs test `linearUpwind` on unseen cases.
    - Still open: why free-air wing downforce sits ~10% below the tunnel measurement, a three-mesh grid-convergence study to measure discretization error directly, and finishing the preset and confirmation studies on the cluster. So these numbers are an honest working baseline, not a final word.

- **Checking the checker.** Re-reading the original papers showed the measurements did not include the stands that hold the model up. Comparing against our total, stands included, had made our drag look 9–11% worse than it was, so the comparison now uses the body alone. I also found that the mesh-quality rating marked every normal mesh "Bad". I recalibrated it on 48 real wing meshes so it now separates harmless features from cells that are actually broken.

<figure>
  <a href="../images/rapidfoam-validation-summary.png" target="_blank" rel="noopener"><img src="../images/rapidfoam-validation-summary.png" alt="Validation summary: top row, Ahmed body drag at four slant angles, Tyrrell 026 F1 front wing downforce into ground effect, and two-element wing downforce against ground height; bottom row, wing drag, DrivAer full-car drag and lift, and NACA plausibility checks against acceptance bands" width="3235" height="1596" loading="lazy" decoding="async"></a>
  <figcaption>Validation summary across all recorded benchmarks (click to enlarge). Top: Ahmed body drag at four rear-slope angles (green = body only, blue = with support stands), Tyrrell 026 F1 front wing from free air into ground effect, and Zerihan two-element wing with flap across ground heights. Bottom: wing drag as a percentage of measurement, DrivAer full-car drag (+8.8% in band, flagged not usable for mesh/STL defects), and NACA plausibility checks.</figcaption>
</figure>

RapidFOAM does not replace engineering judgement. Its first estimate of how thin the boundary-layer cells need to be can be 30–40% off on a real car, which is exactly why it measures what was actually achieved after every run and reports it next to the target. The 3D model still has to be clean and closed, and settings still need checking for each new case. RapidFOAM makes those limits visible and then gets out of the way: its output is standard OpenFOAM that any engineer can open, inspect, and run without it.

### Engineering Simulation & Computational Portfolio

Interactive browser-based engineering tools developed in Python (Google Colab, Gradio, ipywidgets, Flask) to model physical systems, evaluate design trade-offs, and analyze flight/orbital data.

---

#### 1. Aerodynamics & Flight Dynamics (6 Projects)
* **2D Rocket Layout, CG/CP & Time-Dependent Stability Tool:** Barrowman CP, mass-derived CG, and 2-DOF trajectory/stability solver (`SciPy RK45`).
* **Wing Profile Lift/Drag, Cruise & Glide Visual Trade-Off Tool:** 6-panel aerodynamic performance and glide range report for 4-digit NACA airfoils.
* **Virtual Wind-Tunnel Test Section & Shape Force Simulator:** Drag/lift comparison across body/airfoil shapes with solid-blockage correction and CSV data overlay.
* **CG Position Stability Model & Safe Glider Validation:** Longitudinal static margin and pitch damping analysis validated against glider test data.
* **Surface Roughness Drag & Flight Consistency Simulator:** Monte Carlo trial simulation analyzing roughness-driven drag penalties and flight repeatability.
* **Foam Glider Wing Aspect Ratio & Repeatability Simulator:** Multi-AR glide distance and landing accuracy comparison under launch/wind perturbations.

---

#### 2. Space Systems, Orbital Mechanics & Data Science (5 Projects)
* **Flame in Freefall (2026 NASA Space Apps Challenge):** Random Forest fire-safety predictive dashboard trained on 75 NASA PSI microgravity combustion datasets (419,000+ rows).
* **Orbital Decay Simulator & Satellite Design Constraints:** LEO atmospheric drag trajectory modeling and lifetime trade-offs across solar activity levels.
* **CubeSat Mission Architecture Planner:** Payload selection, orbital period modeling, and daily data generation vs. ground-station downlink budgeting.
* **Communications Satellite Orbit & Pattern Analysis Studio:** `SGP4` TLE parser and orbital regime/pattern discovery tool for CelesTrak satellite groups.
* **Public-Data Ground-Station Dashboard & 7-Day Ground-Track Calculator:** `Skyfield` & `SGP4` pass window (AOS/LOS) and 7-day subpoint lat/lon schedule tools. *(2 related notebooks)*

---

#### 3. Avionics, Control Systems & Flight Telemetry (4 Projects)
* **Aircraft Pitch PID Controller & Bad-Tuning Explorer:** Closed-loop pitch control simulator demonstrating gain mis-tuning effects ($K_p, K_i, K_d$).
* **IMU Attitude Indicator — Drift, Noise & Calibration Lab:** Gyro bias drift simulation and Complementary Filter attitude estimation.
* **Flight Telemetry Decision Dashboard:** Sensor threshold monitoring with automated flight-envelope safety decisions (RTH, G-load alerts).
* **Model Glider Low-Cost Data Logger & Acceleration Analyzer:** Time-series flight logging (CSV export) and predicted vs. measured vertical load ([g]) comparison. *(2 related notebooks)*

---

#### 4. Structural Mechanics & Vibration Analysis (4 Projects)
* **Lightweight Truss Wing — 2D Failure & Buckling Tester:** 2D direct stiffness solver evaluating tensile yield and Euler column buckling across truss topologies.
* **Sandwich Panels — Core Patterns & Stiffness vs. Weight:** Bending stiffness ($EI_{eq}$) vs. weight optimization across Honeycomb, Corrugated, Truss, and Foam cores.
* **Beam Strength-to-Weight Interactive Analyzer:** Equal-mass cross-section comparison (Solid, Hollow Box, I-Beam, C-Channel) under bending loads.
* **Column Buckling & Small Structure Vibration Rig:** Axial Euler buckling validation and modal frequency sweep / resonance peak identification. *(2 related notebooks)*

---

> **Hardware, CAD & FEA Portfolio:** Mechanical design models, structural/thermal analysis reports, and electronics documentation are available in the Experience & Projects sections of my [LinkedIn Profile](https://www.linkedin.com/in/seyma-nur-yorulmaz-86b6791b9/).

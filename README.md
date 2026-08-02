```md
# Dorud! I'm Amir 👋

### Scientific Machine Learning Researcher | Computational Materials | Inverse Problems

> I build computational models that learn from data without forgetting the physics.

I am a PhD graduate in **physics-informed data-driven modelling**, with a background spanning **computational materials science**, **signal processing**, and **scientific software development**.

My work sits somewhere between equations, experiments, and Python tracebacks. I develop models that combine physical laws with limited experimental data to estimate hidden parameters, reproduce material behaviour, and support more reliable engineering predictions.

My PhD research focused on making complex engineering simulations **differentiable**, allowing their physical parameters to be calibrated efficiently using automatic differentiation and gradient-based optimisation.

---

## What I Work On

🔬 **Scientific machine learning**  
Combining governing equations, experimental observations, and machine learning for data-scarce engineering problems.

⚙️ **Differentiable physical models**  
Reformulating recursive and discontinuous simulations so their parameters can be learned through automatic differentiation.

🎯 **Inverse problems**  
Working backwards from observable measurements to estimate latent physical coefficients and system states.

📊 **Uncertainty-aware modelling**  
Exploring Bayesian calibration, bootstrap uncertainty, prediction intervals, and risk-aware engineering decisions.

🧱 **Computational materials science**  
Modelling materials from atomic-scale energetics to precipitation kinetics, microstructure evolution, and mechanical properties.

💻 **Reproducible scientific software**  
Building modular simulation workflows with automated testing, configuration files, structured outputs, and HPC execution.

---

## Selected Research and Projects

### Differentiable Precipitation-Hardening Model

I developed a differentiable implementation of the **Kampmann–Wagner Numerical (KWN)** model for precipitation hardening in 6xxx aluminium alloys.

The model connects:

- CALPHAD-informed thermodynamics
- nucleation
- precipitate growth and coarsening
- solute depletion
- microstructure evolution
- yield-strength prediction

Discontinuous equations were reformulated using smooth approximations so that physical coefficients could be calibrated with TensorFlow automatic differentiation.

**What came out of it:**

- Reduced yield-strength prediction error from **55.28% to 4.64%**
- Reduced calibration time to **17.9 ± 2.1 minutes**
- Required **78–84% fewer model evaluations** than Powell and Nelder–Mead
- Eliminated invalid parameter evaluations during optimisation
- Recovered five hidden coefficients with less than **0.32% error** in inverse-recovery testing
- Cross-validated internal predictions against particle radius, number density, and volume-fraction data

This project became my first-author paper in *Metals*.

---

### Physics-Informed Neural Networks

I implemented Physics-Informed Neural Networks for forward and inverse differential-equation problems, using **Burgers' equation** as a controlled test case.

Rather than learning only from labelled data, the neural network is trained using a combination of:

- governing-equation residuals
- initial and boundary conditions
- sparse observations
- trainable physical parameters

I investigated how parameter recovery changes with:

- limited labelled data
- network depth and width
- collocation-point density
- parameter initialisation
- optimiser behaviour
- local-minimum sensitivity
- physics and data loss weighting

The broader goal was to understand when PINNs can provide a useful bridge between purely data-driven learning and traditional engineering simulation.

---

### Uncertainty-Aware Inverse Calibration

I extended deterministic model calibration towards a more uncertainty-aware workflow.

The project combines:

- regularised inverse parameter estimation
- multi-start optimisation
- bootstrap-style uncertainty analysis
- parameter and prediction intervals
- residual-error assessment
- safety constraints
- interpretable risk scoring

The aim is not only to produce a prediction, but also to answer a more useful engineering question:

> How confident should we be in this prediction, and is it safe enough to support a decision?

The workflow was implemented as a reproducible command-line pipeline and executed on the **Young Tier-2 HPC facility**.

---

### First-Principles Al–Mg–Si Modelling

I developed a Python and Atomic Simulation Environment workflow around **Quantum ESPRESSO** to investigate early Mg–Si clustering in aluminium.

The workflow covers:

- elemental Al, Mg, and Si reference calculations
- isolated Mg and Si substitutions in FCC aluminium
- Mg–Si pairs at different neighbour separations
- substitution formation energies
- solute pair-binding energies
- plane-wave-cutoff convergence
- k-point convergence
- SCF and structural-relaxation calculations
- electronic and ionic convergence checks

The simulations use a 32-site FCC aluminium supercell and produce structured outputs in:

- CSV
- JSON
- CIF
- Markdown

This project connects atomic-scale energetics with my earlier work on precipitation kinetics and creates a route towards future Monte Carlo and kinetic Monte Carlo modelling.

---

### Robust Wireless Channel Estimation

Before moving into computational materials, I worked on channel estimation for wireless communication systems affected by noise and phase distortion.

I developed a **Maximum Correntropy Criterion Least Mean Squares** algorithm for estimating complex multipath channel coefficients under:

- additive white Gaussian noise
- non-Gaussian phase noise
- time-varying multipath fading
- quadrature amplitude modulation

The work explored the trade-off between convergence speed and robustness.

Under moderate phase noise, the correntropy-based approach achieved an **8 dB improvement in steady-state mean-square error** over conventional MSE-LMS estimation.

This research became my first first-author journal publication and still influences how I think about noisy inverse problems today.

---

## From Circuits to Scientific AI

I started with electronics, embedded systems, and signal processing before moving towards machine learning and computational physics.

Some earlier projects include:

- building a light-sensor-based solar tracking system
- developing an Android-controlled vehicle-window prototype
- programming Arduino and ESP8266 systems
- designing and simulating circuits in Proteus
- teaching digital signal processing and probability
- exploring CUDA acceleration of scientific solvers during a UK National Open Hackathon

So although most of my current code runs on CPUs, GPUs, and HPC clusters, I still enjoy projects where software eventually makes something physical happen.

---

## Toolbox

### Languages and Scientific Computing

`Python` · `MATLAB` · `NumPy` · `SciPy` · `Pandas` · `Matplotlib`

### Machine Learning and Optimisation

`TensorFlow` · `Automatic Differentiation` · `PINNs` · `Adam` · `Powell` · `Nelder–Mead` · `Bayesian Calibration`

### Materials and Physics

`KWN Modelling` · `CALPHAD` · `Kawin` · `Quantum ESPRESSO` · `ASE` · `Density Functional Theory`

### Scientific Software

`Git` · `GitHub` · `pytest` · `Ruff` · `YAML` · `CLI Development` · `Linux/WSL`

### Research Computing

`Young HPC` · `ARCHER2` · `SGE Batch Jobs` · `CUDA Fundamentals` · `Reproducible Workflows`

### Engineering Background

`Signal Processing` · `Wireless Communications` · `Arduino` · `ESP8266` · `Embedded Systems` · `Proteus`

---

## Publications

### Journal Articles

1. **[Gradient-Based Calibration of a Precipitation Hardening Model for 6xxx Series Aluminium Alloys](https://doi.org/10.3390/met15091035)**  
   Amir Alizadeh, Maaouia Souissi, Mian Zhou, and Hamid Assadi  
   *Metals*, **15**(9), 1035, 2025.

2. **[Wireless Channel Parameter Estimation in the Presence of Phase Noise Using MCC](https://doi.org/10.1007/s00034-024-02849-1)**  
   Amir Alizadeh et al.  
   *Circuits, Systems & Signal Processing*, **44**, 462–479, 2024.

### Book Chapter

3. **[Intelligent Processing of High-Performance Automotive Aluminium Alloys](https://doi.org/10.1016/B978-0-323-99539-9.00009-6)**  
   Co-author  
   Elsevier, 2024.

For the complete record, visit my [Google Scholar profile](https://scholar.google.com/citations?user=3WKmiakAAAAJ&hl=en).

---

## Currently Exploring

- uncertainty-aware digital twins
- probabilistic physics-informed machine learning
- multiscale materials modelling
- links between DFT, kinetic models, and engineering-scale simulations
- AI-assisted scientific discovery
- scientific software for reproducible research
- decision-making under model and data uncertainty
- reliable machine learning for physical systems

---

## Open to Collaboration

I am interested in research and development involving:

- scientific machine learning
- computational materials science
- digital twins
- inverse problems
- uncertainty quantification
- physics-informed AI
- numerical optimisation
- computational physics
- signal processing
- AI-assisted engineering design

---

## Find Me Elsewhere

- 🎓 [Google Scholar](https://scholar.google.com/citations?user=3WKmiakAAAAJ&hl=en)
- 💼 [LinkedIn](https://www.linkedin.com/in/amir2175/)
- 🧬 [ORCID](https://orcid.org/0000-0002-2319-8596)
- 📧 [Email](mailto:alizadehamir21@gmail.com)

---

> *Reproducible research through transparent, physics-informed computational modelling.*
```

# AP1000 Core Thermal-Hydraulic Analysis

Thermal-hydraulic model of the **Westinghouse AP1000** pressurized water reactor core, developed for the course **SH2702 Nuclear Reactor Technology** at KTH Royal Institute of Technology (Group 62).

The notebook computes average- and hot-channel conditions along a fuel rod and evaluates safety margins across a range of power and coolant flow levels.

## Features

- Axial and radial power peaking factors (cosine / Bessel-J0 flux shape)
- 100-cell axial discretisation of a 4.267 m fuel rod, including spacer grid losses
- Average vs. hot channel calculations for multiple power and flow percentages
- Pressure drop breakdown: friction, acceleration, gravity and local losses
- Coolant enthalpy, temperature and fuel/cladding temperature distributions
- Critical heat flux and **DNBR** (Departure from Nucleate Boiling Ratio) evaluation
- Water/steam properties via [pyXSteam](https://github.com/drunsinn/pyXSteam) (IAPWS IF-97)

## Repository structure

```
.
├── notebooks/
│   └── AP1000_thermal_hydraulics.ipynb   # Main analysis notebook
├── docs/
│   └── AP1000_report.pdf                 # Full project report
├── requirements.txt
├── LICENSE
└── README.md
```

## Getting started

### Google Colab
Open `notebooks/AP1000_thermal_hydraulics.ipynb` in Colab and run all cells — the first cell installs pyXSteam.

### Local
```bash
git clone https://github.com/<your-username>/ap1000-thermal-hydraulics.git
cd ap1000-thermal-hydraulics
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook notebooks/AP1000_thermal_hydraulics.ipynb
```
When running locally, skip the Colab-specific `git clone` / `sys.path.append("/content/pyXSteam")` lines; pyXSteam is installed from `requirements.txt`.

## Report

The accompanying report ([docs/AP1000_report.pdf](docs/AP1000_report.pdf)) covers plant design specifications, operational principles, the reactor protection and passive safety systems, safety analysis/PRA, and the thermal-hydraulic results produced by this notebook.

## Authors

Refa Artika · Carmen Tamm · Archis Anand Mahore · Denise Diaz

Supervisor: Pavel Kudinov — KTH Royal Institute of Technology

## License

Released under the [MIT License](LICENSE).

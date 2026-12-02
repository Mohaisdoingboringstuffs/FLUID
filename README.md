# FLUID

FLUID/
├── README.md
├── requirements.txt
├── run_fluid.bat            (Windows launcher)
├── HOW_TO_RUN_ON_WINDOWS.md (the separate guide)
├── fluid3d/
│   ├── __init__.py
│   ├── solver.py            (3D Navier-Stokes, projection method)
│   ├── pressure.py          (multigrid/CG Poisson solver)
│   ├── boundaries.py
│   ├── diagnostics.py       (energy, divergence, error norms)
│   ├── cases/
│   │   ├── taylor_green_3d.py
│   │   ├── cavity_3d.py     (lid-driven cavity 3D)
│   │   ├── poiseuille_3d.py
│   │   └── jet_3d.py or channel
│   ├── viz/
│   │   ├── fluent_viewer.py (PyVista-based ANSYS-style 3D viewer)
│   │   └── export.py
│   └── gui/
│       └── app.py           (main GUI app)
├── validation/
│   ├── run_all_validations.py
│   ├── VALIDATION_REPORT.md (+ generated PDF? keep md + plots)
│   ├── references.md        (the peer-reviewed papers)
│   └── results/ (plots + data)
└── tests/

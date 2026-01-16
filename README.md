graph TD

```
    %% Define styles
    classDef process fill:#e1f5fe,stroke:#01579b,stroke-width:2px;
    classDef decision fill:#fff9c4,stroke:#fbc02d,stroke-width:2px;
    classDef data fill:#e0f2f1,stroke:#00695c,stroke-width:2px;
    classDef terminator fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px,rx:10,ry:10;


    Start([Start]) --> Setup[Define Simulation Parameters<br/>Units: metal, Boundary: p p p,<br/>Atom Style: atomic]
    Setup --> Lattice[Create Simulation Box<br/>FCC Aluminium Lattice]
    Lattice --> Material{Material Type?}

    Material -- "Alloy" --> Alloy[Randomly Substitute Cr Atoms<br/>(0–15%)]
    Material -- "Composite" --> Composite[Insert SiC Reinforcement<br/>+ Substitute Cr Atoms]

    Alloy --> Potentials[Assign Interatomic Potentials<br/>EAM (Al-Cr)]
    Composite --> Potentials[Assign Interatomic Potentials<br/>EAM (Al-Cr) & Tersoff (SiC)]

    Potentials --> Min[Energy Minimization<br/>Conjugate Gradient Method]
    Min --> Equil[Equilibration (NPT Ensemble)<br/>Temp: 300K–623K, Pressure: 0 bar]
    Equil --> Deform[Apply Uniaxial Tensile Load<br/>Strain Rates: 0.01 & 0.05 ps^-1<br/>fix deform in X-direction]

    Deform --> Dump[(Output Data:<br/>.lammpstrj & .csv)]

    Dump --> OVITO[Visualization (OVITO)<br/>CNA & DXA Analysis]
    Dump --> Excel[Data Extraction & Analysis<br/>Python/Excel: Stress-Strain, Modulus, UTS, Yield]

    OVITO --> Compare[Compare Results<br/>(Alloy vs. Composite)]
    Excel --> Compare
    Compare --> Stop([End])

    %% Apply styles
    class Setup,Lattice,Alloy,Composite,Potentials,Min,Equil,Deform,OVITO,Excel,Compare process;
    class Material decision;
    class Dump data;
    class Start,Stop terminator;
```

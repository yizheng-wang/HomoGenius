# HomoGenius

Paper: https://doi.org/10.1016/j.ijmecsci.2026.111388 or https://arxiv.org/abs/2404.07943 , if it is useful for you, please cite the paper and give a star to the repo.

![HomoGenius Method Overview](HomoGenius.png)

3D homogenization displacement field prediction and equivalent elastic tensor computation based on Fourier Neural Operator (FNO). This project uses FNO to learn homogenization displacement fields solved by the Finite Element Method (FEM), enabling fast equivalent elastic modulus prediction.

## Overview

This project performs homogenization learning for 6 types of TPMS (Triply Periodic Minimal Surface) porous structures:

| Data ID | TPMS Type | Structure Type |
|---------|-----------|----------------|
| 1-600   | Schoen Gyroid | Solid-networks |
| 601-1200 | Schoen Gyroid | Sheet-networks |
| 1201-1800 | Schwarz Diamond | Solid-networks |
| 1801-2400 | Schwarz Diamond | Sheet-networks |
| 2401-3000 | Fischer Kosh S | Solid-networks |
| 3001-3600 | Fischer Kosh S | Sheet-networks |

- **res64**: Resolution 64×64×64, for different materials (Poisson's ratio 0.1–0.4, Gaussian distribution)
- **res128**: Resolution 128×128×128, for different geometries (Sheet-networks type)

## Data

Data can be downloaded from the following link (~326GB):

**[Download Data from OneDrive](https://onedrive.live.com/?redeem=aHR0cHM6Ly8xZHJ2Lm1zL2YvYy9mOTk5YjI0ZGI5N2QwNzRiL1VnQkxCMzI1VGJLWklJRDVZb1VFQUFBQUFLNTd5M3I3TVZ1NTZEcw&id=F999B24DB97D074B%21296291&cid=F999B24DB97D074B&sb=name&sd=1)**

After downloading, extract the data to:

```
./data_homogenization/matlab_data/FEM results/
```

Expected directory structure:

```
data_homogenization/matlab_data/FEM results/
├── res64/
│   ├── 1-600_material/
│   ├── 601-1200_material/
│   ├── 1201-1800_material/
│   ├── 1801-2400_material/
│   ├── 2401-3000_material/
│   └── 3001-3600_material/
└── res128/
    ├── 601-1200/
    ├── 1801-2400/
    └── 3001-3600/
```

## Project Structure

```
HomoGenius/
├── data_homogenization/           # FEM data generation
│   └── matlab_data/               # MATLAB-based FEM homogenization computation
│       ├── calcu_homo_3D_main.m
│       ├── calcu_homo_3D_main_t2_material.m
│       ├── calcu_homo_3D_main601_1200.m
│       ├── homo3D_Alloutput.m
│       ├── hexahedron.m
│       ├── transform.m
│       ├── visual.m
│       └── data_introduction.txt
├── FNO_homo_nu_res64_type6_material.py   # Training: res64, 6 TPMS types, different materials
├── FNO_HOMO_NU_RES128_type3.py           # Training: res128, 3 Sheet-networks types
├── FNO_homo_nu_res64_material_data*_plot.py   # Plotting: res64 data segments
├── FNO_homo_nu_res128_data*_plot.py           # Plotting: res128 data segments
├── calculate_resized_elastic_matrix_FNO*.py   # Compute equivalent elastic tensor from FNO displacement field
├── utilities3.py
└── README.md
```

## Usage

### 1. Dependencies

- Python 3.x
- PyTorch
- NumPy, SciPy
- Matplotlib
- joblib (for parallel computation)

### 2. Training

**res64 (6 TPMS types, different materials):**
```bash
python FNO_homo_nu_res64_type6_material.py
```

**res128 (3 Sheet-networks types):**
```bash
python FNO_HOMO_NU_RES128_type3.py
```

### 3. Visualization

`*_plot.py` scripts load trained models and plot displacement fields and other results, e.g.:

```bash
python FNO_homo_nu_res64_material_data1_600_plot.py
python FNO_homo_nu_res128_data601_1200_plot.py
```

### 4. Equivalent Elastic Tensor Computation

`calculate_resized_elastic_matrix_FNO*.py` scripts take FNO-predicted displacement fields as input and output the equivalent elastic tensor, with comparison to FEM reference results.

- **res64**: `calculate_resized_elastic_matrix_FNOres64_*_material.py` (data segments 1-6, 6-12, 12-18, 18-24, 24-30, 30-36)
- **res128**: `calculate_resized_elastic_matrix_FNOres128_*.py`

Example:
```bash
python calculate_resized_elastic_matrix_FNOres64_1_6_material.py
python calculate_resized_elastic_matrix_FNOres128_6_12.py
```

### 5. Generating FEM Data

MATLAB scripts in `data_homogenization/matlab_data/` can be used to compute FEM homogenization data from scratch. Run them in MATLAB, e.g.:

- `calcu_homo_3D_main.m`: res64 main script
- `calcu_homo_3D_main601_1200.m`: data segment 601–1200
- `calcu_homo_3D_main_t2_material.m`: material variant

See `data_introduction.txt` for details.

## Data Description

- Data was generated on a supercomputer (~900 CPU nodes, 192GB memory per node, 80× V100 GPUs)
- res128: 1800 TPMS sets, 128×128×128 resolution each, ~2,097,152 elements per set
- res64: 3600 TPMS sets, 64×64×64 resolution each, ~262,144 elements per set
- Traditional FEM homogenization (iterative) timing: ~2500 s for res128, ~150 s for res64 (56 cores, 192GB memory)


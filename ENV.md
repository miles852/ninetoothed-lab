# C500 Development Environment

## 1. Hardware

| Item | Value |
|---|---|
| GPU Vendor | MetaX |
| GPU Model | C500 |
| GPU Count | 1 |
| GPU Memory | 64 GB |
| GPU Management Tool | mx-smi 2.2.12 |

## 2. Operating System

| Item | Value |
|---|---|
| OS | Ubuntu 22.04.3 LTS |
| Python Base | 3.10.10 |
| Python Environment | .venv |
| Virtual Environment Mode | --system-site-packages |

## 3. GPU Software Stack

| Item | Version |
|---|---|
| Kernel Driver | 3.8.30 |
| MACA | 3.5.3.20 |
| MXCC | 1.0.0 |
| MACA_PATH | /opt/maca |

## 4. Python Packages

| Package | Version |
|---|---|
| PyTorch | 2.8.0+metax3.5.3.9 |
| Triton | 3.0.0+metax3.5.3.9 |
| NumPy | 1.26.4 |
| SymPy | 1.14.0 |
| NineToothed |  0.26.0 |

## 5. Environment Paths

| Item | Path |
|---|---|
| Workspace | /workspace/ninetoothed-lab |
| Virtual Environment | /workspace/ninetoothed-lab/.venv |
| Course Repository | /workspace/ninetoothed-lab/course/gollamago |
| Experiments | /workspace/ninetoothed-lab/experiments |
| Logs | /workspace/ninetoothed-lab/logs |

## 7. Environment Setup

```bash
cd /workspace/ninetoothed-lab

python -m venv --system-site-packages .venv

source .venv/bin/activate

python -m pip install --no-deps ninetoothed==0.26.0
```

## 8. Important Notes

- The virtual environment inherits packages from the base Conda environment.
- Do not upgrade MetaX PyTorch or Triton without checking compatibility.
- Do not install generic PyTorch packages that may replace the MetaX build.
- NineToothed import success does not prove MACA Kernel execution compatibility.
- Record all successful compilation and correctness tests.
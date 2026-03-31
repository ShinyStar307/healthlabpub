# ML for Health Lab - Public Repository

A comprehensive collection of machine learning algorithms and implementations from the [van der Schaar Lab](https://www.vanderschaarlab.com/), focusing on healthcare applications and medical decision support systems.

## Overview

This repository contains implementations of state-of-the-art machine learning methods published in top-tier venues (NeurIPS, ICML, ICLR, AISTATS, AAAI, IEEE) by researchers at the van der Schaar Lab. The algorithms span multiple domains including:

- **Treatment Effect Estimation**: Methods for estimating individualized and heterogeneous treatment effects
- **Survival Analysis**: Deep learning and probabilistic approaches for survival prediction with competing risks
- **Time Series Modeling**: Generative models and forecasting methods for temporal data
- **Feature Selection & Interpretability**: Methods to understand and explain model predictions
- **Missing Data Imputation**: Generative approaches for handling incomplete datasets
- **Causal Inference**: Techniques for causal discovery and estimation
- **Clinical Decision Support**: Applications to real-world healthcare problems
- **Healthcare Data Synthesis**: Privacy-preserving synthetic data generation

## Quick Start

### Installation

#### Requirements
- Python 3.6 or 3.7
- R packages (optional, for certain algorithms)
- TensorFlow (optional, for deep learning methods)

#### Using Anaconda (Recommended)

```bash
# Create a Python 3.6 or 3.7 environment
conda create -n ml4health python=3.6
conda activate ml4health

# Install dependencies
conda install -c conda-forge r-base r-essentials
conda install pandas scipy numpy scikit-learn matplotlib jupyter seaborn

# Install Python packages
pip install -r cfg/requirements.txt
```

#### On Linux/Unix

```bash
# Install R packages
R
source("cfg/install_packages.r")

# Install Python dependencies
pip3 install -r cfg/requirements.txt
```

#### TensorFlow (Optional)

For deep learning algorithms, install TensorFlow:

```bash
# CPU version
pip install tensorflow

# GPU version (recommended for better performance)
pip install tensorflow-gpu
```

See [Installation Guide](doc/install.md) for detailed instructions.

## Repository Structure

```
mlforhealthlabpub/
├── alg/                          # Main algorithms directory
│   ├── ac_tpc/                   # Temporal Phenotyping using Deep Predictive Clustering
│   ├── asac/                     # Active Sensing using Actor-Critic Models
│   ├── autoprognosis/            # Automated Clinical Prognostic Modeling
│   ├── deephit/                  # Deep Learning for Survival Analysis
│   ├── gain/                     # Missing Data Imputation using GANs
│   ├── ganite/                   # Treatment Effect Estimation using GANs
│   ├── timegan/                  # Generative Time-series Modeling
│   ├── invase/                   # Instance-wise Variable Selection
│   ├── [60+ more algorithm implementations]
│   └── test_alg.py               # Testing utilities
├── app/                          # Application implementations
│   ├── adjutorium-covid19-public/
│   ├── hide-and-seek/
│   └── PIP-COVID19/
├── cfg/                          # Configuration files
│   ├── requirements.txt           # Python dependencies
│   └── install_packages.r         # R dependencies
├── util/                         # Utility functions
├── init/                         # Initialization utilities
├── doc/                          # Documentation
├── REPOS.md                      # Mirror repositories list
├── DATA-PUBLIC.md               # Public data sources
└── LICENSE.md                   # BSD-3-Clause License
```

## Key Algorithms

### Selected Implementations

| Algorithm | Paper | Venue | Location |
|-----------|-------|-------|----------|
| **GAIN** | Missing Data Imputation using Generative Adversarial Nets | ICML 2018 | `alg/gain/` |
| **GANITE** | Estimation of Individualized Treatment Effects using GANs | ICLR 2018 | `alg/ganite/` |
| **DeepHit** | Deep Learning for Survival Analysis with Competing Risks | AAAI 2018 | `alg/deephit/` |
| **TimeGAN** | Time-series Generative Adversarial Networks | NeurIPS 2019 | `alg/timegan/` |
| **INVASE** | Instance-wise Variable Selection using Neural Networks | ICLR 2019 | `alg/invase/` |
| **AutoPrognosis** | Automated Clinical Prognostic Modeling via Bayesian Optimization | ICML 2018 | `alg/autoprognosis/` |
| **ASAC** | Active Sensing using Actor-Critic Models | MLHC 2019 | `alg/asac/` |
| **AC-TPC** | Temporal Phenotyping using Deep Predictive Clustering | ICML 2020 | `alg/ac_tpc/` |
| **VIME** | Self/Semi-supervised Learning for Tabular Data | NeurIPS 2020 | `alg/vime/` |
| **CATENets** | Non-parametric HTE Estimation | AISTATS 2021 | `alg/CATENets/` |

See [REPOS.md](REPOS.md) for the complete list of **80+ algorithms** and their associated papers.

## Usage Examples

Each algorithm directory contains:
- **Implementation files**: Core algorithm code
- **README.md**: Algorithm-specific instructions
- **Tutorial notebooks**: Interactive examples (`.ipynb` files)
- **Test scripts**: Validation and example usage
- **Data loaders**: Sample data and loading utilities

### Running an Algorithm

```bash
cd alg/gain/
python3 test_gain.py                                    # Run tests
python3 gain.py -i data.csv -o imputed.csv             # Run imputation
```

### Interactive Tutorials

For algorithms with Jupyter notebooks:

```bash
jupyter notebook alg/ac_tpc/tutorial.ipynb
jupyter notebook alg/asac/tutorial_asac.ipynb
```

## Data

### Public Datasets

Common datasets used by algorithms are available at:
- [Google Drive - Public Data](https://drive.google.com/drive/folders/1-79Z5cncSqJYil2imws_JrW5AfEwL7uL)

See [DATA-PUBLIC.md](DATA-PUBLIC.md) for more information.

## Dependencies

### Main Python Packages
- `pandas`, `numpy`, `scipy` - Data manipulation and scientific computing
- `scikit-learn` - Machine learning utilities
- `xgboost` - Gradient boosting
- `tensorflow`, `keras` - Deep learning (optional)
- `jupyter` - Interactive notebooks
- `rpy2` - Python-R integration
- `lifelines` - Survival analysis
- `gpyopt` - Bayesian optimization

### Optional R Packages
- Various statistical and ML packages (specified in `cfg/install_packages.r`)

## Mirror Repositories

Individual mirror repositories maintained by lab members are listed in [REPOS.md](REPOS.md), containing the same code with potential enhancements or modifications.

## Citation

If you use this code in your research, please cite the relevant papers for each algorithm you use. See [REPOS.md](REPOS.md) for references.

## License

This software is released under the **3-Clause BSD License** unless noted otherwise by the respective algorithms.

Copyright 2019, 2020, van der Schaar Lab

See [LICENSE.md](LICENSE.md) for full license terms.

## Contributing

For contributions or questions, please refer to the individual algorithm directories for contact information of the respective authors.

## Support

For issues or questions related to:
- **Specific algorithms**: Check the algorithm's README and tutorial files
- **Installation**: See [Installation Guide](doc/install.md)
- **General questions**: Review the relevant papers in [REPOS.md](REPOS.md)

## About van der Schaar Lab

The van der Schaar Lab at the University of Cambridge focuses on machine learning for healthcare, with emphasis on:
- Personalized medicine and treatment selection
- Interpretable and explainable AI
- Causal inference and discovery
- Time series analysis for medical applications
- Privacy-preserving machine learning

Visit: [www.vanderschaarlab.com](https://www.vanderschaarlab.com/)

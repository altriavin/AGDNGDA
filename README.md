# AGDNGDA: Unraveling Gene–Drug Associations with an Adaptive Graph Diffusion Network

Understanding the relationships between genes and drugs is vital for drug discovery. However, wet-lab identification of gene–drug associations is time-consuming and costly, leading to severe data sparsity. While Graph Neural Networks (GNNs) can mitigate sparsity, many approaches rely on uniform message passing or static attention, limiting their ability to model the dynamic nature of biological interactions.  
To address these limitations, we propose **AGDNGDA**, an adaptive graph diffusion network grounded in **heat-kernel** theory that dynamically modulates neighborhood aggregation according to each node’s context. This design highlights subtle yet meaningful gene–drug interactions. Comprehensive experiments show that AGDNGDA consistently surpasses state-of-the-art baselines, and case studies demonstrate its ability to identify biologically plausible associations, underscoring its potential as a practical tool for pharmaceutical research.

## Requirements

- Python `3.8.18`
- PyTorch `1.8.0`
- NumPy `1.22.0`
- pandas `1.3.1`
- scikit-learn `0.24.0`
- SciPy `1.10.1`

## Dataset

The dataset can be found at <https://dgidb.org/>. Preprocessed data are available in `data/dgidb5/`.

## Usage

```bash
python main.py

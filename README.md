# Learning Hidden Hazard Fields from Event-Observed Stochastic Processes

**Code and supplementary materials**

Yongtao Shi, Jiahao Bao, Shunyao Shen, Hongbo Yu, and Suncheng Xiang

This repository accompanies the paper above. The study examines what termination
locations, event times, pairing information, and incidence reveal about hidden
hazard fields under fixed stochastic dynamics.

## Materials

| Material | Contents |
| --- | --- |
| [Supplementary material (PDF)](supplement.pdf) | Extended discussion, theoretical proofs, experimental details, and additional results. |
| [Code package (ZIP)](code.zip?raw=true) | Python implementation, experiment configurations, and experiment registry. |
| [Complete supplement package (ZIP)](supplement.zip?raw=true) | PDF, LaTeX source, figures, supporting data, and statistical calculation scripts. |

Both archives retain their directory structure. Download and extract them before
use.

## Using the code

Python 3.10 or newer is required. After extracting the code package:

```bash
cd code_submission
python -m pip install -e .
python scripts/run_experiment.py EXPERIMENT_ID --from-scratch --device cuda
```

Choose an `EXPERIMENT_ID` from `experiments.csv`. The package README describes
installation, entry points, and experiment dependencies. The supplement package
provides supporting result tables and reporting data.

For the supplement, see `supplement_1/README.txt` for LaTeX compilation and
`supplement_1/supplement_data/README.md` for data descriptions and statistical calculations.

## License

Original code, experiment configurations, and tabular research data are available
under the [MIT License](LICENSE). The supplementary manuscript, figures, and
third-party template files retain their existing rights; see
[license scope](LICENSE_SCOPE.md).

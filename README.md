# PIDA Verification

[![DOI](https://zenodo.org/badge/DOI/PENDING.svg)](#)
<!-- Replace the badge above with the real Zenodo DOI badge once the first
     GitHub release has been archived (see "Getting a DOI" below). -->

Reproducible numerical verification of the results reported in:

> Pérez-Lombard, L., López-Herrera, J.M., Coronel, J.F., González-Torres, M.
> **"Path Integral Decomposition Analysis: a trajectory-based interpretation
> of IDA methods."** Manuscript submitted for review.

This repository is supplementary material for the article above. It
independently and reproducibly recomputes every numerical result cited in
the manuscript:

- **Table 1** — data for the illustrative example (Ang, 2004).
- **Table 2** — additive decomposition (LPIDA, Sun/Shapley, EPIDA, LMDI-I,
  LMDI-II).
- **Table 3** — multiplicative decomposition (LPIDA, EPIDA, LMDI-I, LMDI-II).
- **Figures 1–4** — reference/induced trajectories and additive/
  multiplicative integrands.

## Requirements

- [uv](https://docs.astral.sh/uv/) (manages the Python version and
  dependencies automatically — no separate Python install required).

## Setup

```bash
git clone https://github.com/jfcoroneltoro/pida-verification.git
cd pida-verification
uv sync
```

## Running the verification

```bash
uv run jupyter lab notebooks/pida_verification.ipynb
```

or, to execute it end-to-end from the command line and save the output:

```bash
uv run --with nbclient jupyter execute notebooks/pida_verification.ipynb --output executed.ipynb
```

All values printed in the notebook should match Tables 1–3 of the article
to the reported precision; the notebook itself documents each check inline.

## Repository contents

```
notebooks/pida_verification.ipynb   # the verification notebook
pyproject.toml                       # project metadata and dependencies (uv)
CITATION.cff                         # citation metadata for this repository
LICENSE                              # MIT license
```

## Citing

If you use this code, please cite both the software (see
[CITATION.cff](CITATION.cff)) and the article it supports. Citation details
for the article will be updated here once it is accepted/published.

## License

Released under the [MIT License](LICENSE).

## Contact

Corresponding author: L. Pérez-Lombard — lpl@us.es

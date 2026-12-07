# Integrated Energy Grids — GAMSPy edition

This repository includes relevant tutorials and solutions to problems proposed in the MSc course [Integrated Energy Grids](https://kurser.dtu.dk/course/2024-2025/46770?menulanguage=en) at DTU.

It is a port of [martavp/integrated-energy-grids](https://github.com/martavp/integrated-energy-grids) ([website](https://martavp.github.io/integrated-energy-grids/intro.html)) in which every optimization model, originally written with `linopy`, `gurobipy` or `pypsa`, is formulated and solved with [GAMSPy](https://gamspy.readthedocs.io). Problem statements, explanations and results are the same as in the original. See [MIGRATION.md](MIGRATION.md) for how the models were translated and how the results were checked.

If you detect any error, please open an issue and we will try to fix it. Ideally, you can also pull request the fix.

## Usage

The book contains instructions on how to install Python with [uv](https://docs.astral.sh/uv/), learn the packages used to solve the problems and read the solutions in [Jupyter notebooks](https://jupyter.org/).

If you don't want to install anything on your computer, you will also find instructions on how to use [Google colab](https://colab.google/) to run the scripts online.

### Quick start

```sh
git clone <repository-url>
cd integrated-energy-grids-gamspy
uv sync                                         # creates .venv from pyproject.toml / uv.lock
uv run gamspy install license <access-code>     # free academic license, see below
uv run jupyter lab
```

### GAMSPy license

GAMSPy works out of the box for small models (demo license: up to 2000 variables and constraints for linear models). The capacity expansion problems of Lectures 8–12 optimize all 8760 hours of a year and need a license without size limits. Students and university staff get one for free from the [GAMS Academic Program](https://www.gams.com/academics/). See `integrated-energy-grids/intro-gamspy-license.md`.

## Building the html version of this repository

0. Clone this repository
1. Run `uv sync` to create the environment
2. Install a GAMSPy license (`uv run gamspy install license <access-code>`)
3. Run `uv run jupyter-book clean integrated-energy-grids/` to remove any existing builds
4. Run `uv run jupyter-book build integrated-energy-grids/`

The GitHub Actions workflow in `.github/workflows/deploy.yml` builds and publishes the book on every push to `main`. It reads the GAMSPy license access code from the repository secret `GAMSPY_LICENSE`.

## Contributing

We welcome and recognize all contributions. If you'd like to contribute to the project by providing feedback, identifying a bug or working on a new feature, check out the [contributing guide](CONTRIBUTING.md) to get started.

## Acknowledgements

The course material was developed by Marta Victoria and Aleksander Grochowicz ([original repository](https://github.com/martavp/integrated-energy-grids), MIT License).

This template was inspired and made possible by the [Cookiecutter project](https://github.com/cookiecutter/cookiecutter) and the [Jupyter Book project](https://github.com/executablebooks/jupyter-book).

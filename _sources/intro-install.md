## Python and uv

:::{note}

This material is mostly adapted from the following resources:

[Earth and Environmental Data Science: Python Environments](https://earth-env-data-science.github.io/lectures/environment/python_environments.html)

[ Data Science for Energy System Modelling](https://fneum.github.io/data-science-for-esm/intro.html)

[uv documentation](https://docs.astral.sh/uv/)

:::

Python is a programming language. Packages are built using this language, e.g. `numpy`, `matplotlib`, `pandas`, `gamspy`.
When we are writing a piece of code, we can benefit from functions that are included in packages previously developed by others. To do that we need to (a) install that package on our computer and (b) import it into our script.

Python and nearly all of the software packages in the scientific python ecosystem are [open source](https://opensource.org/). Coordinating the compatibility between these different packages and their multiple versions used to be a nightmare! Fortunately, the problem is solved by using a _package manager_. You should use a package manager!

In this course we use [uv](https://docs.astral.sh/uv/), a fast Python package and project manager. `uv` can install Python itself, create isolated environments and install packages into them.

## Installing `uv`

On **Windows**, open PowerShell and run

    powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"

On **Linux and MacOS**, open a terminal and run

    curl -LsSf https://astral.sh/uv/install.sh | sh

Other installation methods (e.g. `pip install uv`, `brew install uv` or `winget install --id=astral-sh.uv -e`) are described in the [uv installation guide](https://docs.astral.sh/uv/getting-started/installation/). After the installation, close and reopen the terminal and check that `uv` works:

    uv --version

You don't need to install Python separately: `uv` downloads a suitable Python version automatically when it is needed.

The instructions below assume you have access to a command line. For **Linux and MacOS users**, you can access the command line by opening the _terminal_ program. For **Windows users**, use _PowerShell_ or the _Terminal_ app.

### Using Python without a local installation

You can even read the solution to the problems without a local Python installation using online services like [Google Colab (colab.google)](https://colab.google) which provide an online Python version in a [Jupyter Notebook](https://jupyter.org/) environment.

## Managing environments with `uv`

Python coupled with a package manager provides a way to make isolated,
reproducible _environments_ where you have fine-tuned control over all packages
and configuration. Think of the environment as a group of curated package versions that work together.
You might have different environments on your local computer for different purposes.

With `uv`, an environment usually belongs to a _project_: a folder with a `pyproject.toml` file that lists the packages the project needs. To create a new project, run

    uv init my_project
    cd my_project

To install additional packages into the project's environment:

    uv add <package-name>

for instance `uv add gamspy pandas`. `uv` records the packages in `pyproject.toml` and the exact versions of all installed packages in a lock file, `uv.lock`. The environment itself is stored in the folder `.venv` inside the project.

To run a command inside the environment, prefix it with `uv run`:

    uv run python my_script.py

You don't need to activate the environment when you use `uv run`. If you prefer to activate it, run `.venv\Scripts\activate` (Windows) or `source .venv/bin/activate` (Linux and MacOS); `deactivate` leaves it again.

To remove a package:

    uv remove <package-name>

To see all the packages installed in the environment:

    uv pip list

Anyone who has the files `pyproject.toml` and `uv.lock` can create exactly the same environment by running, in the project folder,

    uv sync

If you want to permanently remove an environment, delete the `.venv` folder; `uv sync` recreates it.

For extensive documentation on projects and environments, please see
[the uv documentation](https://docs.astral.sh/uv/guides/projects/).

## Python environment for this book: `integrated-energy-grids`

### With `uv`

The environment for this course is defined in the files `pyproject.toml` and `uv.lock` of the course repository (follow the repository button at the top right corner of this page). The easiest way to get them is to clone (or download as a zip file) the repository:

    git clone <repository-url>
    cd integrated-energy-grids-gamspy

and create the environment with

    uv sync

This environment should be sufficient for all of the problems in this repository. To start a new Jupyter window, run, in the same folder,

    uv run jupyter lab

### With `pip`

If you want to use `pip` for managing your environment, create and activate a [virtual environment](https://docs.python.org/3/library/venv.html) and install the required packages with

    pip install gamspy numpy pandas scipy matplotlib networkx geopy netCDF4 cartopy openpyxl xlrd jupyterlab

This should allow you to start a new Jupyter window:

    jupyter lab

### GAMSPy license

The optimization problems in this course are solved with [GAMSPy](https://gamspy.readthedocs.io). GAMSPy works out of the box for small models, but you need a free academic license for the larger models of the course. See [GAMSPy license](intro-gamspy-license.md).

## JupyterLab and Jupyter Notebooks

[JupyterLab](https://jupyterlab.readthedocs.io) will be our primary method for
solving the problems. JupyterLab contains a complete environment for
interactive programming which runs in your web browser.

JupyterLab has excellent documentation. Rather than repeat that documentation
here, we point you to their docs. The following pages are particularly relevant:

- [The JupyterLab Interface](https://jupyterlab.readthedocs.io/en/stable/user/interface.html)
- [Working with Files](https://jupyterlab.readthedocs.io/en/stable/user/files.html)
- [The Text Editor](https://jupyterlab.readthedocs.io/en/stable/user/file_editor.html)
- [Notebooks](https://jupyterlab.readthedocs.io/en/stable/user/notebook.html)
- [Terminals](https://jupyterlab.readthedocs.io/en/stable/user/terminal.html)
- [Managing Kernels and Terminals](https://jupyterlab.readthedocs.io/en/stable/user/running.html)

You can also open the notebooks in editors such as [VS Code](https://code.visualstudio.com/docs/datascience/jupyter-notebooks); select the Python interpreter in the `.venv` folder of the project as the kernel.

## Markdown Syntax

When using Jupyter Nootebooks, you might want to write rich text documents using Markdown.
Here are some useful references on Markdown syntax.

- [Markdown Guide / Basic Syntax](https://www.markdownguide.org/basic-syntax)
- [Official Markdown Documentation](https://daringfireball.net/projects/markdown/)

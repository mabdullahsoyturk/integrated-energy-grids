## GAMSPy license

In this course, we formulate optimization problems with [GAMSPy](https://gamspy.readthedocs.io) and solve them with the solvers that come with it (e.g. CPLEX for linear problems and CONOPT for nonlinear problems).

GAMSPy is installed together with the rest of the course environment (see [Python and uv](intro-install.md)). On its own, it can be installed with

	uv add gamspy

or

	pip install gamspy

GAMSPy comes with a free demo license that lets you generate and solve small models: up to 2000 variables and 2000 constraints for linear models (LP, MIP), and up to 1000 variables and 1000 constraints for other model types ([details](https://www.gams.com/latest/docs/UG_License.html#UG_License_Additional_Solver_Limits)). This is enough for the introductions and the problems of the first lectures. The models that optimize the operation of an energy system over the 8760 hours of a year are much larger, so you need a license without size limits.

### Free academic license

Students and staff of universities can get a free, full-featured GAMSPy license ("no size restrictions, solvers included") through the [GAMS Academic Program](https://www.gams.com/academics/). Register at the GAMS academic portal (https://portal.gams.com) and request a GAMSPy license. You will receive an *access code* (a string of 36 characters).

Install the license by executing the following command in the terminal, in the folder of the course environment:

	uv run gamspy install license <access-code>

(without `uv run` if you use `pip` and have activated your environment). In a Jupyter notebook, you can run the same command in a cell with a leading `!`:

	!gamspy install license <access-code>

Check that the license is installed with

	uv run gamspy show license

:::{note}
On Windows, Windows Defender may block the `gamspy` executable. In that case use `uv run python -m gamspy install license <access-code>`.
:::

:::{note}
Local licenses are tied to the computer they are installed on. If you work in a cloud environment such as Google Colab, request a *network license* in the academic portal, which can be used on changing machines.
:::

### Additional solvers

You can list the solvers that are installed and the ones that can be added with

	uv run gamspy list solvers
	uv run gamspy list solvers --all

and install further solvers, for instance the open-source solver [HiGHS](https://highs.dev), with

	uv run gamspy install solver highs

To use a specific solver, pass its name to `solve`, e.g. `model.solve(solver="highs")`.

*Note, this applies to the Pydantic version of the codebase (https://github.com/BioimageAnalysisCoreWEHI/napari_lattice/pull/47)*

# Technologies

## Pydantic

Used for defining the parameter sets, performing parameter validation and conversion. These models live in `core/lls_core/models`.
Note, `lls_core` uses Pydantic 1.X, which has a different API to Pydantic 2.X.
You can find relevant documentation here: https://docs.pydantic.dev/1.10/

## Xarray

Used for all image representations, where they are treated as multidimensional arrays with dimensional labels (X, Y, Z etc).
Refer to: https://xarray.pydata.org/.

## Typer

The CLI is defined using Typer: https://typer.tiangolo.com/.

## magicgui and magicclass

These packages are used to define the GUI, which you can find in `plugin/napari_lattice`.
[`magicclass`](https://hanjinliu.github.io/magic-class/) builds on [`magicgui`](https://pyapp-kit.github.io/magicgui/) by providing the `@magicclass` decorator which turns a Python class into a GUI.

# Adding a new parameter

Whenever a new parameter is added, the following components need to be updated:
* Add the parameter to the Pydantic models
* Add the parameter to the CLI (`core/lls_core/cmds/__main__.py`), and define mapping between CLI and Pydantic using the `CLI_PARAM_MAP`
* Add the field to the GUI in `plugin/napari_lattice/fields.py`
* Define the new processing logic in `core/lls_core/models/lattice_data.py`

An example of this can be found in this commit: https://github.com/BioimageAnalysisCoreWEHI/napari_lattice/pull/47/commits/16b28fec307f19e73b8d55e677621082037b2710.

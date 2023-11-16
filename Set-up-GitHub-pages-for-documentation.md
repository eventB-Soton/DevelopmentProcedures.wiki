We use `mkdocs` and `mike` for creating documentation:
- Support for multiple languages
- Support for multiple versions.

# Create and switch to the branch `docs`
- If the `docs` branch does not exist, create using `git branch docs`
- Switch to the `docs` branch `git checkout docs`

# Set up the Python environment.
We use virtual environment for developing documentation.
- Create the virtual environment in the subfolder `venv` with the following command `python -m venv venv`
- Activate the virtual environment `source venv/bin/activate`
- Download the file `vent-requirements.txt` from [docs/venv-requirements.txt](https://github.com/eventB-Soton/DevelopmentProcedures/blob/main/docs/venv-requirements.txt), put it as the top level folder of this repository
- Install the required package using `pip install -r venv-requirements.txt`





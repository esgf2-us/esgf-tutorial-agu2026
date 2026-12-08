# ESGF Tutorial at AGU 2026 (Tuesday December 8, 2026)

Objective of this tutorial session is to introduce the ESGF user community to new tools and services offered by the ESGF to interact with ESGF data products, introduce upcoming features and changes associated with CMIP7 collection.

# Getting set up
We will be using a series of fairly simple Python notebooks and scripts.
- You can use them on your local computer/laptop by setting up a `uv` or `conda` environment.
- OR use ESGF ORNL-node hosted JupyterHub platform for the exercise.

# Steps to use ORNL JupyterHub
JupyterHub at ORNL-node uses a Globus-based authentication. If you pre-registered for the meeting you should have received (on Saturday December 6, 2026) an invitation to join the Globus group for access. Else, please  visit this link and request to join the group using or preferred Globus identity: https://app.globus.org/groups/ee6e9d21-e840-11f1-b73e-0efff6ef87d5/about

You can access the JupyterHub at: https://jupyter-ornl.west.esgf.io/ 

All software necessary for the tutorial are already available within the JupyterHub.

This instance of JupyterHub is intended for this tutorial session only and not for long term access.

# Set up needed if using your personal computer

## Install `intake-esgf`
You may install `intake-esgf` using `pip`:

`python -m pip install intake-esgf`

or `conda-forge`:

`conda install -c conda-forge intake-esgf`

Once installed, you can verify installation with a 5 minute automated tutorial with:

python -m intake_esgf

Clone `esgf-tutorial-agu2026`: 

# Clone tutorial notebooks

`git clone https://github.com/esgf2-us/esgf-tutorial-agu2026`

or 

`git clone git@github.com:esgf2-us/esgf-tutorial-agu2026`

# `intake-esgf`

`intake-esgf` is an `intake` and `intake-esm` inspired package under development in ESGF2. `intake-esgf` offers Python API and CLI interfaces to search and download ESGF data holdings.

`intake-esgf` supports most current and past ESGF projects and various index technologies while maintaining a common interface users can interact with. 

`intake-esgf` Github repository: https://github.com/esgf2-us/intake-esgf

`intake-esgf` documentation: https://intake-esgf.readthedocs.io/en/latest/

`intake-esgf` cheatsheet: https://intake-esgf.readthedocs.io/en/latest/cheatsheet.pdf



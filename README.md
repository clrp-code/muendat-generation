# muendat-generation
Simple scripts that, together with the g application, create new muendat data. Also compares new data to old data.

## Installation

Ensure you have the `$EGS_HOME` environment variable properly defined in your .bashrc/.zshrc/.cshrc bootup profile.
If you are already using egs_brachy this should already be properly configured.

**`g` compilation:**

(1) Since we want to use radiative corrections to the Compton cross section, we need to ensure that 
our `g` application is compiled with radiative corrections enabled. See PIRS701 page 46. 
Where you place `$(EGS_SOURCEDIR)rad_compton1.mortran` in g.make is important, so follow the instructions closely (i.e. make the necessary changes to HEN_HOUSE/specs/egspp1.spec and egs_home/g/g.make).

(2) Finally, to compile the `g` application, go to \$EGS_HOME/g and type `make`.

**`muendat-generation` configuration**:

You should place this `muendat-generation` repository directly inside the `g` repository (so that this README has the 
path \$EGS_HOME/g/muendat-generation/README.md). In order to run the main python3 script there
(muendat_generation.py) you will need to setup a virtual environment and download the required 3rd-party packages.
To do so, use the following terminal commands while in the \$EGS_HOME/g/muendat-generation directory

> python3 -m venv .venv

> source .venv/bin/activate

> pip install -r requirements.txt

You should now have all the prerequisites to run this application

## Usage

While inside the $EGS_HOME/g/muendat-generation directory, type

> python3 muendat_generation.py

This will find all materials in all .muendat files in egs_brachy/lib/muen and attempt to reproduce their results.
If the material is not defined in egs_brachy/media/material.dat then the material will not be calculated, unless
your previous .muendat file is accurate about which .pegs4dat file to try to use from \$HEN_HOUSE/pegs4/data. Options to 
 - output latex tables
 - plot differences between new and old muen data, and
 - calculate new muen data for an additional material

 are at the top of muendat_genetation.py


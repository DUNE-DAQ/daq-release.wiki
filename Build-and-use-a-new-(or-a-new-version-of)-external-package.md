Developers at some times need to use a different variant, new version or a completely new external package before it is included and deployed in the DUNE DAQ external software stack on CVMFS. To do so, one would:

1. Create a work area with the `-s` supplied to `dbt-create`; This will create a `.spack` subdirectory under the work area, and have the external stack and release stack as upstreams to it;
2. Copy or create the Spack recipe file for the external packages to the `<workarea>/.spack/spack-repo/packages/<package_name>/package.py` (more details below);
3. Run the `spack install` command, for example `spack install <package>@version%gcc@12.1.0 arch=linux-almalinux9-x86_64` (for nodes with almalinux9`);
4. Load the newly installed Spack package, and run `dbt-build` to build your DAQ packages. Reload the python virtual environment if `dot-build` complaining about `dbt-workarea-env` hasn't been run (`deactivate` followed by `source <workare>/.venv/bin/activate`).

## Spack recipe files for the new external packages

### New external package

For a new external package, there's a good chance that Spack may have a recipe file for it in its built-in repo. If so, `spack info <package_name>` will give you the versions available together with its dependent packages. `spack edit <pakcage_name>` will open the recipe file with your default editor.

If there is no existing recipe file for the package, you may contact Software Coordination for help with creating one.

### Existing external package

For existing external packages, you can copy the recipe file (and related patches) from either the built-in repo or `daq-release/spack-repo/externals`. You should copy over the whole directory of `<spack-repo-path>/packages/<package_name>` to `<workarea>/.spack/spack-repo/packages/<package_name>/`. This will ensure you not only copy the recipe file itself but also copy the related patch files.

### Adding a new version

If the recipe file exists, but it lacks of entires for newer versions, you can use `spack checksum <package_name>` to let spack check available versions, and generate checksums. You can copy the output of the new versions and associated checksums into the recipe file to make the new versions available. Please also check if the package uses patches when building, if so, check if existing patches are still applicable, otherwise, you will need to create new ones. Contact Software Coordination for help if necessary.


## A complete example of building/using new `HighFive` version in a work area

```bash
## Creating a work area with the "-s" option of "dot-create"
source /cvmfs/dunedaq.opensciencegrid.org/setup_dunedaq.sh
setup_dbt latest
dbt-create -c -s -n NAFD23-10-02 dev-hdf5
cd dev-hdf5/

## Obtaining spack recipe file, and put it into the local spack repo
git clone https://github.com/DUNE-DAQ/daq-release
cp -pr daq-release/spack-repos/externals/packages/highfive .spack/spack-repo/packages/

## Setup spack, and build the new HighFive version/variant;
dbt-workarea-env
spack install --reuse highfive@2.7.1%gcc@12.1.0+mpi arch=linux-almalinux9-x86_64

## Load the locally installed HighFive
spack load highfive+mpi

## Reload the python virtual environment, 
##    "spack load" sometimes modify PYTHONPATH, and subsequently the check of python venv 
##    in `dbt-build` may fail. Reloading the environment before running `dbt-build` avoids 
##    this potential issue.
deactivate
source .venv/bin/activate

## Build the DAQ package using features available only in the locally installed HighFive

cd sourcecode/
git clone https://github.com/DUNE-DAQ/hdf5libs -b leo-update-tests-apps
# modify hdf5libs's CMakeLists.txt to set
# option(WITH_HIGHFIVE_AS_PACKAGE "HIGHFIVE externals as a dunedaq package" ON)
# option(WITH_HDF5_AS_PACKAGE "HDF5 externals as a dunedaq package" ON)

dbt-build
```
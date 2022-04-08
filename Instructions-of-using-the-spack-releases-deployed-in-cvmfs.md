# Use spack release from cvmfs
###### tags: `DUNE-DAQ` `spack` `Software Management`

:red_circle: Firstly, make sure you do not have any spack settings in your home directory. It's best to do a `rm -r ~/.spack` if it's safe to do so. :red_circle: 

### Setup spack in for a release

#### For a nightly release in cvmfs sandbox deployment
```bash=
export SPACK_RELEASE=/cvmfs/dunedaq-development.opensciencegrid.org/sandbox/spack-nightly
export DAQ_RELEASE=N22-04-02

source $SPACK_RELEASE/$DAQ_RELEASE/spack-0.17.1/share/spack/setup-env.sh
```
#### For a frozen release in cvmfs sandbox deployment
```bash=
export SPACK_RELEASE=/cvmfs/dunedaq-development.opensciencegrid.org/sandbox/spack-releases
export DAQ_RELEASE=dunedaq-v2.10.1

source $SPACK_RELEASE/$DAQ_RELEASE/spack-0.17.1/share/spack/setup-env.sh
```
#### For a nightly release in cvmfs production deployment
```bash=
export SPACK_RELEASE=/cvmfs/dunedaq-development.opensciencegrid.org/spack-nightly
export DAQ_RELEASE=N22-04-02

source $SPACK_RELEASE/$DAQ_RELEASE/spack-0.17.1/share/spack/setup-env.sh
```
#### For a frozen release in cvmfs production deployment
```bash=
export SPACK_RELEASE=/cvmfs/dunedaq.opensciencegrid.org/spack-releases
export DAQ_RELEASE=dunedaq-v2.10.1

source $SPACK_RELEASE/$DAQ_RELEASE/spack-0.17.1/share/spack/setup-env.sh
```


### Load the spack environment for the release


#### List available environments
```bash=
# list available spack environments
spack env list

# sample output for a nightly release:
#==> 1 environments
#    N22-04-02
# sample output for a frozen release:
#==> 1 environments
#    dunedaq-v2-10-1
```

#### Activate the environment

:red_circle: This may takes ~5 or more minutes on cvmfs clients where spack releases haven't been used before. :red_circle: 
```bash=
export DUNEDAQ_SPACK_ENV=${DAQ_RELEASE//./-}
spack env activate $DUNEDAQ_SPACK_ENV -p

# once in the environment, you can verify the availability of dunedaq@${DAQ_RELEASE}
spack find

# Load the release umbrella package
spack load dunedaq@${DAQ_RELEASE}

# Verify the release is loaded by checking the availability of expected scripts. 
which hdf5_dump.py
```
### Start up docker container

On `np04-srv-014.cern.ch`, where `spack-externals` had been prepared under `$LOCAL_CVMFS_DUNEDAQ`.

```bash=
# if you are not the owner of `/scratch/dingpf` directory. :)
export LOCAL_CVMFS_DUNEDAQ=/scratch/dingpf/docker-scratch/cvmfs_dunedaq

docker run --rm -it --net=host \
-v $LOCAL_CVMFS_DUNEDAQ:/cvmfs/dunedaq.opensciencegrid.org \
dunedaq/sl7-minimal:spack
```


### setup existing `spack-externals` instance

```bash=
export http_proxy=http://np04-web-proxy.cern.ch:3128
export https_proxy=http://np04-web-proxy.cern.ch:3128

export SPACK_EXTERNALS=/cvmfs/dunedaq.opensciencegrid.org/spack-externals
cd $SPACK_EXTERNALS
source spack-0.17.1/share/spack/setup-env.sh
spack install --reuse llvm%gcc@8.2.0
spack install --reuse cppcheck%gcc@8.2.0
```
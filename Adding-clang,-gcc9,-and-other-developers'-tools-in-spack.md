## Create a new spack instance `spack-extras`

### Start up docker container

On `np04-srv-014.cern.ch`, where `spack-externals` had been prepared under `$LOCAL_CVMFS_DUNEDAQ`.

```bash=
# if you are not the owner of `/scratch/dingpf` directory. :)
export LOCAL_CVMFS_DUNEDAQ=/scratch/dingpf/docker-scratch/cvmfs_dunedaq

docker run --rm -it --net=host \
-v $LOCAL_CVMFS_DUNEDAQ:/cvmfs/dunedaq.opensciencegrid.org \
dunedaq/sl7-minimal:spack
```


### Creating `spack-extras` instance

```bash=
export SPACK_EXTRAS=/cvmfs/dunedaq.opensciencegrid.org/spack-extras
mkdir -p $SPACK_EXTRAS

cd $SPACK_EXTRAS
export http_proxy=http://np04-web-proxy.cern.ch:3128
export https_proxy=http://np04-web-proxy.cern.ch:3128
wget https://github.com/spack/spack/archive/refs/tags/v0.17.1.tar.gz
tar xf v0.17.1.tar.gz
ln -s spack-0.17.1 spack-installation
rm -f v0.17.1.tar.gz

source spack-0.17.1/share/spack/setup-env.sh
cat <<EOT > $SPACK_ROOT/etc/spack/defaults/repos.yaml
repos:
  - /cvmfs/dunedaq.opensciencegrid.org/spack-externals/spack-repo-externals
  - /cvmfs/dunedaq.opensciencegrid.org/spack-externals/spack-repo-N22-04-01
  - \$spack/var/spack/repos/builtin
EOT

export SPACK_EXTERNALS=/cvmfs/dunedaq.opensciencegrid.org/spack-externals
\cp $SPACK_EXTERNALS/spack-0.17.1/etc/spack/defaults/config.yaml  spack-0.17.1/etc/spack/defaults/config.yaml
\cp $SPACK_EXTERNALS/spack-0.17.1/etc/spack/defaults/linux/compilers.yaml spack-0.17.1/etc/spack/defaults/linux/

cat <<EOT > $SPACK_ROOT/etc/spack/defaults/upstreams.yaml
upstreams:
  spack-externals:
    install_tree: ${SPACK_EXTERNALS}/spack-0.17.1/opt/spack
EOT

spack install --reuse llvm
spack install --reuse cppcheck
```